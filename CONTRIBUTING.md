# Contributing

Thank you for your interest in improving this ROS 2 mobile robot simulation project.

This is a learning-oriented project. Contributions should be understandable, reproducible, and consistent with the project's documented design.

## Before making a change

1. Read the [project README](README.md) and relevant files in the [docs](docs/) directory.
2. Check the current project status. A planned feature must not be described as implemented or tested.
3. For a large change, open an issue or discuss the proposed approach before starting work.

## Development environment

The initial development baseline is:

- Ubuntu 22.04
- ROS 2 Humble
- Python 3 and/or C++, depending on the package
- colcon for building ROS 2 workspaces

Simulator and package versions must be recorded when they are selected and tested. Follow the compatibility notes in [References](docs/references.md), especially for the ROS 2 Humble and Gazebo pairing.

## Branch and commit conventions

Use short, descriptive branch names, for example:

- `docs/update-navigation-guide`
- `feature/robot-description`
- `fix/lidar-frame`

Use clear commit messages with an action and a concise subject, for example:

- `docs: update repository structure`
- `feat: add differential drive description`
- `fix: correct lidar frame orientation`
- `test: add robot model validation notes`

## Change guidelines

- Keep robot description, simulation, launch, configuration, and application code organized by purpose.
- Prefer clear names for packages, nodes, topics, frames, and parameters.
- Avoid hard-coding values that belong in configuration files.
- Keep units explicit: metres, seconds, kilograms, and radians where applicable.
- Update the relevant documentation when interfaces, frame names, dependencies, or system behaviour change.
- Do not add credentials, personal tokens, local environment files, build outputs, or large temporary recordings.
- Do not claim a test passed unless it was actually run. Include the environment and steps used.

## Testing expectations

For ROS 2 package changes, use the checks appropriate to the change. Typical commands include:

```bash
colcon build --symlink-install
colcon test
colcon test-result --verbose
```

These commands are examples, not a claim that every package or test is currently available. Also run relevant launch, topic, TF, simulation, or navigation checks when those components exist.

## Pull request checklist

- [ ] The change has a clear purpose and scope.
- [ ] File and package names follow the existing structure.
- [ ] Relevant documentation has been updated.
- [ ] Tests or validation steps are described accurately.
- [ ] No build artifacts, secrets, or unrelated files are included.
- [ ] Known limitations and untested behaviour are stated.

## Current project status

The repository currently contains planning and technical documentation. Robot packages, simulation assets, and executable navigation features will be added and validated in later development stages.
