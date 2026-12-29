# Remote Controller Instructions

![D1 remote controller button layout](../_static/D1_remove_ctrl.png)

For detailed pairing instructions, see [Remote Controller Pairing](how-to-pair.md).

## Common Control Mappings

### Biped-Wheeled Mode (Default)

| Mode            | Start Button | Left Switch | Right Switch | Description                              | Left Stick     | Right Stick                                         |
| --------------- | ------------ | ----------- | ------------ | ---------------------------------------- | -------------- | --------------------------------------------------- |
| None            | Pressed      | Middle      | Any          | Height adjustment                        | Forward & turn | Push forward to raise, backward to lower            |
| None            | Pressed      | Up          | Any          | Attitude adjustment (pitch / roll)       | Forward & turn | Forward = head up, backward = head down; left/right = roll |
| 03 (skill 1)    | Pressed      | Middle      | Any          | RL omnidirectional flat mode (`d1h_loco_xy`) | Forward & turn | Side-walking                                        |
| 04 (skill 2)    | Pressed      | Middle      | Any          | RL stair-climbing mode (`rl_climb`)      | Forward & turn | Disabled                                            |
| 01 (crawl mode) | Released     | Any         | Any          | Vehicle mode                             | Forward & turn | Disabled                                            |

### Quadruped Mode (Default)

| Mode            | Jump Button | Left Switch | Right Switch | Description                              | Left Stick         | Right Stick        |
| --------------- | ----------- | ----------- | ------------ | ---------------------------------------- | ------------------ | ------------------ |
| None            | Released    | Middle      | Any          | RL flat-ground mode (`rl_flat_np3o_still`) | Forward & turn     | Side-walking       |
| 03 (skill 1)    | Released    | Middle      | Any          | RL all-terrain mode (`all_terrain`)      | Forward & turn     | Side-walking       |
| 04 (skill 2)    | Released    | Middle      | Any          | RL high-platform mode (`platform`)       | Forward & turn     | Side-walking       |
| 05 (skill 3)    | Released    | Up          | Any          | Attitude / DoF demo (`rl_headrpy`)       | Pose demonstration | Pose demonstration |
| 06 (skill 4)    | Released    | Middle      | Any          | RL low-profile mode (`rl_dip`)           | Forward & turn     | Side-walking       |
| 01 (crawl mode) | Released    | Any         | Any          | Vehicle mode                             | Forward & turn     | Disabled           |
| None            | Pressed     | Middle      | Any          | Forward jump mode (`rl_forward_jump`)    | Disabled           | Disabled           |

## State Machine

The controller's internal FSM transitions are shown below. Arrows indicate permissible transitions from state A to state B, and an asterisk in the menu indicates the active state. Both `d1` and `d1h` configurations enable `car` mode by default (older quadruped versions did not include `car` mode); the exact skills mapped to `rl_1` ~ `rl_N` are defined by `fsm.other_rl_skills` in `/opt/d1_ros2/share/rl_controller/config/<d1|d1h>/controllers.yaml`. (The diagram below is from an earlier version; in current releases, `allow_direct_joint_pd` defaults to `false`, and `jump` and `recovery` states are included.)

![D1 controller state-machine transitions](../_static/D1_controler_state.png)

## Remote Controller Menu

Press the right-side button to enter the menu. Push the right-side directional button to the right to open page 2, or to the left to return to page 1.

### Page 1 — Mode

<img src="../_static/menu1.png" alt="Remote controller menu, page 1: Mode" width="448">

- **01 Quadruped Mode:** Switch controller set and URDF via `/$ROBOT_NS/command/set_controller_status`.
- **02 Unlock Bolt:** Unlock the docking mechanism; switch to biped-wheeled mode first.
- **03 SDK Mode:** Call `/$ROBOT_NS/command/set_sdk_mode` so `command_gateway` accepts `/command/user_command` and suppresses RC motion / FSM key input.
- **04 Key Pair:** Pair the remote emergency stop switch.
- **05 Key Unpair:** Unpair the remote emergency stop switch.

### Page 2 — Control

<img src="../_static/menu2.png" alt="Remote controller menu, page 2: Control" width="448">

