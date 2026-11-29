# Testing Strategy

This document defines how the ROS 2 mobile robot simulation will be tested as development progresses. Tests should be performed in stages so that faults can be isolated before subsystems are integrated.

## Testing principles

- Test one subsystem at a time before full-system integration.
- Record the software versions and configuration used for each test.
- Keep expected behaviour and observed results separate.
- Do not mark a feature complete until its acceptance checks pass.
- Save useful screenshots, logs, and configuration files as project evidence.
- Repeat important tests after changes to robot geometry, controllers, or sensor configuration.

## Test levels

### 1. Static configuration checks

Review URDF/Xacro files, package metadata, launch files, and parameter files for syntax and consistency.

Planned checks:
- [ ] Robot description parses successfully.
- [ ] Link and joint names are unique and consistent.
- [ ] Required package dependencies are declared.
- [ ] Launch and parameter file paths are correct.

### 2. Robot model checks

Inspect the robot model in RViz2 and verify its geometry and coordinate frames.

Planned checks:
- [ ] Robot links appear in the expected locations.
- [ ] Wheel joints have the intended axes and origins.
- [ ] LiDAR frame is positioned and oriented correctly.
- [ ] TF tree is connected without duplicate parent-child publishers.

### 3. Simulation checks

Run the robot in the selected simulator and inspect its basic behaviour.

Planned checks:
- [ ] Robot spawns without model errors.
- [ ] Robot remains stable in the test world.
- [ ] Forward and reverse commands produce the expected motion.
- [ ] Rotation commands produce the expected turning direction.
- [ ] Robot stops when the velocity command is stopped or cancelled.

### 4. Sensor and odometry checks

Verify that sensor messages and motion estimates are usable by downstream ROS 2 components.

Planned checks:
- [ ] LiDAR publishes scan messages at the expected rate.
- [ ] Scan frame ID matches the TF tree.
- [ ] Odometry messages are published.
- [ ] Odometry changes consistently with robot motion.
- [ ] Timestamps and simulation-time settings are consistent.

### 5. Mapping checks

Evaluate SLAM behaviour in a known simulation environment.

Planned checks:
- [ ] SLAM receives scan and odometry data.
- [ ] Map updates while the robot moves.
- [ ] Walls and obstacles appear in plausible locations.
- [ ] Saved map files can be loaded again.

### 6. Navigation checks

Evaluate localization and autonomous movement using a saved map.

Planned checks:
- [ ] Localization initializes successfully.
- [ ] Nav2 nodes become active.
- [ ] Reachable goals produce valid paths.
- [ ] Robot follows paths without contacting obstacles.
- [ ] Cancelled goals result in a stop.
- [ ] Navigation failures are reported and handled appropriately.

## Example command-line inspection

The following commands can help inspect a running ROS 2 system:

```bash
ros2 node list
ros2 topic list
ros2 topic info /scan
ros2 topic echo /odom --once
ros2 run tf2_tools view_frames
```

Run only commands for topics and packages that exist in the current implementation. These are suggested inspection commands, not evidence that the system has already passed the tests.

## Test record template

Use this template when recording an actual test:

| Field | Record |
|---|---|
| Test ID | Unique identifier |
| Date | Date of test |
| Software environment | Ubuntu and ROS 2 versions |
| Component | Subsystem being tested |
| Procedure | Steps performed |
| Expected result | Intended behaviour |
| Observed result | What actually happened |
| Status | Pass / Fail / Blocked / Not run |
| Evidence | Screenshot, log, or file reference |
| Notes | Issues and follow-up actions |

## Defect tracking

For each failure:
1. Record the exact error message and relevant log output.
2. Note the launch command and configuration used.
3. Identify the smallest subsystem that reproduces the issue.
4. Change one relevant item at a time.
5. Repeat the test and record whether the behaviour changed.

## Project acceptance criteria

The simulation will be considered ready for a basic demonstration only after the robot model, drive behaviour, sensor data, mapping, localization, and goal navigation have each been tested and the results documented.

## Current status

This is a test plan. No tests are marked as passed until actual execution results are recorded.
