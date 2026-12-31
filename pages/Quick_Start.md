(ros-2)=
(quick-start)=

# Quick Start

Connect to D1 and read your first status message. This page runs ROS 2 commands on the robot's onboard computer over SSH and **does not send motion commands**.

```{note}
This page is for ROS 2 application development. For C++ joint control or CAN FD communication, see the [low-level SDK](SDK_Development.md).
```

(start-environment)=

## Before you start

- **Robot environment:** Ubuntu 22.04 and ROS 2 Humble are recommended for development and debugging.
- **Connection:** Connect your development computer to the robot via USB Type-C, then use SSH.
- **Safety:** Read the product instructions and confirm how to perform an emergency stop. Keep the first verification read-only.

```{warning}
Use the USB Type-C port closest to the Ethernet port. Do not use the flashing cable for debugging, as this may put the system into flashing mode. If Windows does not recognize the USB network adapter, see [Environment & network](Environment.md) for driver setup.
```

(connect-robot)=

## Connect to the robot

To access the robot's system, wait **about 10 seconds after powering on the robot**, then connect your own USB Type-C cable to the **Type-C port closest to the Ethernet port**, as shown below.

<img src="../_static/robot_connect.png" alt="USB Type-C port for connecting to the robot" width="500">

Run this in a terminal on your **development computer**:

```bash
ssh robot@192.168.42.1
```

The original manual lists `ddt` as the initial password. If it was changed before delivery, use the actual password. After logging in, run all subsequent commands in **this SSH session**.

```{tip}
Need Wi-Fi or Ethernet? See [Environment & network](Environment.md). This page uses USB networking for a minimal check without changing the existing network configuration.
```

(load-environment)=

## Load the ROS 2 environment

Run this in the **robot's terminal**:

```bash
source /opt/d1_ros2/env.sh
```

`/opt/d1_ros2/env.sh` loads ROS 2 Humble, the `/opt/d1_ros2` workspace, and `/opt/d1_ros2/namespace.sh`, and sets `ROS_DOMAIN_ID=42` and `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp` (bound to the `lo` loopback interface by default, **for local communication on the robot only**).

```{tip}
- To discover the robot's ROS 2 nodes across the network from a development computer, see [D1 ROS 2 Startup Services and Cross-Host Discovery](D1_ROS2_Network_Config.md).
- On older system images without `env.sh`, manually run `source /opt/ros/humble/setup.bash`, `source /opt/d1_ros2/setup.bash`, and `source /opt/d1_ros2/namespace.sh`, then set `ROS_DOMAIN_ID=42` and `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp`.
```

Check the robot's namespace:

```bash
printf '%s\n' "$ROBOT_NS"
```

The output should be the device's namespace, not a blank line. Subsequent commands use `$ROBOT_NS`; do not copy another robot's serial number.

(read-status)=

## Read status

List the currently visible topics:

```bash
ros2 topic list
```

Find `/<your_namespace>/joint_states` in the list, then read the joint feedback:

```bash
ros2 topic echo /$ROBOT_NS/joint_states --qos-reliability best_effort
```

A continuous stream of joint-state messages confirms that this status-reading path is working. Press **Ctrl+C** to stop reading; this does not send motion commands.

(query-controller)=

## Query the controller configuration

This service only queries the state; it does not switch controllers:

```bash
ros2 service call /$ROBOT_NS/command/get_controller_status std_srvs/srv/Trigger
```

In the original manual, `biped` indicates the biped-wheeled configuration and `quadruped` indicates the quadruped configuration. Refer to the actual response from your device.

(query-version)=

## Check versions

Use your current SSH session for the package and MCU checks. Check the remote controller directly on the device.

| Component | How to check |
| --- | --- |
| `d1-ros2` package | Run `dpkg -l d1-ros2`. |
| MCU (motion control firmware) | Stop `d1_command`, `d1_bringup`, and `d1_system` to free the CAN bus, then run `can-app -Version`. See the [MCU version check](mcu-version) for the service commands. |
| Remote controller, transmitter, and receiver | Open **Firmware Query** in the remote controller’s settings menu. |

```{tip}
The version queries above read version information without sending motion commands. If you stopped the three services for the MCU check, restart them as needed with `sudo systemctl start d1_command.service d1_bringup.service d1_system.service`.

For the PMS, BMS, docking adapter, Box, P10 and M15 motors, and receiver ELRS firmware, see the [component version reference](component-versions).
```

```{tip}
You have completed connection, environment setup, and read-only status checks. Next, choose the interface documentation for your task; there is no need to read every control parameter first.
```

(start-troubleshooting)=

## Not seeing the expected results?

| Symptom | Check first |
| --- | --- |
| SSH cannot connect | Type-C port, network-adapter driver, and USB network connection |
| `ros2` command not found | Whether you are in the robot's SSH session and have run `source /opt/d1_ros2/env.sh` |
| Empty namespace | Whether `/opt/d1_ros2/env.sh` and `/opt/d1_ros2/namespace.sh` exist and were sourced |
| No topics or messages | Check `ROS_DOMAIN_ID` and `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp`, run `ros2 daemon stop && ros2 daemon start`, and check the `d1_system` / `d1_bringup` / `d1_command` service status |

For more connection settings, see [Environment & network](Environment.md). For hardware issues, see the [FAQ](FAQ.md).

(next-steps)=

## Next steps

- [ROS 2 interface reference](ROS2_Reference.md): Controller queries, state switching, and SDK control examples.
- [D1 ROS 2 Startup Services and Cross-Host Discovery](D1_ROS2_Network_Config.md): Cross-host DDS discovery and systemd service diagnostics.
- [Simulation & deployment](sim2sim_sim2real.md): Understand the simulation workflow before developing on hardware.
- [Policy & parameter tuning](Control_Tuning.md): Policy replacement, FSM, and controller configuration.
- [Low-level SDK (C++ / CAN FD)](SDK_Development.md): An alternative development path covering the bundled `ddt_hardware` SDK and public examples.
