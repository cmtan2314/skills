---
name: add-ros2-control-controller
description: >-
  Step-by-step guide to add a NEW ros2_control controller (a
  controller_interface::ControllerInterface / ChainableControllerInterface plugin) in a
  ROS 2 (Jazzy) / colcon workspace and wire it end to end. Use this when creating a custom
  controller, exporting it via pluginlib, declaring which command/state interfaces it
  claims, configuring it in the controllers YAML, and spawning it from a launch file.
  Covers: the C++ controller class (on_init / command_interface_configuration /
  state_interface_configuration / on_configure / on_activate / on_deactivate / update),
  parameters via generate_parameter_library, PLUGINLIB_EXPORT_CLASS, the plugin
  description .xml (base_class_type=controller_interface::ControllerInterface),
  CMakeLists.txt (add_library, ament_target_dependencies with controller_interface /
  hardware_interface / pluginlib / rclcpp_lifecycle / realtime_tools,
  pluginlib_export_plugin_description_file for controller_interface, install), package.xml
  deps, the controllers.yaml (controller_manager update_rate + <name>.type +
  per-controller params like joints/interface_name), and how to CONFIGURE + SPAWN IT IN
  THE LAUNCH FILE (load controllers.yaml into ros2_control_node, controller_manager
  spawner, ordering vs joint_state_broadcaster). Also lists common failures: interface
  names not matching the hardware's exported interfaces, controller not listed in YAML,
  spawner ordering, claiming already-claimed interfaces, realtime-unsafe update(), and
  update_rate mismatch. Keywords: ros2_control, controller, ControllerInterface,
  controller_manager, spawner, pluginlib, controllers.yaml, ros2 launch, JointTrajectory,
  forward_command_controller.
---

# Add a new ros2_control controller (ROS 2 Jazzy)

A controller is a **pluginlib plugin** (base `controller_interface::ControllerInterface`)
loaded by `controller_manager`. It claims **command interfaces** to write to and reads
**state interfaces**, running its logic in `update(time, period)`. To add one you touch
**6 places** (C++, plugin XML, CMake, package.xml, controllers YAML, launch).

> Sibling skill: `add-ros2-control-hardware-interface` (the hardware side that *exports*
> the interfaces this controller *claims*). The interface **names must match**.

## Mental model

- `controller_manager` loads controllers listed in `controllers.yaml`
  (`<name>.type = pkg/ControllerClass`), then per-controller params under `<name>:`.
- On activation, a controller **claims** the command interfaces returned by
  `command_interface_configuration()` and accesses the state interfaces from
  `state_interface_configuration()`. If another controller already claimed an interface,
  activation fails.
- `spawner` (a node) just calls the CM services `load/configure/activate_controller`.
- The controller's `update()` runs at the CM `update_rate` (or the controller's own rate).

## Checklist (6 places to update)

### 1. C++ controller class

Inherit `controller_interface::ControllerInterface` (or `ChainableControllerInterface`
for chainable controllers). Implement:

```cpp
controller_interface::CallbackReturn on_init() override;              // declare params
controller_interface::InterfaceConfiguration command_interface_configuration() const override;
controller_interface::InterfaceConfiguration state_interface_configuration() const override;
controller_interface::CallbackReturn on_configure(const State&) override;   // read params, subs/pubs
controller_interface::CallbackReturn on_activate(const State&) override;    // grab interface handles
controller_interface::CallbackReturn on_deactivate(const State&) override;
controller_interface::return_type update(const rclcpp::Time&, const rclcpp::Duration&) override;
```

Interface configuration example (claim `<joint>/position` command, read `<joint>/position`
state):

```cpp
controller_interface::InterfaceConfiguration MyController::command_interface_configuration() const {
  controller_interface::InterfaceConfiguration cfg;
  cfg.type = controller_interface::interface_configuration_type::INDIVIDUAL;
  for (const auto& j : params_.joints) cfg.names.push_back(j + "/position");
  return cfg;
}
// state_interface_configuration() is analogous.
// Use type = ALL or NONE when appropriate.
```

`update()` must be **realtime-safe** (no allocation/locks/logging on the hot path; use
`realtime_tools` buffers for data from subscriptions).

End the `.cpp` with:

```cpp
#include "pluginlib/class_list_macros.hpp"
PLUGINLIB_EXPORT_CLASS(my_ns::MyController, controller_interface::ControllerInterface)
```

**Parameters:** prefer `generate_parameter_library` (a `my_controller_parameters.yaml`
that generates a `Params` struct + validation) over manual `declare_parameter`.

### 2. Plugin description XML (e.g. `my_controller_plugin.xml`)

```xml
<library path="my_controller">   <!-- MUST match the add_library() target name -->
  <class name="my_ns/MyController"
         type="my_ns::MyController"
         base_class_type="controller_interface::ControllerInterface">
    <description>My controller.</description>
  </class>
</library>
```

