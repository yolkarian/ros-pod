# ROS DevPod Containers

This repository provides two DevPod-compatible devcontainers for ROS package
development with local Docker and VSCodium:

- `./.devcontainer/ros1/devcontainer.json` for ROS 1 Noetic on Ubuntu 20.04
- `./.devcontainer/ros2/devcontainer.json` for ROS 2 Jazzy on Ubuntu 24.04

Both containers are build-focused. They include ROS base tooling, compilers,
debuggers, `rosdep`, `vcstool`, and editor settings/extensions for VSCodium.

**Prerequisites**:

- [DevPod](https://devpod.sh) CLI
- [DevPod](https://devpod.sh) Desktop (Optional recommended for managing dev containers)
- [Docker](https://docs.docker.com/get-docker/)
- [VSCodium](https://vscodium.com)

DevPod also supports other IDEs such as VS Code, Cursor, etc., but they may 
require additional setup.


## One-time local setup

Add the Docker provider to DevPod and optionally make `codium` the default IDE:

```bash
devpod provider add docker
devpod ide use codium
```

## Start the ROS 1 container

```bash
devpod up . \
  --id ros-pod-ros1 \
  --provider docker \
  --ide codium \
  --devcontainer-path ./.devcontainer/ros1/devcontainer.json
```

Inside the workspace shell:

```bash
echo "$ROS_DISTRO"
# noetic
```

## Start the ROS 2 container

```bash
devpod up . \
  --id ros-pod-ros2 \
  --provider docker \
  --ide codium \
  --devcontainer-path ./.devcontainer/ros2/devcontainer.json
```

Inside the workspace shell:

```bash
echo "$ROS_DISTRO"
# jazzy
```

## Rebuild after changing container config

Use the same workspace ID and add `--recreate`:

```bash
devpod up . \
  --id ros-pod-ros2 \
  --provider docker \
  --ide codium \
  --devcontainer-path ./.devcontainer/ros2/devcontainer.json \
  --recreate
```

Swap `ros-pod-ros2` and the devcontainer path for the ROS 1 variant.

## Manage existing workspaces

DevPod tracks these containers as named workspaces:

- ROS 1 workspace: `ros-pod-ros1`
- ROS 2 workspace: `ros-pod-ros2`

Check what exists and whether it is running:

```bash
devpod list
devpod status ros-pod-ros1
devpod status ros-pod-ros2
```

Stop a running workspace without deleting its state:

```bash
devpod stop ros-pod-ros1
devpod stop ros-pod-ros2
```

Start an existing stopped workspace again:

```bash
devpod up ros-pod-ros1 --provider docker --ide codium
devpod up ros-pod-ros2 --provider docker --ide codium
```

Open a shell in a running workspace:

```bash
ssh ros-pod-ros1.devpod
ssh ros-pod-ros2.devpod
```

Recreate the container after changing `Dockerfile` or `devcontainer.json`
while keeping the workspace itself:

```bash
devpod up ros-pod-ros1 --recreate
devpod up ros-pod-ros2 --recreate
```

Reset the workspace from a clean slate if you want DevPod to throw away the
existing container and workspace contents and rebuild everything:

```bash
devpod up ros-pod-ros1 --reset
devpod up ros-pod-ros2 --reset
```

Delete a workspace completely when you no longer need it:

```bash
devpod delete ros-pod-ros1
devpod delete ros-pod-ros2
```
