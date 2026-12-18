# ROS 2 Topics and Interfaces

This document is a planning reference for the ROS 2 interfaces expected in the mobile robot simulation. Topic names and message types must be checked against the final launch files and selected controllers before being treated as verified.

## Planned topic interfaces

| Topic | Expected message type | Purpose | Status |
|---|---|---|---|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | Linear and angular velocity command to the Gazebo Classic differential-drive plugin | Configured; runtime test pending |
| `/odom` | `nav_msgs/msg/Odometry` | Wheel-based odometry published by the Gazebo Classic differential-drive plugin | Configured; runtime test pending |
| `/scan` | `sensor_msgs/msg/LaserScan` | 2D LiDAR measurements | Planned |
| `/tf` | `tf2_msgs/msg/TFMessage` | Dynamic coordinate transforms | Planned |
| `/tf_static` | `tf2_msgs/msg/TFMessage` | Static coordinate transforms | Planned |
| `/map` | `nav_msgs/msg/OccupancyGrid` | Occupancy grid map | Planned |

## Interface descriptions

### Velocity command — `/cmd_vel`

The Gazebo Classic differential-drive plugin is configured to subscribe to `/cmd_vel` using `geometry_msgs/msg/Twist`. The command carries:
- `linear.x`: forward or backward velocity in metres per second.
- `angular.z`: yaw rotation rate in radians per second.

Other components of the Twist message are expected to remain zero for a planar differential-drive robot unless the controller configuration specifies otherwise.

### Odometry — `/odom`

The Gazebo Classic differential-drive plugin is configured to publish `/odom` as `nav_msgs/msg/Odometry`, with `odom` as the odometry frame and `base_footprint` as the robot base frame. The plugin is also configured to publish the `odom` to `base_footprint` transform. Runtime topic and TF checks are still required.

### LiDAR scan — `/scan`

The LaserScan message is expected to contain range measurements from the simulated 2D LiDAR. The message's `header.frame_id` must match the LiDAR frame in the robot's TF tree.

### Transform topics — `/tf` and `/tf_static`

These topics carry coordinate transforms used to relate the map, odometry, robot base, and sensor frames. Dynamic transforms and fixed transforms must be published by the appropriate ROS 2 components.

### Map — `/map`

The occupancy grid is expected to be published by the mapping or map-server component. Its frame is commonly `map`.

## Planned verification commands

After the relevant nodes are implemented and running, use:

```bash
ros2 topic list
ros2 topic info /cmd_vel
ros2 topic info /odom
ros2 topic info /scan
ros2 topic echo /odom --once
ros2 topic echo /scan --once
ros2 interface show geometry_msgs/msg/Twist
ros2 interface show nav_msgs/msg/Odometry
ros2 interface show sensor_msgs/msg/LaserScan
```

These commands are verification steps for a future running system; they have not yet been executed as part of this documentation update.

## Compatibility note

Controller and navigation packages can use different command message configurations. In particular, confirm whether the selected drive controller expects `geometry_msgs/msg/Twist` or a stamped command message. Record any remappings and message conversions in the package documentation.

## Interface completion checklist

- [x] Configure the velocity command topic and message type in the Gazebo Classic differential-drive plugin.
- [ ] Verify `/cmd_vel` at runtime.
- [x] Configure the odometry topic, frame IDs, and publisher in the Gazebo Classic differential-drive plugin.
- [ ] Verify `/odom` and its TF at runtime.
- [ ] Confirm LiDAR topic, frame ID, and scan configuration.
- [ ] Confirm map topic and map frame.
- [ ] Inspect dynamic and static TF publishers.
- [ ] Record any topic remappings used by launch files.
