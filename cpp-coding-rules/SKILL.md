---
name: cpp-coding-rules
description: >-
  Project C++ coding rules to apply when writing or reviewing C++ code (ROS 2 /
  ros2_control / OpenArm). Use whenever generating, editing, or reviewing C++ so
  the output follows these house rules. Rule 1: avoid magic numbers.
  Rule 2: log at every condition check. Rule 3: null + safety guards on every
  condition.
---

# C++ coding rules

Apply these rules to every C++ file you write, edit, or review in this project.
Comments and identifiers are in English.

## Rule 1 — Avoid magic numbers (as much as possible)

A "magic number" is a raw numeric (or string) literal whose meaning is not
obvious from context. Replace it with a named constant.

**Why:** a named constant documents intent, gives one place to change the
value, and prevents the same value drifting out of sync across the codebase.

### How to apply

- Prefer `constexpr` (or `static constexpr` for class scope) for compile-time
  constants. Use the correct type (`double`, `std::size_t`, `int`, ...).
- Give the constant a descriptive, unit-aware name: `kControlPeriodMs`,
  `kMaxJointTorqueNm`, `kNumArmJoints`. Encode the unit in the name.
- Group related constants near the top of the file / in an anonymous namespace,
  or in a dedicated `constants.hpp`, instead of scattering literals.
- Use an `enum class` for a fixed set of discrete choices/indices instead of
  bare integers.
- For array/loop bounds, derive from a single named size (e.g.
  `kNumJoints`) or `std::size(arr)` — never repeat the literal count.

### Allowed literals (not "magic")

These are fine as raw literals and do NOT need a named constant:
- `0`, `1`, `-1` used in the ordinary idiomatic way (init, increment, index 0,
  empty check, `size() - 1`).
- `2` in an obvious "half"/"double"/pair context.
- Loop counters and trivial offsets whose meaning is self-evident.
- Values already carrying meaning via type/context (e.g. `true`, `nullptr`).

Do not over-abstract: a constant named `kTwo = 2` is worse than the literal.
The goal is clarity of *intent*, not eliminating every digit.

### Examples

Bad:
```cpp
if (elapsed > 0.001) { ... }              // 0.001 what? seconds? why?
for (int i = 0; i < 7; ++i) { ... }       // why 7?
double tau = kp * err + 0.3 * friction;   // 0.3 is unexplained
```

Good:
```cpp
constexpr double kControlPeriodS = 0.001;      // 1 kHz control loop
constexpr std::size_t kNumArmJoints = 7;
constexpr double kFrictionFeedforwardGain = 0.3;

if (elapsed > kControlPeriodS) { ... }
for (std::size_t i = 0; i < kNumArmJoints; ++i) { ... }
double tau = kp * err + kFrictionFeedforwardGain * friction;
```

### When reviewing

Flag each unexplained literal, propose a named constant with a unit-aware name,
and check whether the same value already appears elsewhere (single source of
truth).

## Rule 2 — Log at every condition check

Whenever the code branches on a meaningful condition (a guard, a failure path,
a state transition, a decision that changes behavior), emit a log so the runtime
flow is traceable from the logs alone.

**Why:** on real hardware you often cannot attach a debugger; the log is the
only window into which branch was taken and why.

### How to apply

- Use the project's logger (ROS 2: `RCLCPP_DEBUG/INFO/WARN/ERROR`). Pick the
  level by severity: normal flow -> `DEBUG`/`INFO`, unexpected-but-handled ->
  `WARN`, failure/guard hit -> `ERROR`.
- Log the *reason and the values* that drove the decision, not just "check
  failed". Include the relevant variable(s).
- On the failure branch of a guard, log **before** returning/throwing.
- **Real-time / hot loops (e.g. `read()`/`write()`/`update()` at ~1 kHz):** do
  NOT log every tick — that breaks RT timing. Use `RCLCPP_*_THROTTLE`, log only
  on state *change* (edge, not level), or gate behind a debug flag.

### Example

```cpp
if (!controller_->configure()) {
  RCLCPP_ERROR(logger_, "configure() failed for '%s', aborting activation",
               controller_->name().c_str());
  return CallbackReturn::ERROR;
}
RCLCPP_INFO(logger_, "controller '%s' configured", controller_->name().c_str());
```

## Rule 3 — Null and safety guards on every condition

Before acting on a pointer, index, or external input, validate it. Treat every
branch as a place where an invalid/unsafe value could arrive.

**Why:** the most common hard crash here is dereferencing an uninitialized
solver/handle (SIGSEGV) or overrunning a buffer whose size does not match the
joint count. Guard early, fail loud (see Rule 2), never dereference on faith.

### How to apply

- **Null checks:** verify every raw pointer / optional / handle before use
  (`if (ptr == nullptr) { log + return/handle; }`). Prefer references,
  `std::optional`, or smart pointers to make "can't be null" explicit.
- **Bounds / size:** check container size and index range before `[]`; make
  buffer sizes match the actual joint/DOF count (single source of truth, see
  Rule 1). Prefer `.at()` or an explicit bounds check in non-hot paths.
- **Range / sanity:** clamp or reject out-of-range commands (torque, position
  limits, NaN/Inf) before sending them to hardware.
- **Ordering:** guard against use-before-init — check that `on_init` /
  `on_configure` actually produced the resource before `read`/`write` touch it.
- Pair every guard with a Rule 2 log so a rejected value is visible.

### Example

```cpp
if (solver_ == nullptr) {                     // Rule 3: null guard
  RCLCPP_ERROR(logger_, "solver not initialized, skipping update");  // Rule 2
  return return_type::ERROR;
}
if (joint_cmd.size() != kNumArmJoints) {      // Rule 3: size guard
  RCLCPP_ERROR(logger_, "cmd size %zu != %zu joints",
               joint_cmd.size(), kNumArmJoints);
  return return_type::ERROR;
}
if (std::isnan(tau) || std::abs(tau) > kMaxJointTorqueNm) {  // Rule 3: range
  RCLCPP_WARN(logger_, "clamping torque %.3f to limit", tau);
  tau = std::clamp(tau, -kMaxJointTorqueNm, kMaxJointTorqueNm);
}
```
