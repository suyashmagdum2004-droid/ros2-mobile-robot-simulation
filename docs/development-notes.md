# Development Notes

This document records the development plan, engineering decisions, and verified progress for the ROS 2 mobile robot simulation.

## Development approach

The project is being developed incrementally. Each subsystem will be documented, implemented, and tested before it is treated as complete. Planning documents describe intended behaviour; they are not evidence that a feature is running.

## Milestones

### Milestone 1 — Repository and documentation
- [x] Create the project repository.
- [x] Add the project overview and development roadmap.
- [x] Document system architecture and provisional hardware requirements.
- [x] Document ROS 2 topics, TF frames, SLAM, Nav2, and testing strategy.
- [x] Add license, contribution guidance, and technical references.
- [x] Create the first robot-description package files.
- [x] Standardize project documentation on Gazebo Classic 11 and `gazebo_ros_pkgs`.

### Milestone 2 — ROS 2 environment and workspace
- [x] Verify ROS 2 Humble is available in the development environment.
- [x] Verify Gazebo Classic 11 is installed.
- [x] Verify `gazebo_ros` and `gazebo_ros_pkgs` are discoverable by ROS 2.
- [ ] Build the robot-description package with colcon and record the result.
- [ ] Resolve and record any missing dependencies.
- [ ] Verify the package can be launched from the installed workspace.

### Milestone 3 — Robot description
- [x] Create an initial chassis, wheel, caster, and LiDAR-link Xacro model using provisional values.
- [x] Open and visually inspect the robot model in RViz2.
- [ ] Confirm dimensions and inertial values.
- [ ] Validate the Xacro and URDF output with command-line checks.
- [ ] Inspect wheel joint axes and the TF tree.

### Milestone 4 — Gazebo Classic simulation
- [ ] Create a Gazebo Classic SDF test world.
- [ ] Prepare a launch configuration using `gazebo_ros`.
- [ ] Spawn the robot in Gazebo Classic.
- [ ] Verify the robot remains stable in the world.
- [ ] Add and verify differential-drive control.
- [ ] Verify odometry output.

### Milestone 5 — Sensors and visualization
- [ ] Integrate a Gazebo Classic-compatible simulated LiDAR plugin.
- [ ] Verify the scan topic and frame.
- [ ] Inspect sensor and robot TF relationships in RViz2.

### Milestone 6 — Mapping and navigation
- [ ] Configure SLAM Toolbox.
- [ ] Create and save a test map.
- [ ] Configure localization.
- [ ] Configure Nav2 and test goal navigation.
- [ ] Test obstacle handling and safe stopping.

## Engineering decisions

- Use ROS 2 Humble as the middleware baseline.
- Use Gazebo Classic 11 as the selected simulator and `gazebo_ros_pkgs` for ROS 2 integration.
- Keep simulation configuration separate from robot description files.
- Use clear frame names and document the TF tree.
- Record ROS 2 topics, message types, and expected frame IDs.
- Keep tunable parameters in configuration files rather than scattering constants through code.
- Test each subsystem independently before integrating it with the navigation stack.
- The initial robot geometry and inertial values are provisional placeholders. They must be reviewed before being used for physics simulation or physical hardware.
- Gazebo Classic is a legacy, end-of-life simulator. It is retained because it is the explicitly selected environment for this learning project; the repository should not mix in Gazebo Sim / Ignition or `ros_gz` instructions.
- Mark a feature complete only after its implementation has been checked.

## Progress log

| Date | Update |
|---|---|
| 2026-11-24 | Created the repository overview and initial development documentation. |
| 2026-11-29 | Completed the first documentation set, added license and contribution guidance, and added technical references. |
| 2026-12-09 | Added the initial mobile_robot_description package scaffold, provisional differential-drive Xacro model, and display launch file. |
| 2026-12-09 | User verified Gazebo Classic 11.10.2 and ROS package discovery for `gazebo_ros`, `gazebo_ros_pkgs`, and `gazebo_ros2_control`. Standardized the project documentation on Gazebo Classic 11. |

## Current verified state

- The repository contains project planning and technical documentation.
- The robot-description package files are committed and the model has been visually inspected in RViz2.
- The development machine reports Gazebo Classic 11.10.2.
- ROS 2 package discovery reports `gazebo_ros`, `gazebo_ros_pkgs`, and `gazebo_ros2_control`.
- The robot has not yet been spawned in Gazebo Classic.
- No simulation drive test, simulated LiDAR test, SLAM run, or Nav2 navigation test is claimed as passed.

## Status policy

A task is marked complete only after its implementation has been checked. Planned work must not be presented as a tested feature. Test records must include the environment, procedure, observed result, and relevant evidence.
