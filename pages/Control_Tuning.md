# 策略与参数调优

本页介绍 RL 策略替换、FSM 技能注册与控制器起立/趴下参数配置，供已经完成基础连接的开发者查阅。

```{admonition} 修改前先确认
:class: warning
参数与策略取决于机器人构型及交付版本。修改前请备份现有配置，并按产品安全说明开展实机验证。下方示例对应现行 `controllers.yaml` 格式，实际参数请以设备上的配置文件为准。
```

(policy-replacement)=
## 策略替换

1. 将你的 ONNX 策略文件（例如 `test.onnx`）拷贝到对应构型的配置目录下：
   - 双轮足：`/opt/d1_ros2/share/rl_controller/config/d1h/`
   - 四轮足：`/opt/d1_ros2/share/rl_controller/config/d1/`

2. 修改对应的 `controllers.yaml` 配置文件（注意文件名包含复数 `s`）：
   - 双轮足：`/opt/d1_ros2/share/rl_controller/config/d1h/controllers.yaml`
   - 四轮足：`/opt/d1_ros2/share/rl_controller/config/d1/controllers.yaml`

   新增自定义策略需要完成两步：
   - 在 `rl_policy_names` 列表中声明策略名，并在下方新增同名参数块；
   - 在 `fsm:` 子树中将该策略绑定到对应状态（`fsm.loco.policy_name`、`fsm.jump.policy_name`、`fsm.recovery.policy_name`、`fsm.transform_up.policy_name`、`fsm.transform_down.policy_name` 或 `fsm.other_rl_skills`）。

   以下以双轮足新增 `test_policy` 并注册到扩展技能（`other_rl_skills`）为例：

```yaml
# /opt/d1_ros2/share/rl_controller/config/d1h/controllers.yaml
...
      fsm:
        loco:
          policy_name: "d1h_loco"
        other_rl_skills: # 按顺序映射为 rl_1, rl_2, rl_3 ...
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

修改后请先让机器人趴下回到 `idle` 状态，再重启控制器服务并检查日志（若当前处于四轮足模式，建议同时重启 `d1_command.service` 以确保 `controller_switcher` 与激活控制器同步）：

```bash
sudo systemctl restart d1_bringup.service d1_command.service
journalctl -u d1_bringup.service -n 200 --no-pager | grep -E "Get policy|All available"
```

日志中会出现类似记录（模型加载时打印的是原策略名，随后在可用状态列表中注册为 `rl_3` 与原策略名别名）：

```text
[INFO] [2026-01-01 12:00:00] [d1h_rl_controller]: Get policy: /opt/d1_ros2/share/rl_controller/config/d1h/test.onnx in "test_policy" fsm
```

3. 四轮足替换策略示例：

编辑 `/opt/d1_ros2/share/rl_controller/config/d1/controllers.yaml`，在 `rl_policy_names` 中添加 `rl_flat_lab2` 并补充参数段：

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

如需将该策略设为四足默认平地模式，修改 `fsm.loco.policy_name`：

```yaml
      fsm:
        ...
        loco:
          policy_name: "rl_flat_lab2"
```

修改后先让机器人回到 `idle` 状态，执行 `sudo systemctl restart d1_bringup.service d1_command.service`，并用 `journalctl -u d1_bringup.service -n 200 --no-pager | grep -E "Get policy|All available"` 检查加载结果。

````{note}
注意事项：
1. `rl_policy_names` 只负责声明需要加载的策略集合（无顺序要求）；策略实际挂载到哪个状态，由 `fsm:` 子树下的 `loco.policy_name`、`jump.policy_name`、`recovery.policy_name`、`transform_up.policy_name`、`transform_down.policy_name` 与 `other_rl_skills` 决定。
2. `fsm.loco.policy_name` 为必填项，且对应的策略名**必须**出现在 `rl_policy_names` 中（否则控制器初始化会报错退出）。现行出厂配置中，四轮足（`d1`）默认 `loco` 为 `rl_flat_np3o_still`，双轮足（`d1h`）默认 `loco` 已切换为强化学习策略 `d1h_loco`。
3. `fsm.other_rl_skills` 中的第 `N` 项会被依次映射为 `rl_N`（同时保留原策略名作为别名）；留空字符串 `""` 会占位跳过该序号。`fsm.jump.policy_name` 留空时会**禁用 `jump` 状态**；`fsm.recovery.policy_name`、`fsm.transform_up.policy_name`、`fsm.transform_down.policy_name` 留空时则回退到非 RL 默认实现（阻尼或 PD 轨迹控制）。
4. 推理频率等于 `控制循环频率 / decimation`（当前 `d1` / `d1h` 控制频率为 400 Hz，`decimation: 8` 对应 50 Hz，`decimation: 4` 对应 100 Hz）。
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
        # ... 其余可选策略（如 overload_70kg、rl_stair_4 等）略
```


(controller-tuning)=
## 控制器参数修改

