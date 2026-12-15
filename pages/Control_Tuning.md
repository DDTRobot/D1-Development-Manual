# Policy & parameter tuning

This page covers RL policy replacement, FSM skill registration, and stand-up / lie-down controller parameters for developers who have completed basic connection and verification.

```{admonition} Before making changes
:class: warning
Parameters and policies depend on the robot configuration and delivered software version. Back up existing configuration files before making changes, and follow the product safety instructions when testing on hardware. The examples below match the current `controllers.yaml` format; refer to the actual files on your robot for exact defaults.
```

(policy-replacement)=
## Policy replacement

1. Copy your ONNX policy file (for example, `test.onnx`) into the directory for the target configuration:
   - Biped: `/opt/d1_ros2/share/rl_controller/config/d1h/`
   - Quadruped: `/opt/d1_ros2/share/rl_controller/config/d1/`

2. Edit the corresponding `controllers.yaml` configuration file (note the plural `s` in the filename):
   - Biped: `/opt/d1_ros2/share/rl_controller/config/d1h/controllers.yaml`
   - Quadruped: `/opt/d1_ros2/share/rl_controller/config/d1/controllers.yaml`

   Registering a custom policy requires two steps:
   - Declare the policy name in `rl_policy_names` and add its parameter block below;
   - Bind that policy name under `fsm:` (`fsm.loco.policy_name`, `fsm.jump.policy_name`, `fsm.recovery.policy_name`, `fsm.transform_up.policy_name`, `fsm.transform_down.policy_name`, or `fsm.other_rl_skills`).

   The example below adds `test_policy` for biped mode and registers it under `other_rl_skills`:

```yaml
# /opt/d1_ros2/share/rl_controller/config/d1h/controllers.yaml
...
      fsm:
        loco:
          policy_name: "d1h_loco"
        other_rl_skills: # Mapped in order to rl_1, rl_2, rl_3 ...
          - "d1h_loco_xy" # rl_1
          - "rl_climb"    # rl_2
          - "test_policy" # rl_3
...
      rl_policy_names:
        ...
        - "test_policy"
...
      test_policy:
        policy_path: config/d1h/test.onnx
        output_name: "nn_output"

        # env
        num_obs: 31
        num_actions: 8
        history_len: 10
        decimation: 4
        observations_name: ["ang_vel", "gravity", "commands", "dof_pos_nwp", "dof_vel", "last_actions"]
        commands_name: ["lin_vel_x", "lin_vel_y", "ang_vel_z"]
        commands_scale: [2.0, 2.0, 0.25]
        max_commands: [1.0, 0.7, 1.0]
        min_commands: [-0.5, -0.7, -1.0]
        # control parameters
        default_joint_angles: [0.0, 0.8, -1.5, 0.0, 0.0, 0.8, -1.5, 0.0]
        joint_kp: [25.0, 25.0, 25.0, 6.25, 25.0, 25.0, 25.0, 6.25]
        joint_kd: [0.75, 0.75, 0.75, 0.375, 0.75, 0.75, 0.75, 0.375]
        action_scales: [0.25, 0.5, 0.5, 0.5, 0.25, 0.5, 0.5, 0.5]

        ang_vel_scale: 0.25
        dof_pos_scale: 1.0
        dof_vel_scale: 0.05
```

Have the robot lie down into `idle` before restarting the controller services, then check the logs (in quadruped mode, restart `d1_command.service` together so `controller_switcher` stays synchronized with the active controller):

```bash
sudo systemctl restart d1_bringup.service d1_command.service
journalctl -u d1_bringup.service -n 200 --no-pager | grep -E "Get policy|All available"
```

The log prints an entry like the following (model loading logs the original policy name, and the available-states list registers both `rl_3` and the original policy name alias):

```text
[INFO] [2026-01-01 12:00:00] [d1h_rl_controller]: Get policy: /opt/d1_ros2/share/rl_controller/config/d1h/test.onnx in "test_policy" fsm
```

3. Replace a quadruped policy:

Edit `/opt/d1_ros2/share/rl_controller/config/d1/controllers.yaml`, add `rl_flat_lab2` to `rl_policy_names`, and define its parameter block:

