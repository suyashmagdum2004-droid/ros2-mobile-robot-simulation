# SLAM and Mapping

This document describes the planned mapping workflow for the ROS 2 mobile robot simulation. The procedures below are a design and test plan; mapping is not considered implemented until it has been run and validated in the simulator.

## Objective

Use simulated 2D LiDAR data and robot motion information to build an occupancy-grid map of an environment. The resulting map can later be used for localization and autonomous navigation.

## Planned software

- ROS 2 Humble
- SLAM Toolbox
- RViz2
- A simulated 2D LiDAR
- A differential-drive robot model with odometry

Exact package versions and configuration parameters will be recorded after the environment is installed and tested.

## Expected data flow

1. The simulator publishes LiDAR measurements on the configured scan topic.
2. The drive or odometry component publishes the robot's odometry estimate.
3. The robot description and state publishers provide the required sensor and base transforms.
4. SLAM Toolbox consumes the scan, odometry, and TF data.
5. SLAM Toolbox estimates the robot trajectory and builds an occupancy-grid map.
6. RViz2 displays the map, robot pose, and sensor observations.

## Prerequisites

Before starting a mapping session, verify:

- [ ] The robot model is spawned and its drive system is running.
- [ ] The LiDAR scan topic is publishing valid messages.
- [ ] The scan message frame exists in the TF tree.
- [ ] Odometry is publishing with consistent timestamps.
- [ ] The required transform chain between odometry, robot base, and LiDAR is available.
- [ ] Simulation time is configured consistently across relevant nodes.

## Planned mapping workflow

1. Launch the simulator and robot.
2. Start the required robot-state, sensor, and odometry publishers.
3. Launch the selected SLAM Toolbox configuration.
4. Open RViz2 and add the map and laser scan displays.
5. Drive the robot slowly through the environment, covering corridors and open areas.
6. Avoid abrupt turns and excessive speed where possible to reduce poor scan matching.
7. Inspect the map for gaps, duplicated walls, distortion, and unexplored areas.
8. Save the map only after checking that it is suitable for the intended navigation tests.

## Map quality checks

A useful map should:
- Represent walls and obstacles consistently.
- Avoid obvious duplicated or heavily distorted structures.
- Have sufficient coverage of the intended test area.
- Use the expected map frame.
- Be saved with its associated metadata and configuration.

## Planned map artifacts

The mapping stage is expected to produce:
- An occupancy-grid image, commonly a YAML-referenced PGM or PNG file.
- A map metadata YAML file.
- A short record of the environment and mapping parameters used.

Generated maps should be committed only when they are useful project assets. Large or temporary recordings should not be added without a clear reason.

## Troubleshooting guide

| Symptom | Checks |
|---|---|
| No map appears | Confirm scan topic, SLAM node status, and RViz2 map display |
| Scan appears offset | Check LiDAR frame and fixed sensor transform |
| Map bends or duplicates | Check odometry quality, timestamps, and scan matching |
| TF extrapolation errors | Check clock settings and transform timestamps |
| Map has large unknown areas | Check exploration coverage and sensor field of view |

## Completion checklist

- [ ] SLAM Toolbox starts without errors.
- [ ] Laser scans are correctly aligned with the robot.
- [ ] The robot can move while the map updates.
- [ ] The map is inspected for distortion and missing coverage.
- [ ] The map and metadata are saved.
- [ ] The procedure and tested parameters are recorded.

## Current status

SLAM and mapping are planned features. No successful mapping run is claimed by this document.
