---
name: commit-message
description: >-
  Generate a git commit message in the user's custom OpenArm format — a
  bracket-tagged title line ([MODULE][PROJECT] Title) followed by [DES], [DATE],
  and [ISSUES] sections. Use whenever the user asks to write/draft a commit, a
  commit message, or "viet commit" for staged/unstaged changes.
---

# Commit message (OpenArm custom format)

Write commit messages in the exact template below. Base the content on the
real diff, never invent behavior that is not in the code.

## Format

```
[MODULE][PROJECT] <Imperative title>

[DES]
<What changed and why, in plain English. Reference the concrete files /
functions / attributes that changed. Group related changes as bullets when
there is more than one.>

[DATE]
<YYYY-MM-DD>

[ISSUES]
- <Known limitation, side effect, or regression introduced by this change.>
- None   # use this single line if there are none
```

## Rules

1. **Title line**
   - Two uppercase bracket tags, no space between them, then a space, then the title.
   - `MODULE` = the subsystem touched, SCREAMING_SNAKE_CASE. Examples seen in
     this repo: `HARDWARE_INTERFACE`, `MOTION_PLANNING`, `FRAMEWORK`,
     `CONTROLLER`, `BRINGUP`, `DESCRIPTION`. Pick from the changed paths.
   - `PROJECT` = the project tag, usually `OPEN_ARM`.
   - Title is imperative mood, Capitalized first word, no trailing period
     (e.g. "Remove async hardware interface", "Add Looper, SM framework").

2. **[DES]** — describe the actual change. Prefer concrete nouns from the diff
   (file names, attributes, functions). If multiple independent changes, use
   `-` bullets. Explain the *why* when it is not obvious.

3. **[DATE]** — today's date in `YYYY-MM-DD`. Get it with `date +%F` (do not
   guess).

4. **[ISSUES]** — list regressions / trade-offs / known limitations the change
   introduces (e.g. "Reduced holding torque on the motor"). If genuinely none,
   write a single `- None` line.

5. Comments and prose in the message are in **English** (the user codes in
   English even though they chat in Vietnamese).

## Procedure

1. Run `git -C <repo> status --short` and `git -C <repo> diff --stat HEAD` to
   see scope; read the actual diffs (`git diff` / `git diff --cached`) for the
   files that matter so [DES] is accurate.
2. Derive `MODULE` from the changed paths; `PROJECT` is normally `OPEN_ARM`.
3. Get the date with `date +%F`.
4. Draft the message in the format above and show it to the user.
5. Only run `git commit` after the user confirms. If both staged and unstaged
   changes exist, tell the user what is / isn't included and ask before staging
   more.

## Reference examples

```
[HARDWARE_INTERFACE][OPEN_ARM] Remove async hardware interface

[DES]
Remove the async hardware interface configuration from the ros2_control
xacro files (openarm.ros2_control.xacro and openarm.bimanual.ros2_control.xacro):
drop the is_async / rw_rate attributes that were toggled by use_teleop, so
the hardware interface now runs synchronously inside the controller_manager
update cycle. Also switch the teleop write() path to toSim_unilateral_step()
(leader = gravity/friction/coriolis feed-forward, follower = Kp/Kd tracking).

[DATE]
2026-07-03

[ISSUES]
- Reduced the torque force on the motor (leader now floats with gravity +
  friction*0.3 + coriolis*0.1 feed-forward instead of full holding torque).
```

```
[FRAMEWORK][OPEN_ARM] Add Looper, SM framework

[DES]
Vendor two external libraries into app/lib (embedded source, nested .git
removed so they are tracked directly in this repo):
- port-looper: fixed-rate loop runner (Looper.cpp + header + demo).
- StateMachineFramework: hierarchical state machine, C (hsm_c) and C++
  (hsm_cpp) variants.
Also un-ignore app/lib/ in .gitignore (the generic Python `lib/` rule was
accidentally excluding this real source directory).

[DATE]
2026-07-06

[ISSUES]
- None
```