```yaml
      rl_policy_names:
        ...
        - "rl_flat_lab2"

      rl_flat_lab2:
        policy_path: config/d1/flat_lab18.onnx
        output_name: "nn_output"
        control_type: "P_V"
        # env
        num_obs: 57
        num_actions: 16
        history_len: 10
        decimation: 8
        observations_name: ["ang_vel", "gravity", "commands", "dof_pos", "dof_vel", "last_actions"]
        commands_name: ["lin_vel_x", "lin_vel_y", "ang_vel_z"]
        commands_scale: [2.0, 2.0, 0.25]
        max_commands: [1.0, 1.0, 1.0]
        min_commands: [-1.0, -1.0, -1.0]
        # control parameters
        default_joint_angles: [0.0, 0.8, -1.5, 0.0, 0.0, 0.8, -1.5, 0.0, 0.0, 0.8, -1.5, 0.0, 0.0, 0.8, -1.5, 0.0]
        joint_kp: [96.0, 96.0, 96.0, 0.0, 96.0, 96.0, 96.0, 0.0, 96.0, 96.0, 96.0, 0.0, 96.0, 96.0, 96.0, 0.0]
        joint_kd: [3.2, 3.2, 3.2, 0.5, 3.2, 3.2, 3.2, 0.5, 3.2, 3.2, 3.2, 0.5, 3.2, 3.2, 3.2, 0.5]
        action_scales: [0.25, 0.25, 0.25, 5.0, 0.25, 0.25, 0.25, 5.0, 0.25, 0.25, 0.25, 5.0, 0.25, 0.25, 0.25, 5.0]
        # zero_cmd_brake_thresholds: [0.01, 0.5]  # [cmd_magnitude, actual_vel(m/s)]
        # zero_cmd_brake_gains: [0.00, 0.05]      # [P(integral), D(velocity)]
        # zero_cmd_brake_integral_clamp: 20.0
```

To set this policy as the default quadruped flat-ground mode, update `fsm.loco.policy_name`:

```yaml
      fsm:
        ...
        loco:
          policy_name: "rl_flat_lab2"
```

Return the robot to `idle`, run `sudo systemctl restart d1_bringup.service d1_command.service`, and verify loading with `journalctl -u d1_bringup.service -n 200 --no-pager | grep -E "Get policy|All available"`.

````{note}
Notes:
1. `rl_policy_names` only declares the set of policies to load (in any order). Which state each policy is bound to is determined under `fsm:` by `loco.policy_name`, `jump.policy_name`, `recovery.policy_name`, `transform_up.policy_name`, `transform_down.policy_name`, and `other_rl_skills`.
2. `fsm.loco.policy_name` is required and **must** appear in `rl_policy_names` (otherwise controller initialization fails with an error). In the current factory configuration, quadruped (`d1`) defaults `loco` to `rl_flat_np3o_still`, and biped (`d1h`) defaults `loco` to the RL policy `d1h_loco`.
3. The `N`-th entry in `fsm.other_rl_skills` is mapped to `rl_N` (while also keeping its original policy name as an alias); an empty string `""` acts as a placeholder and skips that index. Leaving `fsm.jump.policy_name` empty **disables the `jump` state**; leaving `fsm.recovery.policy_name`, `fsm.transform_up.policy_name`, or `fsm.transform_down.policy_name` empty falls back to the built-in non-RL implementation (damping or PD trajectory control).
4. The inference rate equals `control_loop_rate / decimation` (at the current 400 Hz control rate for `d1` / `d1h`, `decimation: 8` yields 50 Hz and `decimation: 4` yields 100 Hz).
````

```yaml
      fsm:
        recovery:
          policy_name: "rl_recovery_np3o"
        jump:
          policy_name: "rl_forward_jump"
        loco:
          policy_name: "rl_flat_np3o_still"
        other_rl_skills:
          - "all_terrain" # rl_1
          - "platform"    # rl_2
          - "rl_headrpy"  # rl_3
          - "rl_dip"      # rl_4

      rl_policy_names:
        - "all_terrain"
        - "platform"
        - "rl_flat_np3o_still"
        - "rl_headrpy"
        - "rl_forward_jump"
        - "rl_recovery_np3o"
        - "rl_dip"
        # ... other optional policies (e.g. overload_70kg, rl_stair_4) omitted
```


(controller-tuning)=
## Controller parameter tuning

For quadruped mode, edit `/opt/d1_ros2/share/rl_controller/config/d1/controllers.yaml` (under `d1_rl_controller.ros__parameters.fsm`):

- `transform_up`: Folded pose → intermediate `fold_jpos` pose → final `stand_jpos` standing pose.
- `transform_down`: Standing pose → directly to the folded `fold_jpos` pose.