- **01 Crawl Mode:** Crawl / vehicle mode (enabled by default in both biped-wheeled and quadruped modes).
- **02 Lock Joints:** Lock the joints.
- **03 Skill 1:** Biped `d1h_loco_xy` / quadruped all-terrain `all_terrain`.
- **04 Skill 2:** Biped stair-climbing `rl_climb` / quadruped high-platform `platform`.
- **05 Skill 3:** Disabled in biped mode / quadruped attitude demo `rl_headrpy`.
- **06 Skill 4:** Disabled in biped mode / quadruped low-profile `rl_dip`.

## Unlock / Fusion Switching

> Note: Legacy menu numbers `06 crawl mode` / `07 lock joint` shown in the diagram below correspond to Page 2 items `01` / `02` in current firmware, and unlocking joints during biped/quadruped switching is now handled automatically by `controller_switcher`.

![D1 docking and separation procedure](../_static/lock.png)

## Configuration Modification

### Remote Controller and Command-Chain Parameters

Runtime command-chain parameters live in `/opt/d1_ros2/share/ddt_bringup/config/params.yaml` for the following nodes (restart `d1_command.service` / `d1_system.service` after editing):

```yaml
/**:
  teleop_command:
    ros__parameters:
      update_rate: 10                      # Parameter refresh rate (Hz); motion publishing is driven by /joy callbacks
      use_sdk: false                       # Whether to enable SDK mode by default
      linx_gear: [0.75, 1.5, 3.0]          # Max forward linear velocity per gear (m/s)
      liny_gear: [0.25, 0.5, 1.0]          # Max lateral linear velocity per gear (m/s)
      linz_gear: [0.25, 0.25, 0.25]        # Max vertical height velocity per gear (m/s)
      angz_gear: [1.5, 3.0, 6.0]           # Max yaw angular velocity per gear (rad/s)
      max_rpy: [15.0, 15.0, 15.0]          # Max roll / pitch / yaw in pose control (deg)
      error_code_ignore_sec: 10.0          # Ignore transient error codes for this duration after startup (s)

  command_gateway:
    ros__parameters:
      update_rate: 10                      # Arbitration loop rate (Hz)
      teleop_timeout: 2.0                  # RC / SDK input timeout protection threshold (s)
      disable_dock_quadruped_check: false  # Bypass non-quadruped dock safety check

  crsf_joy:
    ros__parameters:
      device_path: /dev/ttyTHS1            # CRSF receiver serial device path

  system_status_broadcaster:
    ros__parameters:
      update_rate: 1                       # Diagnostics aggregation rate (Hz)
      battery:
        enable_low_battery_check: true     # Enable low-battery protection
        percentage_threshold: [10.0, 20.0] # [critical low %, warning low %]
        battery_shutdown_delay: 5          # Shutdown delay (s)
```

```{note}
The current `teleop_command` uses the 3-gear arrays `linx_gear`, `liny_gear`, `linz_gear`, `angz_gear`, and `max_rpy`; legacy fields `speed_ratio`, `max_twist_linear`, `max_twist_angular`, `max_roll`, and `max_pitch` no longer take effect. Low-battery checks and disconnect timeouts have moved to `system_status_broadcaster` and `command_gateway`, respectively.
```

## Motion Control Adjustments

To change the control frequency, open the configuration file for the target robot configuration:

**Quadruped:**

```bash
vim /opt/d1_ros2/share/rl_controller/config/d1/controllers.yaml
```

**Biped-wheeled:**

```bash
vim /opt/d1_ros2/share/rl_controller/config/d1h/controllers.yaml
```

Find the integer `update_rate` field (control loop frequency in Hz; **default is currently 400 Hz**). Keep all of the following places consistent, then run `sudo systemctl restart d1_bringup.service` (in quadruped mode, restart `d1_command.service` together):

- `update_rate` in `rl_controller/config/<d1|d1h>/controllers.yaml` (RL inference rate is computed as `control_rate / decimation`);
- `update_rate` in `wheeled_legged_odometry/config/<d1|d1h>/controllers.yaml` (odometry integration step `dt = 1 / update_rate` depends on this value);
- `controller_manager`'s `update_rate` in `ddt_bringup/launch/d1_robots.launch.py`.

> Note: The screenshots below show the legacy layout for reference (older releases used `500 Hz` and `y1v0_rl_controller`); current releases use `400 Hz` and `d1` / `d1h` configs.

![Control-frequency configuration file location](../_static/control_motion.png)

![Controller update_rate configuration example](../_static/control_motion_yaml.png)

