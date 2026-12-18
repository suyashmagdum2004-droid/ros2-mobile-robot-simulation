# ROS 2 Mobile Robot Simulation

A learning and development project to design, simulate, and validate a differential-drive mobile robot using ROS 2. The planned system includes robot modelling, simulation, sensor integration, mapping, localization, and autonomous navigation.

> **Project status:** The provisional robot model has been inspected in RViz2 and successfully spawned in Gazebo Classic by the user. A Gazebo Classic differential-drive plugin is now configured in the Xacro model. Runtime movement and odometry checks are the next validation step; LiDAR simulation, SLAM, and Nav2 remain planned.

## Project goals

- Build a differential-drive robot model using URDF/Xacro.
- Simulate the robot and its environment.
- Integrate a 2D LiDAR and wheel odometry.
- Visualize the robot, sensor data, and coordinate frames in RViz2.
- Create an occupancy-grid map using SLAM Toolbox.
- Localize the robot on a saved map.
- Navigate to goals and evaluate obstacle handling using Nav2.
- Document the design, tests, results, and limitations.

## Technology stack

| Area | Technology |
|---|---|
| Operating system | Ubuntu 22.04 |
| Robotics middleware | ROS 2 Humble |
| Simulator | Gazebo Classic 11 |
| ROS-Gazebo integration | `gazebo_ros_pkgs` |
| Robot description | URDF / Xacro |
| Visualization | RViz2 |
| Mapping | SLAM Toolbox (planned) |
| Localization and navigation | Nav2 (planned) |
| Build system | colcon / ament |

**Simulator decision:** This project uses Gazebo Classic 11 with `gazebo_ros_pkgs`, matching the simulator installed and verified in the development environment on 2026-12-09. Gazebo Classic is a legacy, end-of-life simulator, but it is retained as the explicit target for this learning project. Gazebo Sim / Ignition and `ros_gz` are not part of the project stack.

## Repository structure

```text
ros2-mobile-robot-simulation/
├── .gitignore
├── LICENSE
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── development-notes.md
│   ├── hardware-specifications.md
│   ├── navigation-and-nav2.md
│   ├── references.md
│   ├── ros2-topics-and-interfaces.md
│   ├── slam-and-mapping.md
│   ├── system-architecture.md
│   ├── testing-strategy.md
│   └── tf-tree.md
└── src/
    ├── mobile_robot_description/
    │   ├── CMakeLists.txt
    │   ├── package.xml
    │   ├── launch/
    │   │   └── display.launch.py
    │   ├── rviz/
    │   │   └── display.rviz
    │   └── urdf/
    │       └── mobile_robot.urdf.xacro
    └── mobile_robot_gazebo/
        ├── CMakeLists.txt
        ├── package.xml
        ├── launch/
        │   └── simulation.launch.py
        └── worlds/
            └── empty.world
```

## Documentation guide

| Document | What it covers |
|---|---|
| [Development notes](docs/development-notes.md) | Milestones, engineering decisions, and progress log |
| [System architecture](docs/system-architecture.md) | Subsystems and expected data flow |
| [Hardware specifications](docs/hardware-specifications.md) | Provisional robot hardware and measurements to collect |
| [ROS 2 topics and interfaces](docs/ros2-topics-and-interfaces.md) | Planned topics, message types, and interface checks |
| [TF frame tree](docs/tf-tree.md) | Planned coordinate frames and transform ownership |
| [SLAM and mapping](docs/slam-and-mapping.md) | Mapping workflow and map quality checks |
| [Navigation and Nav2](docs/navigation-and-nav2.md) | Autonomous navigation design and test scenarios |
| [Testing strategy](docs/testing-strategy.md) | Staged verification and test record template |
| [Technical references](docs/references.md) | Official documentation and compatibility resources |
| [Contributing](CONTRIBUTING.md) | Guidelines for changes and validation |

## Robot description package

The first package is `mobile_robot_description`. It currently contains:

- A ROS 2 ament_cmake package manifest and build file.
- A provisional differential-drive robot model in Xacro.
- A launch file that starts robot_state_publisher, joint_state_publisher_gui, and RViz2.

The model includes a chassis, two continuous wheel joints, a fixed caster, and a LiDAR mounting link. Its dimensions and inertial values are illustrative starting values, not measured hardware specifications. Update them when the design is finalized.

## Gazebo Classic simulation package

The `mobile_robot_gazebo` package has now been added. It contains:

- A basic Gazebo Classic SDF world with a ground plane, sun, and physics settings.
- A launch file that starts Gazebo Classic, starts robot_state_publisher, and requests the robot spawn through the `gazebo_ros` spawn entity tool.

The robot model now includes a Gazebo Classic `gazebo_ros_diff_drive` plugin configured for `/cmd_vel` (`geometry_msgs/msg/Twist`) and `/odom` (`nav_msgs/msg/Odometry`). The plugin is configured to publish the `odom` to `base_footprint` transform. These interfaces still require runtime verification. A simulated LiDAR plugin has not yet been added.

## Build and display

The following commands are the intended build and display procedure for an Ubuntu 22.04 / ROS 2 Humble environment:

```bash
source /opt/ros/humble/setup.bash
cd ~/ros2-mobile-robot-simulation
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
ros2 launch mobile_robot_description display.launch.py
```

To launch the Gazebo Classic world and attempt to spawn the robot:

```bash
ros2 launch mobile_robot_gazebo simulation.launch.py
```

The user has confirmed that the robot spawns in Gazebo Classic. After rebuilding, relaunch Gazebo to validate the differential-drive plugin.

When RViz2 opens, set the Fixed Frame to `base_footprint` and add a **RobotModel** display if it is not already shown. The Joint State Publisher GUI should allow the wheel joints to be moved for a basic model inspection.

## Gazebo Classic environment check

The development machine was checked on 2026-12-09:

- `gazebo --version` reported Gazebo Classic **11.10.2**.
- `ros2 pkg list` included `gazebo_ros`, `gazebo_ros_pkgs`, and `gazebo_ros2_control`.

The user subsequently confirmed that the robot spawns in Gazebo Classic. Differential-drive movement and odometry still require testing.

## Development status

| Component | Status |
|---|---|
| Repository setup and planning documentation | Completed |
| Robot description package scaffold | Created |
| Provisional differential-drive Xacro model | Created and visually inspected in RViz2 |
| ROS 2 Humble environment | Verified by user |
| Gazebo Classic 11 and ROS integration packages | Installed and package-discovery verified |
| Gazebo Classic world and spawn launch scaffold | Created; runtime test pending |
| Robot spawn in Gazebo Classic | User-confirmed working |
| Differential-drive plugin configuration | Added; runtime test pending |
| Differential-drive movement and odometry | Configured; runtime test pending |
| Simulated LiDAR and odometry | Planned |
| SLAM mapping | Planned |
| Localization | Planned |
| Nav2 autonomous navigation | Planned |
| Integration testing and demonstration | Planned |

## Contribution

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Documentation updates should distinguish clearly between planned work, implemented features, and tested results.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
