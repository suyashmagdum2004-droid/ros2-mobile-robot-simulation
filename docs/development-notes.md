# Development Notes

This document records the development plan, engineering decisions, and verified progress for the ROS 2 mobile robot simulation.

## Development approach

The project is being developed incrementally. Each subsystem will be documented, implemented, and tested before it is treated as complete. Planning documents describe intended behaviour; they are not evidence that a feature is running.

## Milestones

### Milestone 1 — Repository and documentation
- [x] Create the project repository.
- [x] Add the project overview.
- [x] Create the initial development roadmap.
- [x] Document the system architecture.
- [x] Document provisional hardware requirements.
- [x] Document ROS 2 topics and interfaces.
- [x] Document the planned TF frame tree.
- [x] Document SLAM and mapping workflow.
- [x] Document Nav2 navigation workflow.
- [x] Define a staged testing strategy.
- [x] Add license and contribution guidance.
- [x] Add technical references and update the README repository tree.
- [x] Create the first robot-description package files.
- [ ] Record the exact Ubuntu, ROS 2, and simulator versions installed in the development environment.

### Milestone 2 — ROS 2 environment and workspace
- [ ] Verify Ubuntu and ROS 2 installations.
- [ ] Build the robot-description package with colcon.
- [ ] Resolve and record any missing dependencies.
- [ ] Verify the package can be launched from the installed workspace.

### Milestone 3 — Robot description
- [x] Create an initial chassis, wheel, caster, and LiDAR-link Xacro model using provisional values.
- [ ] Confirm dimensions and inertial values.
- [ ] Validate the Xacro and URDF output.
- [ ] Visualize the robot in RViz2.
- [ ] Inspect wheel joint axes and the TF tree.

### Milestone 4 — Simulation
- [ ] Confirm the Gazebo release and ROS integration packages.
- [ ] Prepare the simulation launch configuration.
- [ ] Add a simple test world.
- [ ] Spawn the robot in the simulator.
- [ ] Verify differential-drive motion.

### Milestone 5 — Sensors and visualization
- [ ] Integrate simulated LiDAR.
- [ ] Verify the scan topic and frame.
- [ ] Verify odometry output.
- [ ] Inspect TF relationships in RViz2.

### Milestone 6 — Mapping and navigation
- [ ] Configure SLAM Toolbox.
- [ ] Create and save a test map.
- [ ] Configure localization.
- [ ] Configure Nav2 and test goal navigation.
- [ ] Test obstacle handling and safe stopping.

## Engineering decisions

- Keep simulation configuration separate from robot description files.
- Use clear frame names and document the TF tree.
- Record ROS 2 topics, message types, and expected frame IDs.
- Keep tunable parameters in configuration files rather than scattering constants through code.
- Test each subsystem independently before integrating it with the navigation stack.
- Use ROS 2 Humble as the initial middleware baseline.
- Investigate Gazebo Fortress as the simulator pairing for Humble; do not default to Gazebo Classic because it reached end of life in January 2025.
- The initial robot geometry and inertial values are provisional placeholders. They must be reviewed before being used for physics simulation or physical hardware.
- Mark a feature complete only after its implementation has been checked.

## Progress log

| Date | Update |
|---|---|
| 2026-11-24 | Created the repository overview and initial development documentation. |
| 2026-11-29 | Completed the first documentation set, added license and contribution guidance, added technical references, and updated repository navigation and simulator compatibility notes. |
| 2026-12-09 | Added the initial mobile_robot_description package scaffold, provisional differential-drive Xacro model, and display launch file. Build and RViz validation remain pending. |

## Current verified state

- The repository contains project planning and technical documentation.
- The first robot-description package files are committed, but no ROS 2 build or RViz validation has yet been performed.
- No simulation world, drive controller, simulated LiDAR, SLAM configuration, or Nav2 configuration has been implemented.
- No simulation, mapping, navigation, or integration test is claimed as passed.

## Status policy

A task is marked complete only after its implementation has been checked. Planned work must not be presented as a tested feature. Test records must include the environment, procedure, observed result, and relevant evidence.
