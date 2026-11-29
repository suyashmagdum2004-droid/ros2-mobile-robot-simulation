# ROS 2 Mobile Robot Simulation

A learning and development project to design, simulate, and validate a differential-drive mobile robot using ROS 2. The planned system includes robot modelling, simulation, sensor integration, mapping, localization, and autonomous navigation.

> **Project status:** Documentation and system planning are in progress. The robot model, simulation, SLAM, and Nav2 have not yet been implemented or verified. Status labels will be updated only after actual testing.

## Project goals

- Build a differential-drive robot model using URDF/Xacro.
- Simulate the robot and its environment.
- Integrate a 2D LiDAR and wheel odometry.
- Visualize the robot, sensor data, and coordinate frames in RViz2.
- Create an occupancy-grid map using SLAM Toolbox.
- Localize the robot on a saved map.
- Navigate to goals and evaluate obstacle handling using Nav2.
- Document the design, tests, results, and limitations.

## Planned technology stack

| Area | Planned technology |
|---|---|
| Operating system | Ubuntu 22.04 |
| Robotics middleware | ROS 2 Humble |
| Application languages | Python (rclpy) and C++ (rclcpp), as needed |
| Robot description | URDF / Xacro |
| Simulation | Gazebo Fortress with ROS integration, subject to environment verification |
| Visualization | RViz2 |
| Mapping | SLAM Toolbox |
| Localization and navigation | Nav2 |
| Build system | colcon / ament |

**Simulator note:** Gazebo Classic reached end of life in January 2025. The project will investigate Gazebo Fortress first because it is the officially paired modern Gazebo release for ROS 2 Humble. The final installation and package compatibility must be verified before simulation development begins. See [Technical References](docs/references.md).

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
└── src/                         # Planned; not created yet
    └── mobile_robot_description/
        ├── CMakeLists.txt
        ├── package.xml
        ├── launch/
        ├── urdf/
        ├── worlds/
        └── rviz/
```

The `src/` tree is a proposed future structure, not a set of files currently present in the repository.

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

## Development status

| Component | Status |
|---|---|
| Repository setup and planning documentation | Completed |
| ROS 2 environment verification | Pending |
| Differential-drive robot description | Planned |
| Gazebo simulation | Planned |
| LiDAR and odometry integration | Planned |
| SLAM mapping | Planned |
| Localization | Planned |
| Nav2 autonomous navigation | Planned |
| Integration testing and demonstration | Planned |

## Getting started

The repository is currently documentation-only. There are no ROS 2 packages to build yet. Once the first package is added, this section will include verified installation, dependency, build, and launch commands.

## Contribution

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Documentation updates should distinguish clearly between planned work, implemented features, and tested results.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
