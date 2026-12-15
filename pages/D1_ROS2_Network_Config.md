# D1 ROS 2 Startup Services and Cross-Host Discovery

This page explains how to start D1's ROS 2 services automatically at boot, configure Cyclone DDS network discovery, and connect a development computer to the robot.

## Configuration Goals

- Start the robot's ROS 2 services automatically at boot.
- Configure ROS Domain ID (factory default `42`; `69` is used below as a custom example) and Cyclone DDS centrally via `/opt/d1_ros2/env.sh`.
- Discover the robot's ROS 2 nodes from a development computer over a wired network.
- Prevent the ROS 2 daemon from using the wrong RMW implementation.
- Prevent node startup failures when `eth0` is not yet ready at boot.

## Network Parameters

| Device | Network Interface | IPv4 Address | ROS Domain ID | RMW Implementation |
| ------ | ----------------- | ------------ | ------------- | ------------------ |
| D1 robot | `eth0` | `192.168.19.90/24` | `69` (example; default `42`) | `rmw_cyclonedds_cpp` |
| Development computer | `eno1` | `192.168.19.93/24` | `69` (must match robot) | `rmw_cyclonedds_cpp` (recommended) |

Before configuring the system, confirm that the development computer can reach the robot:

```bash
ping -c 3 192.168.19.90
```

## Robot ROS 2 Environment

The robot's login shell and systemd services both load the ROS 2 environment through `/opt/d1_ros2/env.sh`. Add the following to the end of `/home/robot/.bashrc`:

```bash
# D1 ROS 2 environment
source /opt/d1_ros2/env.sh
```

Do not configure `/opt/ros/humble/setup.bash` and `ROS_DOMAIN_ID` separately, as this can cause the login shell and systemd services to use different RMW or Domain settings.

By default, `/opt/d1_ros2/env.sh` binds to the `lo` loopback interface (local-only communication) and sets `ROS_DOMAIN_ID=42`. For cross-host discovery, edit `/opt/d1_ros2/env.sh` to set `CYCLONEDDS_INTERFACE` to the active network interface (such as `eth0`), and adjust `ROS_DOMAIN_ID` as needed:

```bash
export ROS_DOMAIN_ID=69
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI="file:///opt/d1_ros2/cyclonedds.xml"

# Defaults to lo (local-only); set to the actual interface (e.g. eth0) for cross-host discovery
export CYCLONEDDS_INTERFACE="${CYCLONEDDS_INTERFACE:-eth0}"
```

Whenever `CYCLONEDDS_INTERFACE` is not `lo`, `env.sh` automatically derives the following settings to avoid IP fragmentation beyond the Ethernet MTU:

- `CYCLONEDDS_MULTICAST=true` (`false` when set to `lo`)
- `CYCLONEDDS_MAX_MESSAGE_SIZE=1400` (`65500` when set to `lo`)

```{note}
- On older system images that have a separate `/opt/d1_ros2/ros2.env`, set `ROS_DOMAIN_ID` and `ROS_LOCALHOST_ONLY=0` in `ros2.env` and specify the interface directly in `cyclonedds.xml`. Current `d1-ros2` releases consolidate all configuration into `/opt/d1_ros2/env.sh`.
- Upgrading the `d1-ros2` package resets `/opt/d1_ros2/env.sh` to its default values. Re-check or restore custom interface and `ROS_DOMAIN_ID` settings after an OTA upgrade.
```

## Cyclone DDS Network Configuration

`/opt/d1_ros2/cyclonedds.xml` on the robot uses environment variable placeholders populated by `env.sh` for the interface name, multicast setting, and maximum message size, so **it normally does not need manual editing**:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<CycloneDDS xmlns="https://cdds.io/config">
  <Domain>
    <General>
      <Interfaces>
        <NetworkInterface name="${CYCLONEDDS_INTERFACE}" priority="default" multicast="${CYCLONEDDS_MULTICAST}" />
      </Interfaces>
      <AllowMulticast>default</AllowMulticast>
      <MaxMessageSize>${CYCLONEDDS_MAX_MESSAGE_SIZE} B</MaxMessageSize>
      <FragmentSize>1280 B</FragmentSize>
    </General>
    <Discovery>
      <ParticipantIndex>auto</ParticipantIndex>
      <MaxAutoParticipantIndex>99</MaxAutoParticipantIndex>
    </Discovery>
  </Domain>
</CycloneDDS>
```

If `CYCLONEDDS_INTERFACE` remains at its default `lo`, ROS 2 nodes can only be discovered locally on the robot, and an external development computer cannot discover the robot's topics.

## systemd Startup Services

The robot enables the following three primary services at boot (the package also installs `d1_logger.service` for on-demand bag/log recording and `d1h_with_arm.service` for robotic-arm inertia computation, both disabled by default):

| Service | Components Started |
| ------- | ------------------ |
| `d1_system.service` | `crsf_joy`, `system_status_broadcaster` (RC input, hardware feedback, and system diagnostics) |
| `d1_bringup.service` | `controller_manager`, RL / odometry controller plugins, `robot_state_publisher` |
| `d1_command.service` | `teleop_command`, `command_gateway`, `controller_switcher` (RC processing, SDK arbitration, and configuration switching) |

The services start in this order:

```text
d1_system.service
        ↓
