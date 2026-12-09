# System Architecture

This document describes the intended software architecture for the ROS 2 mobile robot simulation. Individual components remain planned until implemented and tested.

## System overview

The robot is intended to use a differential-drive base with simulated wheel odometry and a 2D LiDAR sensor. ROS 2 nodes will connect the robot description, Gazebo Classic simulation, sensor processing, mapping, localization, and navigation.

## Planned data flow

```mermaid
flowchart TD
    A[Teleoperation or Nav2] -->|/cmd_vel| B[Robot drive interface]
    B --> C[Differential-drive simulation]
    C --> D[Wheel odometry]
    C --> E[LiDAR sensor]
    D --> F[Robot state and TF]
    E --> G[Laser scan]
    F --> H[SLAM or localization]
    G --> H
    H --> I[Nav2]
    I -->|velocity commands| B
    F --> J[RViz2]
    G --> J
    H --> J
```

The diagram shows the intended control and sensor flow. The exact controller, command topic, and message type will be confirmed during implementation.

## Main subsystems

### 1. Robot description

Defines the robot links, joints, dimensions, wheel placement, and sensor mounting frames using URDF/Xacro.

### 2. Simulation — Gazebo Classic 11

Gazebo Classic 11 is the selected simulator for this project. ROS 2 communication will use `gazebo_ros_pkgs` and its Classic-compatible plugins and utilities. The development environment has reported Gazebo 11.10.2 and the ROS packages `gazebo_ros` and `gazebo_ros_pkgs`.

The next simulation milestone is to create a Classic SDF world, start Gazebo through the ROS integration, and spawn the existing robot description. The robot's drive and sensor plugins will be added and tested in separate steps. Gazebo Sim / Ignition and `ros_gz` are outside this project's selected stack.

### 3. Drive and odometry

The differential-drive model will receive velocity commands and provide odometry information. A Gazebo Classic-compatible drive plugin or controller will be selected during implementation. The exact command topic, odometry topic, and plugin configuration will be documented after testing.

### 4. LiDAR

A simulated 2D LiDAR is planned for publishing range measurements. Its scan topic, frame ID, update rate, and field of view will be recorded after verification.

### 5. Mapping and localization

SLAM Toolbox is planned for map creation. A localization configuration, such as AMCL with a saved map, is planned for repeatable navigation tests.

### 6. Navigation

Nav2 is planned to provide path planning, controller execution, and goal-based navigation.

### 7. Visualization and diagnostics

RViz2 and ROS 2 command-line tools will be used to inspect topics, TF frames, maps, sensor output, and navigation behaviour.

## Planned TF frame relationship

The intended frame structure is:

```text
map
└── odom
    └── base_footprint
        └── base_link
            ├── left_wheel_link
            ├── right_wheel_link
            └── lidar_link
```

The final TF tree may include additional frames depending on the selected robot model and ROS 2 controllers.

## Planned ROS 2 interfaces

| Interface | Intended purpose |
|---|---|
| `/cmd_vel` | Robot velocity command |
| `/odom` | Odometry estimate |
| `/scan` | 2D LiDAR measurements |
| `/tf` | Transform data |
| `/tf_static` | Fixed transforms |
| `/map` | Occupancy grid map |

Topic names and message types will be confirmed against the final configuration.

## Design considerations

- Maintain consistent frame naming.
- Ensure that sensor frame IDs match the TF tree.
- Use simulation time consistently when running in Gazebo Classic.
- Verify command velocity behaviour and emergency stopping before autonomous navigation tests.
- Keep mapping, localization, and navigation configurations modular.
- Record simulator, ROS 2, and package versions so the development environment can be reproduced.

## Related documentation

- [ROS 2 topics and interfaces](ros2-topics-and-interfaces.md)
- [TF frame tree](tf-tree.md)
- [SLAM and mapping](slam-and-mapping.md)
- [Navigation and Nav2](navigation-and-nav2.md)
- [Testing strategy](testing-strategy.md)
- [Technical references](references.md)
