# Technical References

This page collects primary documentation and project resources for the ROS 2 mobile robot simulation. These references are learning and implementation resources; listing a source does not mean that the related feature has already been implemented.

## ROS 2 Humble

- [ROS 2 Humble documentation](https://docs.ros.org/en/humble/) — main documentation for the project's target ROS 2 distribution.
- [ROS 2 tutorials](https://docs.ros.org/en/humble/Tutorials.html) — workspaces, packages, nodes, topics, services, actions, launch files, and tools.
- [Creating a ROS 2 package](https://docs.ros.org/en/humble/How-To-Guides/Creating-A-ROS-2-Package.html) — package creation guidance.
- [Building a ROS 2 workspace](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html) — colcon workspace workflow.
- [URDF tutorials](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/URDF-Main.html) — robot links, joints, visual and collision geometry, and Xacro.
- [RViz user guide](https://docs.ros.org/en/humble/Tutorials/Intermediate/RViz/RViz-Main.html) — visualizing robot models and ROS data.
- [robot_state_publisher](https://github.com/ros/robot_state_publisher) — publishes robot link transforms from a robot description and joint states.
- [tf2 documentation](https://docs.ros.org/en/humble/Concepts/Intermediate/About-Tf2.html) — coordinate frames and transform concepts.

## Gazebo Classic 11

- [Gazebo Classic documentation](https://classic.gazebosim.org/) — Gazebo Classic tutorials and reference material.
- [Gazebo Classic ROS 2 overview](https://classic.gazebosim.org/tutorials/?tut=ros2_overview) — overview of using Gazebo Classic with ROS 2.
- [gazebo_ros_pkgs repository](https://github.com/ros-simulation/gazebo_ros_pkgs) — ROS integration packages, launch utilities, and Gazebo Classic plugins.
- [gazebo_ros_pkgs documentation](https://github.com/ros-simulation/gazebo_ros_pkgs/tree/ros2) — ROS 2 branch and package-specific resources.
- [ROS 2 Humble package index: gazebo_ros](https://index.ros.org/p/gazebo_ros/) — package metadata and distribution information.

**Project compatibility decision:** The selected environment is ROS 2 Humble with Gazebo Classic 11 and `gazebo_ros_pkgs`. On 2026-12-09, the development machine reported Gazebo 11.10.2 and ROS package discovery for `gazebo_ros` and `gazebo_ros_pkgs`. Gazebo Classic is end-of-life, but remains the chosen simulator for this project. Gazebo Sim / Ignition and `ros_gz` are not part of the selected stack.

## Mapping and navigation

- [SLAM Toolbox repository](https://github.com/SteveMacenski/slam_toolbox) — ROS 2 2D SLAM package, configuration, and usage information.
- [Nav2 documentation](https://docs.nav2.org/) — navigation concepts, setup guides, configuration, and tutorials.
- [Nav2 GitHub repository](https://github.com/ros-navigation/navigation2) — source code and package information.
- [AMCL documentation](https://docs.nav2.org/configuration/packages/configuring-amcl.html) — particle-filter localization for a known map.

## Robot control and interfaces

- [ros2_control documentation for Humble](https://control.ros.org/humble/index.html) — controller manager, hardware interfaces, and controller concepts.
- [diff_drive_controller](https://control.ros.org/humble/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html) — differential-drive controller configuration and interfaces.
- [ROS 2 message definitions](https://github.com/ros2/common_interfaces) — standard message packages such as geometry_msgs, nav_msgs, and sensor_msgs.

## How references are used

1. Prefer documentation matching ROS 2 Humble and Gazebo Classic 11.
2. Check package compatibility before installing dependencies.
3. Record the exact package versions and commands that are actually used.
4. Link implementation decisions to the relevant documentation where useful.
5. Recheck links and compatibility when the environment or ROS distribution changes.

Last reviewed: 2026-12-09.
