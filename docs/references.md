# Technical References

This page collects primary documentation and project resources for the planned ROS 2 mobile robot simulation. These references are learning and implementation resources; listing a source does not mean that the related feature has already been implemented.

## ROS 2 Humble

- [ROS 2 Humble documentation](https://docs.ros.org/en/humble/) — main documentation for the project's target ROS 2 distribution.
- [ROS 2 tutorials](https://docs.ros.org/en/humble/Tutorials.html) — workspaces, packages, nodes, topics, services, actions, launch files, and tools.
- [Creating a ROS 2 package](https://docs.ros.org/en/humble/How-To-Guides/Creating-A-ROS-2-Package.html) — package creation guidance.
- [Building a ROS 2 workspace](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html) — colcon workspace workflow.
- [URDF tutorials](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/URDF-Main.html) — robot links, joints, visual and collision geometry, and Xacro.
- [RViz user guide](https://docs.ros.org/en/humble/Tutorials/Intermediate/RViz/RViz-Main.html) — visualizing robot models and ROS data.
- [robot_state_publisher](https://github.com/ros/robot_state_publisher) — publishes robot link transforms from a robot description and joint states.
- [tf2 documentation](https://docs.ros.org/en/humble/Concepts/Intermediate/About-Tf2.html) — coordinate frames and transform concepts.

## Gazebo simulation

- [Gazebo documentation](https://gazebosim.org/docs/) — documentation for modern Gazebo.
- [Installing Gazebo with ROS](https://gazebosim.org/docs/fortress/ros_installation/) — ROS/Gazebo installation and compatibility guidance for Fortress.
- [ROS 2 integration with Gazebo](https://gazebosim.org/docs/fortress/ros2_integration/) — communication between ROS 2 and Gazebo through the integration packages.
- [Gazebo Classic end-of-life notice](https://classic.gazebosim.org/tutorials/?tut=ros2_overview) — Gazebo Classic reached end of life in January 2025.

**Project compatibility decision:** ROS 2 Humble is the target distribution. Gazebo Fortress is the intended modern Gazebo pairing to investigate first because it is the officially paired Gazebo release for Humble. The exact packages and installation will be verified in the development environment before implementation. Gazebo Classic is not the default target because it is end of life.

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

1. Prefer documentation matching ROS 2 Humble and the selected simulator version.
2. Check package compatibility before installing dependencies.
3. Record the exact package versions and commands that are actually used.
4. Link implementation decisions to the relevant documentation where useful.
5. Recheck links and compatibility when the environment or ROS distribution changes.

Last reviewed: 2026-11-29.