d1_bringup.service
        ↓
d1_command.service
```

### Wait for eth0 to Be Ready

When Cyclone DDS is configured to use `eth0`, the services must wait for that interface to obtain an IPv4 address. Create the following files:

```text
/etc/systemd/system/d1_system.service.d/wait-for-eth0.conf
/etc/systemd/system/d1_bringup.service.d/wait-for-eth0.conf
/etc/systemd/system/d1_command.service.d/wait-for-eth0.conf
```

Use the same content in all three files:

```ini
[Unit]
Wants=network-online.target
After=network-online.target NetworkManager-wait-online.service

[Service]
ExecStartPre=/usr/bin/timeout 60 /bin/bash -c 'until /usr/sbin/ip -4 -o address show dev eth0 scope global | /usr/bin/grep -q "inet "; do /usr/bin/sleep 1; done'
```

Apply the configuration:

```bash
sudo systemctl daemon-reload
sudo systemctl enable d1_system.service
sudo systemctl enable d1_bringup.service
sudo systemctl enable d1_command.service
```

Restart the services in dependency order:

```bash
sudo systemctl stop d1_command.service d1_bringup.service d1_system.service
sudo systemctl start d1_system.service
sudo systemctl start d1_bringup.service
sudo systemctl start d1_command.service
```

## Development Computer Configuration

It is recommended to install and use `rmw_cyclonedds_cpp` on the development computer as well to avoid cross-RMW discovery and QoS compatibility issues:

```bash
sudo apt install ros-humble-rmw-cyclonedds-cpp
```

Add the following to the end of `~/.bashrc` on the development computer (`ROS_DOMAIN_ID` must match the robot):

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=69
export ROS_LOCALHOST_ONLY=0
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

If the development computer has multiple network interfaces (for example, both Wi-Fi and wired `eno1`), create a local `cyclonedds.xml` similar to the robot's configuration and set `CYCLONEDDS_URI` to bind to the interface connected to the robot.

Apply and verify the configuration:

```bash
source ~/.bashrc
echo "$ROS_DOMAIN_ID"
echo "$ROS_LOCALHOST_ONLY"
echo "$RMW_IMPLEMENTATION"
```

Expected output:

```text
69
0
rmw_cyclonedds_cpp
```

## Refresh the ROS 2 Daemon

If the robot's topics are still missing after changing the environment, stop the old daemon and start it again:

```bash
ros2 daemon stop
ros2 daemon start
ros2 topic list
```

You can also bypass the daemon to check DDS discovery directly:

```bash
ros2 topic list --no-daemon
```

When discovery is working, you should see topics with the robot's namespace, for example:

```text
/d15039751/joint_states
/d15039751/robot_description
/d15039751/command/cmd_twist
/d15039751/system_status_broadcaster/diagnostic
/tf
/tf_static
```

## Status Checks

Check the services on the robot:

```bash
systemctl is-enabled d1_system.service d1_bringup.service d1_command.service
systemctl is-active d1_system.service d1_bringup.service d1_command.service
```

View logs from the current boot:

```bash
journalctl -b -u d1_system.service \
  -u d1_bringup.service \
  -u d1_command.service --no-pager
```

Check the network interface, controller plugins, and lifecycle nodes:

```bash
ip -4 -br address show dev eth0
source /opt/d1_ros2/env.sh
ros2 control list_controllers -c /$ROBOT_NS/controller_manager
ros2 lifecycle get /$ROBOT_NS/system_status_broadcaster
ros2 lifecycle get /$ROBOT_NS/crsf_joy
ros2 lifecycle get /$ROBOT_NS/teleop_command
ros2 lifecycle get /$ROBOT_NS/command_gateway
ros2 lifecycle get /$ROBOT_NS/controller_switcher
```

During normal operation, all five lifecycle nodes should report `active [3]`, and the active configuration's `*_rl_controller` and `*_wheeled_legged_odometry` plugins in `controller_manager` should be `active`.

## Troubleshooting

### Only `/parameter_events` and `/rosout` Are Visible

This usually means the ROS 2 daemon is using the wrong RMW implementation. Check the daemon:

```bash
pgrep -af ros2-daemon
```

On the robot, the output should include:

```text
--ros-domain-id 69 --rmw-implementation rmw_cyclonedds_cpp
```

Reload the environment and refresh the daemon:

```bash
source /opt/d1_ros2/env.sh
ros2 daemon stop
ros2 daemon start
```

### The Development Computer Cannot See the Robot's Topics

Check the environment in the current terminal first, rather than only checking the `.bashrc` file:

```bash
echo "$ROS_DOMAIN_ID"
```

If the output is `42`, the current terminal still has the old environment. Run:

```bash
source ~/.bashrc
ros2 daemon stop
ros2 daemon start
```

### `eth0: does not match an available interface`

This error means that `eth0` did not exist or had not obtained an IPv4 address when the service started. Confirm that all three systemd drop-in files are installed, then run:

```bash
sudo systemctl daemon-reload
sudo systemctl restart d1_system.service
sudo systemctl restart d1_bringup.service
sudo systemctl restart d1_command.service
```
