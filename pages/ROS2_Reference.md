# ROS 2 interface reference

Use ROS 2 topics, services, and parameters to access D1's control functions. First-time users should complete [connection and status checks](Quick_Start.md). This page does not document the low-level CAN FD SDK.

```{admonition} Hardware control
:class: warning
This page includes examples that move the robot. Before running them, verify the robot configuration, namespace, and delivered software version, and follow the operating conditions in the product safety instructions. Motion examples are not required for read-only verification.
```

To read the robot's estimated pose and velocity, see [Using odometry](Odometry.md).

## ROS 2 SDK

D1's ROS 2 software stack packages high-level state machines, safety arbitration, and hardware feedback into standard ROS 2 nodes and topics. Users can read robot status via ROS 2 topics and services, or send motion commands after enabling SDK mode.

Load the environment and list active topics:

```bash
source /opt/d1_ros2/env.sh
ros2 topic list
```

Common core topics (using `d13007137` as an example namespace; always use `$ROBOT_NS` on your robot):

```text
/d13007137/command/cmd_key                         # Arbitrated FSM command (read-only observation; do not bypass gateway)
/d13007137/command/cmd_pose                        # Arbitrated pose command
/d13007137/command/cmd_twist                       # Arbitrated velocity command
/d13007137/command/user_command                    # SDK control input (ddt_msgs/msg/UserCommand)
/d13007137/command_gateway/sdk_mode                # Active SDK mode status (std_msgs/msg/Bool)
/d13007137/imu_sensor_broadcaster/imu              # IMU data (sensor_msgs/msg/Imu)
/d13007137/joint_states                            # Joint position, velocity, and effort (sensor_msgs/msg/JointState)
/d13007137/joy                                     # Remote controller / joystick input (sensor_msgs/msg/Joy)
/d13007137/rl_controller/fsm                       # Current RL controller FSM state (std_msgs/msg/String)
/d13007137/rl_controller/joint_command             # Actual RL controller output for debugging (read-only, not a control input)
/d13007137/robot_description                       # Current robot URDF description
/d13007137/switcher/controller_status              # Biped/quadruped configuration and switching status (ddt_msgs/msg/ControllerStatus)
/d13007137/system_status_broadcaster/battery/F_battery # Front / primary unit battery status (named after URDF *_battery link)
/d13007137/system_status_broadcaster/battery/R_battery # Rear / secondary unit battery status (quadruped configuration)
/d13007137/system_status_broadcaster/box/top_box       # Top box lock status (optional accessory)
/d13007137/system_status_broadcaster/box/bottom_box    # Bottom box lock status (optional accessory)
/d13007137/system_status_broadcaster/diagnostic        # System and subsystem diagnostics (DiagnosticArray)
/d13007137/system_status_broadcaster/dock              # Docking mechanism status (ddt_msgs/msg/DockStatus)
/d13007137/system_status_broadcaster/dock_ex           # Docking estimation and link diagnostics (ddt_msgs/msg/DockExStatus)
/d13007137/system_status_broadcaster/dock_nfc          # Docking mechanism NFC status (ddt_msgs/msg/DockNfcStatus)
/d13007137/system_status_broadcaster/motors            # Motor status summary (ddt_msgs/msg/MotorStatuses)
/odom                                              # Wheeled-legged odometry (nav_msgs/msg/Odometry)
/tf
/tf_static
```

If robot topics are missing, append the following to `/home/robot/.bashrc`, run `source ~/.bashrc`, and refresh the ROS 2 daemon (`ros2 daemon stop && ros2 daemon start`):

```bash
source /opt/d1_ros2/env.sh
```

