# TF Frame Tree

This document describes the intended coordinate-frame relationships for the mobile robot. The tree is provisional and must be updated to match the actual URDF, robot-state publisher, drive controller, and localization configuration.

## Planned frame hierarchy

```text
map
└── odom
    └── base_footprint
        └── base_link
            ├── left_wheel_link
            ├── right_wheel_link
            └── lidar_link
```

## Frame responsibilities

| Frame | Description | Expected transform source |
|---|---|---|
| `map` | Global reference frame for the mapped environment | SLAM or localization |
| `odom` | Locally continuous odometry reference frame | Odometry / drive controller |
| `base_footprint` | Planar projection of the robot base | Robot model or base controller |
| `base_link` | Main body reference frame | Fixed joint or robot-state publisher |
| `left_wheel_link` | Left wheel reference frame | Robot model and joint state |
| `right_wheel_link` | Right wheel reference frame | Robot model and joint state |
| `lidar_link` | LiDAR sensor reference frame | Fixed sensor mount |

## Transform ownership

The intended transform chain is:

1. `map → odom`: published by the SLAM or localization system.
2. `odom → base_footprint`: published by the odometry source.
3. `base_footprint → base_link`: fixed relationship defined by the robot model, if both frames are used.
4. `base_link → lidar_link`: fixed sensor mounting transform.
5. Wheel transforms: derived from the robot description and joint states.

Each child frame should have one authoritative parent in the TF tree. Avoid multiple nodes publishing competing transforms for the same parent-child pair.

## Frame conventions

- Use metres for translation.
- Use radians for rotational quantities.
- Use consistent, descriptive frame names.
- Ensure every sensor message uses the correct frame ID.
- Keep the robot's planar navigation frames aligned with the selected Nav2 configuration.

## Planned inspection commands

Once the robot and relevant ROS 2 nodes are running:

```bash
ros2 run tf2_tools view_frames
ros2 run tf2_ros tf2_echo odom base_link
ros2 topic echo /tf --once
ros2 topic echo /tf_static --once
```

The exact frame pair in the `tf2_echo` command may need to be changed to match the final frame names.

## Validation checklist

- [ ] Confirm the complete TF tree is connected.
- [ ] Confirm there are no duplicate transform publishers.
- [ ] Confirm the LiDAR frame exists and is oriented correctly.
- [ ] Confirm odometry updates the expected base frame.
- [ ] Confirm the localization system publishes the map-to-odometry transform.
- [ ] Check timestamps and simulation-time configuration.
- [ ] Save a frame-tree diagram after successful validation.

## Current status

The frame hierarchy is a design proposal only. It has not yet been validated against a running robot model.
