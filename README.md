# reBot Arm ROS 2

ROS 2 packages for the reBot Arm B601 DM and RS, including hardware control,
MoveIt configuration, RViz, and RS MuJoCo simulation.

This quick start uses the ROS 2 Jazzy dev container on a Linux host. See the
[full guide](docs/README.md) for DM setup, manual installation, API examples,
MoveIt, and troubleshooting.

## Dev Container

1. Clone the repository and its low-level control SDK:

   ```bash
   git clone --recurse-submodules https://github.com/CollaborativeRoboticsLab/reBotArm.git
   ```

2. Open the cloned `reBotArm` folder in VS Code and select **Dev Containers:
   Reopen in Container**. The container initializes the pinned submodule on
   creation. The configuration uses host networking, privileged access, and
   GPU passthrough; the host must support those settings.

3. In a container terminal, build and source the workspace:

   ```bash
   cd ~/colcon_ws
   source /opt/ros/jazzy/setup.bash
   colcon build --symlink-install
   source install/setup.bash
   ```

   A regular `colcon build` also works. Source the ROS and workspace setup
   files in each new terminal before running ROS commands.

For an existing checkout, initialize the SDK from the repository directory:

```bash
git submodule update --init --recursive
```

The container installs the Python dependencies separately. The SDK currently
declares Python `<3.12`; the Jazzy container uses its source checkout directly,
so complete hardware operation on Python 3.12 is not yet validated.

## Hardware connection and startup

Connect the RS arm and its USB-to-CAN adapter. RS uses SocketCAN, so the adapter
appears as a network interface such as `can0`, not necessarily a serial device.
Check and, if needed, bring it up at 1 Mbps:

```bash
ip -details link show can0
sudo ip link set can0 up type can bitrate 1000000
ip -details -statistics link show can0
```

The container shares the host network, so changing `can0` also changes it on
the host. If the interface is already up, check its bitrate before changing it.

**The following command connects to real hardware.** Clear the workspace,
secure the arm, and be ready to stop it before launching. The default model is
DM, so select RS explicitly. Startup enables the arm, closes the gripper, and
moves to safe home. Shutdown also homes the arm and disables it by default:

```bash
source install/setup.bash
ros2 launch rebotarm_bringup bringup.launch.py model:=rs channel:=can0
```

To skip startup homing, add `home_on_startup:=false` to the launch command.

In another sourced terminal, inspect the published joint states:

```bash
ros2 topic echo --once /rebotarm/joint_states
```

## Robot Initialization

1. Enable the arm (This is supported to happen automatically on startup)

```bash
source install/setup.bash
ros2 service call /rebotarm/enable std_srvs/srv/Trigger
```

2. Move the TCP to a target pose:

```bash
source install/setup.bash
ros2 action send_goal /rebotarm/move_to_pose rebotarm_msgs/action/MoveToPose \
  "{target_pose: {position: {x: 0.30, y: 0.0, z: 0.30}, orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}}, duration: 2.0}"
```

`move_to_pose` executes through the SDK end-pose controller. The arm control
mode is selected by `rebotarm_hardware.yaml`: DM defaults to `posvel`, RS
defaults to `mit`.

3. Close the gripper and return to safe home:

```bash
source install/setup.bash
ros2 service call /rebotarm/safe_home std_srvs/srv/Trigger
```

4. Disable the arm (This is supported to happen automatically on shutdown/node exit)

```bash
source install/setup.bash
ros2 service call /rebotarm/disable std_srvs/srv/Trigger
```

## MoveIt

Before starting MoveIt, ensure the hardware bringup is running and the arm is enabled.
Startup homes the arm by default. To home it again, use the service call below.

```bash
source install/setup.bash
ros2 service call /rebotarm/safe_home std_srvs/srv/Trigger
```

> Note: Check the published joint states if MoveIt reports a start state outside
> its configured limits; homing does not guarantee every reading is in range.

To use MoveIt with the real arm, keep the hardware bringup running in its
terminal. Confirm `/rebotarm/joint_states` is publishing, then launch MoveIt in
another sourced terminal:

```bash
source install/setup.bash
ros2 launch rebotarm_moveit_config hardware.launch.py model:=rs
```

For simulated RS hardware, stop the real hardware bringup first, then run:

```bash
source install/setup.bash
ros2 launch rebotarm_moveit_config demo.launch.py model:=rs
```

Plan and inspect trajectories before execution. Executing a trajectory in the
hardware configuration can move the real arm.

## Documentation

- [Full guide](docs/README.md)
- [简体中文](docs/README_zh.md)
- [API reference](docs/API_zh.md)
- [RS MuJoCo simulation](rebotarm_mujoco_rs/README.md)