`base_class_type` is **`controller_interface::ControllerInterface`** (not
`hardware_interface::SystemInterface` — that's the hardware side).

### 3. CMakeLists.txt

```cmake
find_package(controller_interface REQUIRED)
find_package(hardware_interface REQUIRED)
find_package(pluginlib REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_lifecycle REQUIRED)
find_package(realtime_tools REQUIRED)
find_package(generate_parameter_library REQUIRED)   # optional but recommended

generate_parameter_library(my_controller_parameters src/my_controller_parameters.yaml)

add_library(my_controller SHARED src/my_controller.cpp)
target_link_libraries(my_controller PUBLIC my_controller_parameters)
ament_target_dependencies(my_controller PUBLIC
  controller_interface hardware_interface pluginlib rclcpp rclcpp_lifecycle realtime_tools)

# Register with pluginlib -- base package is controller_interface (NOT hardware_interface):
pluginlib_export_plugin_description_file(controller_interface my_controller_plugin.xml)

install(TARGETS my_controller my_controller_parameters
        RUNTIME DESTINATION bin
        LIBRARY DESTINATION lib
        ARCHIVE DESTINATION lib)
install(DIRECTORY config launch DESTINATION share/${PROJECT_NAME})   # if you ship them
```

### 4. package.xml

```xml
<depend>controller_interface</depend>
<depend>hardware_interface</depend>
<depend>pluginlib</depend>
<depend>rclcpp</depend>
<depend>rclcpp_lifecycle</depend>
<depend>realtime_tools</depend>
<depend>generate_parameter_library</depend>
```

### 5. controllers.yaml (register + configure)

Declare the controller under `controller_manager`, then its params:

```yaml
controller_manager:
  ros__parameters:
    update_rate: 500  # Hz

    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster

    my_controller:
      type: my_ns/MyController        # MUST equal the plugin class name in the .xml

my_controller:
  ros__parameters:
    joints:
      - joint1
      - joint2
    interface_name: position
```

- `type` must match `<class name="...">` from the plugin XML exactly.
- The interface names you claim (`joint1/position`, ...) must be **exported by the
  hardware interface**; mismatch -> activation fails ("interface not available").

### 6. Launch file (CONFIGURE + SPAWN)  <-- key section

Two parts: (a) give `ros2_control_node` the controllers.yaml, (b) spawn the controllers.

```python
from launch import LaunchDescription
from launch.actions import RegisterEventHandler
from launch.event_handlers import OnProcessExit
from launch_ros.actions import Node
from launch_ros.substitutions import FindPackageShare
from launch.substitutions import PathJoinSubstitution

controllers = PathJoinSubstitution(
    [FindPackageShare("my_bringup"), "config", "controllers.yaml"])

control_node = Node(
    package="controller_manager",
    executable="ros2_control_node",
    parameters=[{"robot_description": robot_description}, controllers],  # <-- load YAML here
    output="both",
)

jsb_spawner = Node(
    package="controller_manager", executable="spawner",
    arguments=["joint_state_broadcaster", "-c", "/controller_manager"],
)

my_ctrl_spawner = Node(
    package="controller_manager", executable="spawner",
    arguments=["my_controller", "-c", "/controller_manager"],
)

# Spawn the broadcaster first, then the controller (ordering matters):
return LaunchDescription([
    control_node,
    jsb_spawner,
    RegisterEventHandler(OnProcessExit(target_action=jsb_spawner,
                                       on_exit=[my_ctrl_spawner])),
])
```

Spawner arg cheatsheet:
- `-c /controller_manager` : the CM node name (add namespace if any).
- `--param-file <yaml>`    : per-controller params if not already given to the CM.
- `--inactive`             : load+configure but don't activate.
- `--controller-manager-timeout N` : wait longer for the CM to come up.

Run / inspect:
```bash
ros2 launch my_bringup my_robot.launch.py
ros2 control list_controllers          # state: active / inactive / unconfigured
ros2 control list_hardware_interfaces  # which command/state interfaces exist & who claims them
```

Manual control (no spawner):
```bash
ros2 control load_controller my_controller --set-state active
ros2 control switch_controllers --activate my_controller --deactivate other
```

## Common failures / gotchas

1. **Interface names don't match the hardware.** `command/state_interface_configuration()`
   must request names the hardware actually exports (`<joint>/<interface>`). Check with
   `ros2 control list_hardware_interfaces`. Mismatch -> controller won't activate.

2. **Controller not listed in controllers.yaml** (or `type` typo) -> spawner errors
   "controller type not found" / "could not load". `type` must equal the plugin class name.

3. **Spawner ordering / claimed interfaces.** Two active controllers can't claim the same
   command interface. Spawn `joint_state_broadcaster` first (state-only), then command
   controllers; use `switch_controllers` to swap. Use `OnProcessExit` to sequence spawners.

4. **`update_rate` mismatch.** CM `update_rate` must be sensible vs the hardware; a
   controller can also set its own rate. Too-high rates + heavy `update()` -> overruns.

5. **Realtime-unsafe `update()`.** No `new`/`malloc`, no mutex, no logging, no
   blocking I/O on the hot path. Pass data in via `realtime_tools::RealtimeBuffer` from a
   subscription callback.

6. **pluginlib base package wrong.** Use
   `pluginlib_export_plugin_description_file(controller_interface ...)` — using
   `hardware_interface` here silently makes the controller undiscoverable.

7. **generate_parameter_library not linked.** If you use it, `target_link_libraries` the
   generated target and include its header, or params come back empty at runtime.

## Quick reference: files to touch

| File | What to add |
|------|-------------|
| `src/my_controller.cpp` (+`.hpp`) | class + `PLUGINLIB_EXPORT_CLASS` |
| `src/my_controller_parameters.yaml` | (optional) generate_parameter_library spec |
| `my_controller_plugin.xml` | `<library path="lib"><class base_class_type="controller_interface::ControllerInterface"/></library>` |
| `CMakeLists.txt` | add_library, deps, `pluginlib_export_plugin_description_file(controller_interface ...)`, install |
| `package.xml` | `<depend>` controller_interface / realtime_tools / ... |
| `config/controllers.yaml` | `<name>.type` under controller_manager + per-controller params |
| `*.launch.py` | pass YAML to `ros2_control_node`, `spawner` node(s), ordering |