```{note}
- The `battery/<battery_link>` and `box/<box_link>` suffixes are instantiated during node configuration from the default robot URDF (`d1`, i.e., `F_battery` / `R_battery` and `top_box` / `bottom_box`). Refer to `ros2 topic list` on your robot for exact topic names.
- Most sensor and motion topics (`joint_states`, `imu`, `motors`, `battery/*`, `box/*`) use `BEST_EFFORT` QoS—append `--qos-reliability best_effort` if `ros2 topic echo` prints nothing. `dock`, `dock_ex`, and `dock_nfc` use `RELIABLE + VOLATILE`. Latched status topics (`/rl_controller/fsm`, `/command_gateway/sdk_mode`, `/switcher/controller_status`) use `RELIABLE + TRANSIENT_LOCAL`.
```

(api-controller-state)=
### Get or set the quadruped / biped controller status

1. Query the current configuration:

```bash
source /opt/d1_ros2/env.sh
ros2 service call /$ROBOT_NS/command/get_controller_status std_srvs/srv/Trigger "{}"
# response:
# std_srvs.srv.Trigger_Response(success=True, message='biped') # 'quadruped' indicates quadruped mode
```

2. Switch between quadruped and biped configurations:

```bash
source /opt/d1_ros2/env.sh
# true: quadruped; false: biped
ros2 service call /$ROBOT_NS/command/set_controller_status std_srvs/srv/SetBool "{data: false}"
# response:
# std_srvs.srv.SetBool_Response(success=True, message='biped')
```

````{note}
A `success=True` response from `set_controller_status` only indicates that the request passed pre-checks and initiated the switch; it does not mean the controller set and URDF have finished switching. Confirm completion with the following read-only commands (a unit docked as the secondary/slave unit cannot initiate a configuration switch):

```bash
ros2 topic echo /$ROBOT_NS/switcher/controller_status --once --qos-reliability reliable --qos-durability transient_local
ros2 control list_controllers -c /$ROBOT_NS/controller_manager
```
````

(api-command)=
### Upper-level Command SDK interface

After enabling SDK mode (either via menu page 1 item `03` on the remote controller or via the ROS 2 service below), `command_gateway` switches to accepting `/$ROBOT_NS/command/user_command` and stops forwarding the remote controller's velocity, pose, and FSM key inputs (system safety diagnostics, timeout protection, and RC telemetry remain active).

**Example repository:** [D1-ROS2-SDK-Demo](https://github.com/DDTRobot/D1-ROS2-SDK-Demo.git)

#### 1. Toggle SDK mode

Call the `/$ROBOT_NS/command/set_sdk_mode` service exposed by `command_gateway`, and verify the active state via `/$ROBOT_NS/command_gateway/sdk_mode`:

```bash
source /opt/d1_ros2/env.sh

# Enable SDK mode (rejected if docked as the secondary/slave unit)
ros2 service call /$ROBOT_NS/command/set_sdk_mode std_srvs/srv/SetBool "{data: true}"

# Verify actual SDK mode status (data: true means active)
ros2 topic echo /$ROBOT_NS/command_gateway/sdk_mode --once --qos-reliability reliable --qos-durability transient_local

# Disable SDK mode and restore remote controller input
ros2 service call /$ROBOT_NS/command/set_sdk_mode std_srvs/srv/SetBool "{data: false}"
```

```{tip}
The legacy `ros2 param set /$ROBOT_NS/teleop_command use_sdk true/false` call remains supported (internally forwarded to `/$ROBOT_NS/command/set_sdk_mode`), but new code should call the service directly and monitor `/$ROBOT_NS/command_gateway/sdk_mode`.
```

#### 2. Send control commands via `command/user_command`

`/$ROBOT_NS/command/user_command` (`ddt_msgs/msg/UserCommand`) combines state-machine switching, velocity control, and pose control. Keep the following in mind:

- **QoS:** The gateway subscribes with `BEST_EFFORT / VOLATILE`; specify `--qos-reliability best_effort` when publishing.
- **Full-state message and heartbeat timeout:** `UserCommand` is a full-state command (not an incremental patch) and must be published continuously while SDK control is active. If no message arrives for `teleop_timeout` (default `2.0 s`), the gateway triggers disconnect protection, zeroing velocities and holding a safe pose.
- **FSM state names:** Common states include `idle` (damped rest), `transform_up` (stand up), `transform_down` (lie down, automatically transitioning to `idle` on completion), `loco` (primary locomotion), `car` (wheeled crouch mode, requires `car_mode: true`), `joint_pd` (joint lock), `recovery` (fall recovery), `jump`, and `rl_1` ~ `rl_N` (extended skills registered in `fsm.other_rl_skills` in `controllers.yaml`). Available states depend on the active configuration's `controllers.yaml`.

- **State-machine switching examples:** (The `--once` examples below are for quick one-shot checks only; in real SDK applications or longer transitions, publish continuously at a fixed rate such as `--rate 10` so `teleop_timeout` does not cancel the transition.)

```bash
source /opt/d1_ros2/env.sh

# Stand up
ros2 topic pub --once --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: 'transform_up',
    pose: {orientation: {w: 1.0}}
}"

# Lie down (transitions to idle automatically when complete)
ros2 topic pub --once --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: 'transform_down',
    pose: {orientation: {w: 1.0}}
}"

# Enter primary locomotion mode
ros2 topic pub --once --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: 'loco',
    pose: {orientation: {w: 1.0}}
}"

# Switch to extended policy 1 (see fsm.other_rl_skills in controllers.yaml)
ros2 topic pub --once --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: 'rl_1',
    pose: {orientation: {w: 1.0}}
}"
```

- **Velocity control example:**

```bash
source /opt/d1_ros2/env.sh
ros2 topic pub --rate 10 --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: '',
    twist: { linear: { x: 0.0, y: 0.0, z: 0.0 }, angular: { x: 0.0, y: 0.0, z: 0.5 } },
    pose: { position: { x: 0.0, y: 0.0, z: 0.0 }, orientation: { x: 0.0, y: 0.0, z: 0.0, w: 1.0 } }
}"
```

The robot rotates in place at a constant angular velocity. `command_gateway` does not apply generic velocity or pose clamping; effective command limits are defined by `min_commands` / `max_commands` in the active RL policy configuration (for example, quadruped default `rl_flat_np3o_still` uses `[-3.0, 3.0] m/s` for `lin_vel_x` and `[-1.0, 1.0]` for `lin_vel_y` and `ang_vel_z`).

- **Pose control example:**

```bash
source /opt/d1_ros2/env.sh
ros2 topic pub --rate 10 --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: '',
    twist: { linear: { x: 0.0, y: 0.0, z: 0.0 }, angular: { x: 0.0, y: 0.0, z: 0.0 } },
    pose: {
        position: { x: 0.0, y: 0.0, z: 0.0 },
        orientation: { x: 0.0, y: 0.171, z: 0.0, w: 0.985 }
    }
}"
```

When the active policy includes pose command channels (for example, biped `d1h_loco` supports `head_pitch` / `head_roll`, and quadruped `rl_headrpy` supports three-axis `head_roll` / `head_pitch` / `head_yaw`), the robot adjusts body attitude according to the Euler angles decoded from the quaternion. Angle limits are defined by the policy's `min_commands` / `max_commands` (e.g. `±0.35 rad` for `d1h_loco`, `±0.26 rad` for `rl_headrpy`).

#### 3. Controller state feedback

```bash
source /opt/d1_ros2/env.sh
ros2 topic echo /$ROBOT_NS/rl_controller/fsm --once --qos-reliability reliable --qos-durability transient_local
# ---
# data: idle
# ---
```

`/rl_controller/fsm` uses `Transient-Local` QoS and only publishes on state transitions, so `--once` returns the current state immediately; silence while the robot remains in the same state is expected.

#### 4. Note on direct low-level joint control

```{important}
The current C++ `rl_controller` **has removed the `debug` state and no longer subscribes to `/command/joint_command`**. Sending `fsm_mode: 'debug'` to `user_command` is ignored, and `/$ROBOT_NS/rl_controller/joint_command` is a read-only observation topic rather than a control input.

To send MIT motor commands (position / velocity / torque / `kp` / `kd`) directly to the actuators, stop the upper-level ROS 2 control services first and use the low-level hardware SDK (`ddt_hardware`). See [Low-level SDK (C++ / CAN FD)](SDK_Development.md).
```