```yaml
        transform_up:
          policy_name: "" # Empty selects PD position control; a name loads an RL policy
          fold_jpos: [-0.05, 1.0, -2.4, 0.0, 0.05, 1.0, -2.4, 0.0, -0.05, 1.4, -2.4, 0.0, 0.05, 1.4, -2.4, 0.0]
          stand_jpos: [-0.05, 0.8, -1.4, 0.0, 0.05, 0.8, -1.4, 0.0, -0.05, 0.8, -1.5, 0.0, 0.05, 0.8, -1.5, 0.0]
          fold_timer: 0.5    # Folded to intermediate pose (s)
          stand_timer: 1.0   # Intermediate to final standing pose (s)
          ff_torque: [-0.0, 0.0, 5.0, 0.0, 0.0, 0.0, 5.0, 0.0, -0.0, 0.0, 5.0, 0.0, 0.0, 0.0, 5.0, 0.0] # Feed-forward torque
          joint_kp: [400.0, 150.0, 300.0, 5.0, 400.0, 150.0, 300.0, 5.0, 400.0, 150.0, 300.0, 5.0, 400.0, 150.0, 300.0, 5.0]
          joint_kd: [8.0, 8.0, 8.0, 0.5, 8.0, 8.0, 8.0, 0.5, 8.0, 8.0, 8.0, 0.5, 8.0, 8.0, 8.0, 0.5]

        transform_down:
          fold_jpos: [0.3, 1.30, -2.7, 0.0, -0.3, 1.3, -2.7, 0.0, 0.3, 1.3, -2.7, 0.0, -0.3, 1.3, -2.7, 0.0]
          fold_timer: 1.5    # Standing to fully folded pose (s)
          joint_kp: [300.0, 150.0, 300.0, 5.0, 300.0, 150.0, 300.0, 5.0, 300.0, 150.0, 300.0, 5.0, 300.0, 150.0, 300.0, 5.0]
          joint_kd: [4.0, 8.0, 8.0, 0.2, 4.0, 8.0, 8.0, 0.2, 4.0, 8.0, 8.0, 0.2, 4.0, 8.0, 8.0, 0.2]
```

**Field reference: the two-stage `transform_up` sequence**

1. `fold_jpos`: Intermediate joint angles during standing up, in radians.

   - `leg0` (FL): `[-0.05, 1.0, -2.4, 0.0]`
   - `leg1` (FR): `[0.05, 1.0, -2.4, 0.0]`
   - `leg2` (RL): `[-0.05, 1.4, -2.4, 0.0]`
   - `leg3` (RR): `[0.05, 1.4, -2.4, 0.0]`

   The rear legs (`leg2` / `leg3`) use `1.4 rad` at the second joint rather than the front legs' `1.0 rad`. This lifts the rear legs higher to avoid scraping the ground while standing up.

2. `stand_jpos`: Joint angles for the final stable standing pose, in radians.

   - `leg0` (FL): `[-0.05, 0.8, -1.4, 0.0]`
   - `leg1` (FR): `[0.05, 0.8, -1.4, 0.0]`
   - `leg2` (RL): `[-0.05, 0.8, -1.5, 0.0]`
   - `leg3` (RR): `[0.05, 0.8, -1.5, 0.0]`

   The third joint uses `-1.5 rad` for the rear legs and `-1.4 rad` for the front legs to match the body's center of mass.

3. `fold_timer` (`0.5 s`): Time from the folded pose to the intermediate pose.
4. `stand_timer` (`1.0 s`): Time from the intermediate pose to the final standing pose. Total standing-up time: `0.5 + 1.0 = 1.5 s`.
5. `ff_torque`: Applies `+5.0 N·m` of feed-forward torque to the third joint (knee) of each leg to offset body weight and reduce PD load; other joints use `0`.
6. `joint_kp` / `joint_kd`: PD gains during standing up. Hip stiffness/damping (`400 / 8.0`) and wheel damping (`0.5`) during `transform_up` are higher than during `transform_down` (`300 / 4.0`, `0.2`) to suppress impact and oscillation. For the fourth joint (wheel `*_foot_joint`), `FSMState_PVControl` forces the position target and `kp` to `0` at runtime and keeps only `kd` (`0.5` / `0.2`) for pure damping, so `joint_kp=5.0` on the wheel joints in YAML is a placeholder and has no effect.
