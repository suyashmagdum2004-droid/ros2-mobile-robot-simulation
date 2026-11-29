# ROS 2 Topics and Interfaces

This document is a planning reference for the ROS 2 interfaces expected in the mobile robot simulation. Topic names and message types must be checked against the final launch files and selected controllers before being treated as verified.

## Planned topic interfaces

| Topic | Expected message type | Purpose | Status |
|---|---|---|---|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | Linear and angular velocity command | Planned |
| `/odom` | `nav_msgs/msg/Odometry` | Estimated robot motion | Planned |
| `/scan` | `sensor_msgs/msg/LaserScan` | 2D LiDAR measurements | Planned |
| `/tf` | `tf2_msgs/msg/TFMessage` | Dynamic coordinate transforms | Planned |
| `/tf_static` | `tf2_msgs/msg/TFMessage` | Static coordinate transforms | Planned |
| `/map` | `nav_msgs/msg/OccupancyGrid` | Occupancy grid map | Planned |

## Interface descriptions

### Velocity command — `/cmd_vel`

The velocity command is intended to carry:
- `linear.x`: forward or backward velocity in metres per second.
- `angular.z`: yaw rotation rate in radians per second.

Other components of the Twist message are expected to remain zero for a planar differential-drive robot unless the controller configuration specifies otherwise.

### Odometry — `/odom`

The odometry message is expected to provide an estimate of the robot's pose and velocity. Its header frame is commonly `odom`, while its child frame is commonly `base_footprint` or `base_link`. The final choice must match the TF configuration.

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

- [ ] Confirm the velocity command topic and message type.
- [ ] Confirm odometry topic, frame IDs, and publisher.
- [ ] Confirm LiDAR topic, frame ID, and scan configuration.
- [ ] Confirm map topic and map frame.
- [ ] Inspect dynamic and static TF publishers.
- [ ] Record any topic remappings used by launch files.
