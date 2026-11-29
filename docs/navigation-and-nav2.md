# Autonomous Navigation with Nav2

This document records the intended autonomous-navigation approach for the mobile robot simulation. Nav2 configuration and behaviour remain planned until they have been implemented and tested.

## Objective

Enable the mobile robot to accept a navigation goal, plan a collision-aware path, and follow that path through a mapped environment.

## Planned software components

- ROS 2 Humble
- Navigation2 (Nav2)
- RViz2
- A saved occupancy-grid map
- A localization component
- A differential-drive controller
- Simulated LiDAR and odometry

## Expected navigation data flow

1. A map is loaded by the map server.
2. A localization component estimates the robot pose in the map frame.
3. Nav2 receives a navigation goal.
4. The planner computes a path toward the goal.
5. The controller follows the path and generates velocity commands.
6. The robot drive interface applies the commands in simulation.
7. Sensor observations and costmaps help the navigation system account for obstacles.

## Prerequisites

- [ ] A valid map and metadata file are available.
- [ ] The robot model and drive interface are running.
- [ ] Odometry is publishing correctly.
- [ ] LiDAR scans are available.
- [ ] The TF tree connects map, odometry, robot base, and sensor frames.
- [ ] Simulation time is configured consistently.
- [ ] The robot footprint or radius is configured appropriately for the model.

## Planned navigation workflow

1. Start the simulator and spawn the robot.
2. Load the saved map.
3. Start localization and verify the estimated robot pose.
4. Launch Nav2 with parameters suitable for the robot's dimensions and speed.
5. Open RViz2 and inspect the map, localization estimate, costmaps, and planned path.
6. Set a reachable navigation goal.
7. Observe the planned path and robot motion.
8. Repeat with goals at different locations and orientations.
9. Test obstacle handling in a controlled simulation environment.
10. Record results, configuration changes, and known limitations.

## Key Nav2 concepts

| Component | Responsibility |
|---|---|
| Map server | Provides the static occupancy-grid map |
| Localization | Estimates robot pose relative to the map |
| Costmaps | Represent obstacles and navigation costs |
| Planner server | Computes a path to the goal |
| Controller server | Converts the path into motion commands |
| Behavior server | Runs recovery and behaviour actions |
| Lifecycle manager | Coordinates lifecycle transitions of managed nodes |

The exact Nav2 plugins and parameters will be selected and documented during implementation.

## Safety and testing considerations

- Begin with low linear and angular velocity limits.
- Use a simple, obstacle-free test environment first.
- Confirm that the robot stops when a goal is cancelled or the controller reports a failure.
- Test obstacle handling before increasing speed or environment complexity.
- Do not treat a successful simulation as proof of physical-robot safety.

## Planned evaluation scenarios

- Navigate from the centre of an open area to a nearby goal.
- Navigate through a corridor with sufficient clearance.
- Reach goals with different final orientations.
- Approach a static obstacle and verify collision-aware planning.
- Cancel a goal and verify that motion stops as expected.
- Repeat navigation from different initial robot poses.

## Completion checklist

- [ ] Map server loads the saved map.
- [ ] Localization estimate is stable and consistent with the map.
- [ ] Nav2 lifecycle nodes become active.
- [ ] A valid path is generated for a reachable goal.
- [ ] The robot follows the path.
- [ ] Obstacle handling is tested.
- [ ] Goal cancellation and failure behaviour are checked.
- [ ] Tested parameters and results are documented.

## Current status

Autonomous navigation is a planned feature. This document does not claim that Nav2 has been configured or that navigation tests have passed.