以四轮足模式为例，配置文件路径为 `/opt/d1_ros2/share/rl_controller/config/d1/controllers.yaml`（位于 `d1_rl_controller.ros__parameters.fsm` 下）：

- `transform_up`：从折叠姿态 → 先到 `fold_jpos` 过渡姿态 → 再到 `stand_jpos` 站立姿态
- `transform_down`：从站立姿态 → 直接运动到 `fold_jpos` 折叠收拢姿态

```yaml
        transform_up:
          policy_name: "" # 为空使用 PD 位置控制；填策略名则加载对应 RL 策略
          fold_jpos: [-0.05, 1.0, -2.4, 0.0, 0.05, 1.0, -2.4, 0.0, -0.05, 1.4, -2.4, 0.0, 0.05, 1.4, -2.4, 0.0]
          stand_jpos: [-0.05, 0.8, -1.4, 0.0, 0.05, 0.8, -1.4, 0.0, -0.05, 0.8, -1.5, 0.0, 0.05, 0.8, -1.5, 0.0]
          fold_timer: 0.5    # 折叠→过渡姿态耗时（s）
          stand_timer: 1.0   # 过渡姿态→最终站立耗时（s）
          ff_torque: [-0.0, 0.0, 5.0, 0.0, 0.0, 0.0, 5.0, 0.0, -0.0, 0.0, 5.0, 0.0, 0.0, 0.0, 5.0, 0.0] # 前馈力矩
          joint_kp: [400.0, 150.0, 300.0, 5.0, 400.0, 150.0, 300.0, 5.0, 400.0, 150.0, 300.0, 5.0, 400.0, 150.0, 300.0, 5.0]
          joint_kd: [8.0, 8.0, 8.0, 0.5, 8.0, 8.0, 8.0, 0.5, 8.0, 8.0, 8.0, 0.5, 8.0, 8.0, 8.0, 0.5]

        transform_down:
          fold_jpos: [0.3, 1.30, -2.7, 0.0, -0.3, 1.3, -2.7, 0.0, 0.3, 1.3, -2.7, 0.0, -0.3, 1.3, -2.7, 0.0]
          fold_timer: 1.5    # 站立→完全折叠耗时（s）
          joint_kp: [300.0, 150.0, 300.0, 5.0, 300.0, 150.0, 300.0, 5.0, 300.0, 150.0, 300.0, 5.0, 300.0, 150.0, 300.0, 5.0]
          joint_kd: [4.0, 8.0, 8.0, 0.2, 4.0, 8.0, 8.0, 0.2, 4.0, 8.0, 8.0, 0.2, 4.0, 8.0, 8.0, 0.2]
```

**字段详解（`transform_up` 两段式起立流程）：**

1. `fold_jpos`：起立中间过渡姿态（单位：rad）
   - `leg0`（FL）：`[-0.05, 1.0, -2.4, 0.0]`
   - `leg1`（FR）：`[0.05, 1.0, -2.4, 0.0]`
   - `leg2`（RL）：`[-0.05, 1.4, -2.4, 0.0]`
   - `leg3`（RR）：`[0.05, 1.4, -2.4, 0.0]`

   后腿（`leg2` / `leg3`）第 2 关节为 `1.4`（大于前腿的 `1.0`），起立阶段抬得更高以防刮地。

2. `stand_jpos`：最终稳定站立关节角（单位：rad）
   - `leg0`（FL）：`[-0.05, 0.8, -1.4, 0.0]`
   - `leg1`（FR）：`[0.05, 0.8, -1.4, 0.0]`
   - `leg2`（RL）：`[-0.05, 0.8, -1.5, 0.0]`
   - `leg3`（RR）：`[0.05, 0.8, -1.5, 0.0]`

   后腿第 3 关节为 `-1.5`、前腿为 `-1.4`，前后微小差异用于匹配机身重心。

3. `fold_timer`（`0.5 s`）：折叠姿态运动到中间过渡姿态耗时。
4. `stand_timer`（`1.0 s`）：过渡姿态运动到最终站立姿态耗时；完整起立总耗时 `0.5 + 1.0 = 1.5 s`。
5. `ff_torque`：前馈力矩，每条腿第 3 关节（膝关节）施加 `+5.0 N·m` 抵消机身重力，减轻 PD 负担；其余关节为 `0`。
6. `joint_kp` / `joint_kd`：起立阶段 PD 增益。起立阶段髋关节刚度/阻尼（`400/8.0`）和轮足阻尼（`0.5`）高于趴下阶段（`300/4.0`、`0.2`），以抑制起立冲击抖动；对于第 4 关节（轮足 `*_foot_joint`），`FSMState_PVControl` 运行时会强制将位置指令与 `kp` 清零、仅保留 `kd`（`0.5` / `0.2`）提供纯阻尼，因此 YAML 中轮足的 `joint_kp=5.0` 为占位值不会实际生效。