## ERROR CODE

Both `/$ROBOT_NS/system_status_broadcaster/diagnostic` and remote-controller uplink telemetry use unified 32-bit hexadecimal error code ranges:

| Code Range / Format | Description |
| --- | --- |
| `0x8000 + battery_id` | Battery feedback timeout (translated to `0x8001` on RC telemetry for the rear unit). Diagnostics also emit `0x8100 + battery_id` (below 10% critical low) and `0x8200 + battery_id` (`[10%, 20%)` warning low), which are not forwarded as RC fault codes |
| `0x10000 + (error << 8) + motor_id` | Motor hardware fault: `error` is the motor fault code below, and `motor_id` is the 0-based motor index. For the fourth motor (`motor_id = 3`), `0x16203` indicates a stall (`0x62`) and `0x10303` indicates overvoltage (`0x03`). Generic offline code is `0x10000` for front unit and translated to `0x10008` for rear unit (older firmware/RC may display 4-digit codes such as `0x1623`, `0x1000`, `0x1008`, `0x1010`, `0x1033`) |
| `0x20000 + motor_id` | Feedback timeout on the specified motor (e.g. `0x20000` = motor 0 timeout) |
| `0x21F00 + motor_id` | Motor overheat on the specified motor (temperature exceeds `motor.overheat_threshold`, default `115 °C`) |
| `0x30000 + dock.group` | Docking mechanism feedback timeout (older firmware may display `0x385` for dock CAN faults; inspect the harness and connector) |
| `0x40000 + imu.group` | IMU feedback timeout |

### Wheel-Hub Motor Error Codes

Wheel-hub motor fault codes are hexadecimal.

| Fault Code | Description |
| ---------- | ----------- |
| `0x00` | No fault |
| `0x02` | Undervoltage 2: DC bus voltage < 36 V |
| `0x01` | Undervoltage 1: 36 V < DC bus voltage < 40 V |
| `0x03` | Overvoltage: DC bus voltage > 60 V |
| `0x0A` | Overcurrent: DC bus current > 16 A by default |
| `0x20` | Overtemperature 1: motor winding temperature > 80 °C |
| `0x1F` | Overtemperature 2: motor winding temperature > 110 °C |
| `0x29` | Current-sense resistor fault |
| `0x2A` | Position sensor fault |
| `0x2B` | Position sensor signal interference |
| `0x2D` | Temperature sensor out of range |
| `0x3C` | Communication timeout: protection is disabled by default and must be enabled by the user |
| `0x62` | Motor stall |

### Joint Motor Error Codes

The following joint motor driver fault codes use decimal numbering. The remote controller currently reports only joint motor error `01`; the codes below describe the driver's faults.

| Fault Code | Fault | Trigger Condition | Notes |
| ---------- | ----- | ----------------- | ----- |
| `1` | Bus disconnection | With the bus heartbeat enabled, no CAN command is received within the configured timeout; detection interval: 1 ms | — |
| `2` | DC bus overvoltage | DC bus voltage exceeds the configured overvoltage threshold; detection interval: 1 ms | — |
| `3` | DC bus undervoltage | DC bus voltage remains below the configured threshold for 100 ms; detection interval: 1 ms | — |
| `4` | Overcurrent | Current exceeds the configured limit; detection interval: 1 ms | Possible causes: excessive DC bus current, phase loss, MOS damage, or other issues |
| `5` | Excessive ADC offset | Deviation from the 1.65 reference exceeds the configured limit; checked only during initialization | — |
| `6` | Position error | Repeated consecutive errors in the position signal | — |
| `7` | Overload | Current exceeds the configured rated current for a specified duration | Protection trips after 15 s above 1.5 times rated current, 5 s above 2 times rated current, or 2 s above 2.5 times rated current |
| `8` | Overspeed | Speed exceeds 1.5 times the configured speed limit | — |
| `9` | MOS overtemperature | MOS temperature reaches 100 °C | Possible causes: overheating during continuous operation or MOS damage |
| `10` | Motor overtemperature | Motor temperature exceeds the configured limit | Possible causes: overheating during continuous operation or MOS damage |
| `11` | Overcurrent | Current exceeds the configured limit; detection interval: 50 μs | Unbalanced three-phase currents |
| `12` | Overcurrent | Current exceeds the configured limit; detection interval: 50 μs | Excessive phase current |
