# ROS 2 接口参考

通过 ROS 2 话题、服务与参数调用 D1 的控制能力。第一次使用请先完成[连接与状态读取](Quick_Start.md)。本页不是底层 CAN FD SDK 的接口说明。

```{admonition} 实机控制
:class: warning
本页包含会使机器人运动的示例。执行前请核对机器人构型、命名空间和交付版本，并按产品安全说明确认操作条件。只读验证不需要执行运动示例。
```

读取机器人估计的位姿和速度，请参阅[里程计使用说明](Odometry.md)。

## ROS 2 SDK

D1 的 ROS 2 软件栈将高层状态机、安全仲裁与硬件反馈封装为标准 ROS 2 节点与话题。用户可通过 ROS 2 话题与服务读取机器人状态，或在启用 SDK 模式后下发运动指令。

先加载环境再查看话题列表：

```bash
source /opt/d1_ros2/env.sh
ros2 topic list
```

常见核心话题如下（以下以命名空间 `d13007137` 为例，实际请使用环境变量 `$ROBOT_NS`）：

```text
/d13007137/command/cmd_key                         # 网关仲裁后的状态机指令（只读观测，勿绕过网关直发）
/d13007137/command/cmd_pose                        # 网关仲裁后的姿态指令
/d13007137/command/cmd_twist                       # 网关仲裁后的速度指令
/d13007137/command/user_command                    # SDK 控制入口（ddt_msgs/msg/UserCommand）
/d13007137/command_gateway/sdk_mode                # 当前 SDK 模式实际状态（std_msgs/msg/Bool）
/d13007137/imu_sensor_broadcaster/imu              # IMU 状态（sensor_msgs/msg/Imu）
/d13007137/joint_states                            # 关节位置、速度、力矩（sensor_msgs/msg/JointState）
/d13007137/joy                                     # 遥控器 / 手柄输入（sensor_msgs/msg/Joy）
/d13007137/rl_controller/fsm                       # RL 控制器当前状态机（std_msgs/msg/String）
/d13007137/rl_controller/joint_command             # RL 控制器实际输出调试话题（只读，非控制入口）
/d13007137/robot_description                       # 当前机器人 URDF 描述
/d13007137/switcher/controller_status              # 双足/四足构型与切换状态（ddt_msgs/msg/ControllerStatus）
/d13007137/system_status_broadcaster/battery/F_battery # 前机/主机电池信息（按 URDF *_battery link 命名）
/d13007137/system_status_broadcaster/battery/R_battery # 后机/从机电池信息（四轮足构型）
/d13007137/system_status_broadcaster/box/top_box       # 顶部箱锁状态（可选配件）
/d13007137/system_status_broadcaster/box/bottom_box    # 底部箱锁状态（可选配件）
/d13007137/system_status_broadcaster/diagnostic        # 系统与各子设备标准诊断（DiagnosticArray）
/d13007137/system_status_broadcaster/dock              # 拼接机构状态（ddt_msgs/msg/DockStatus）
/d13007137/system_status_broadcaster/dock_ex           # 拼接过程估计与链路诊断（ddt_msgs/msg/DockExStatus）
/d13007137/system_status_broadcaster/dock_nfc          # 拼接机构 NFC 状态（ddt_msgs/msg/DockNfcStatus）
/d13007137/system_status_broadcaster/motors            # 电机状态汇总（ddt_msgs/msg/MotorStatuses）
/odom                                              # 轮足里程计（nav_msgs/msg/Odometry）
/tf
/tf_static
```

如果看不到机器人话题，建议将以下内容添加到机器人 `/home/robot/.bashrc` 末尾后执行 `source ~/.bashrc`，并刷新 ROS 2 daemon（`ros2 daemon stop && ros2 daemon start`）：

```bash
source /opt/d1_ros2/env.sh
```

```{note}
- `battery/<battery_link>` 与 `box/<box_link>` 的后缀由节点配置阶段按默认机型 URDF（`d1`）实例化（`F_battery` / `R_battery` 与 `top_box` / `bottom_box`），请以 `ros2 topic list` 实际输出为准。
- 多数传感器与运动话题（如 `joint_states`、`imu`、`motors`、`battery/*`、`box/*`）使用 `BEST_EFFORT` QoS，若 `ros2 topic echo` 无输出，请追加 `--qos-reliability best_effort`；`dock` / `dock_ex` / `dock_nfc` 使用 `RELIABLE + VOLATILE`；状态回报类话题（如 `/rl_controller/fsm`、`/command_gateway/sdk_mode`、`/switcher/controller_status`）使用 `RELIABLE + TRANSIENT_LOCAL`。
```

(api-controller-state)=
### 获取/设置四足与双足控制器状态

1. 获取当前构型状态

```bash
source /opt/d1_ros2/env.sh
ros2 service call /$ROBOT_NS/command/get_controller_status std_srvs/srv/Trigger "{}"
# response:
# std_srvs.srv.Trigger_Response(success=True, message='biped') # quadruped 代表四足
```

2. 切换四足 / 双足构型

```bash
source /opt/d1_ros2/env.sh
# true 代表四足，false 代表双足
ros2 service call /$ROBOT_NS/command/set_controller_status std_srvs/srv/SetBool "{data: false}"
# response:
# std_srvs.srv.SetBool_Response(success=True, message='biped')
```

````{note}
`set_controller_status` 返回 `success=True` 仅表示切换请求已通过前置检查并进入切换流程，不代表控制器组与 URDF 已全部切换完成。请结合以下只读命令确认最终状态（已连接为 Dock 从机时，从机不允许主动发起切换）：

```bash
ros2 topic echo /$ROBOT_NS/switcher/controller_status --once --qos-reliability reliable --qos-durability transient_local
ros2 control list_controllers -c /$ROBOT_NS/controller_manager
```
````

(api-command)=
### 上层 Command SDK 接口

启用 SDK 模式（遥控器菜单页一 `03`，或通过下方 ROS 2 服务开启）后，`command_gateway` 会切换为接收 `/$ROBOT_NS/command/user_command`，不再转发遥控器的速度/姿态与状态机指令输入（系统安全诊断、超时保护与遥控状态回传仍然有效）。

**例程参考：** <https://github.com/DDTRobot/D1-ROS2-SDK-Demo.git>

#### 1. 切换 SDK 模式

推荐直接调用 `command_gateway` 提供的 `/$ROBOT_NS/command/set_sdk_mode` 服务，并通过 `/$ROBOT_NS/command_gateway/sdk_mode` 确认实际生效状态：

```bash
source /opt/d1_ros2/env.sh

# 开启 SDK 模式（Dock 已连接且本机为从机时会被拒绝）
ros2 service call /$ROBOT_NS/command/set_sdk_mode std_srvs/srv/SetBool "{data: true}"

# 确认当前实际 SDK 状态（data: true 表示已生效）
ros2 topic echo /$ROBOT_NS/command_gateway/sdk_mode --once --qos-reliability reliable --qos-durability transient_local

# 关闭 SDK 模式，恢复遥控器控制
ros2 service call /$ROBOT_NS/command/set_sdk_mode std_srvs/srv/SetBool "{data: false}"
```

```{tip}
旧版方式 `ros2 param set /$ROBOT_NS/teleop_command use_sdk true/false` 仍兼容（节点内部同样会转发调用 `/$ROBOT_NS/command/set_sdk_mode`），但建议新代码直接调用服务并订阅 `/$ROBOT_NS/command_gateway/sdk_mode`。
```

#### 2. 通过 `command/user_command` 发送控制指令

`/$ROBOT_NS/command/user_command`（消息类型 `ddt_msgs/msg/UserCommand`）统一承载状态机切换、速度控制和姿态控制。使用前请注意：

- **QoS：** 网关订阅使用 `BEST_EFFORT / VOLATILE`，发送时建议显式指定 `--qos-reliability best_effort`。
- **全量消息与心跳超时：** `UserCommand` 为全量指令（不是字段增量更新），须在激活 SDK 控制期间持续发送；若超过 `teleop_timeout`（默认 `2.0 s`）未收到消息，网关会自动触发断连保护，清零速度并保持安全姿态。
- **状态机名称：** 常见状态包括 `idle`（阻尼静置）、`transform_up`（起立）、`transform_down`（趴下，完成后自动进入 `idle`）、`loco`（主运动模式）、`car`（轮式匍匐模式，需配置 `car_mode: true`）、`joint_pd`（锁关节）、`recovery`（摔倒恢复）、`jump`（跳跃）以及 `rl_1` ~ `rl_N`（对应 `controllers.yaml` 中 `fsm.other_rl_skills` 注册的扩展技能）。具体可用状态取决于当前构型的 `controllers.yaml`。

- **状态机切换示例：**（以下 `--once` 仅适合快速单次验证；实际 SDK 程序或切换耗时较长的技能请以 `--rate 10` 等固定频率持续发送心跳，避免超过 `teleop_timeout` 触发断连保护取消过渡）

```bash
source /opt/d1_ros2/env.sh

# 站立
ros2 topic pub --once --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: 'transform_up',
    pose: {orientation: {w: 1.0}}
}"

# 趴下（完成后自动转入 idle）
ros2 topic pub --once --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: 'transform_down',
    pose: {orientation: {w: 1.0}}
}"

# 进入主运动模式
ros2 topic pub --once --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: 'loco',
    pose: {orientation: {w: 1.0}}
}"

# 切换扩展策略 1（具体对应技能见 controllers.yaml 中的 fsm.other_rl_skills）
ros2 topic pub --once --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: 'rl_1',
    pose: {orientation: {w: 1.0}}
}"
```

- **速度控制示例：**

```bash
source /opt/d1_ros2/env.sh
ros2 topic pub --rate 10 --qos-reliability best_effort /$ROBOT_NS/command/user_command ddt_msgs/msg/UserCommand "{
    header: 'auto',
    fsm_mode: '',
    twist: { linear: { x: 0.0, y: 0.0, z: 0.0 }, angular: { x: 0.0, y: 0.0, z: 0.5 } },
    pose: { position: { x: 0.0, y: 0.0, z: 0.0 }, orientation: { x: 0.0, y: 0.0, z: 0.0, w: 1.0 } }
}"
```

此时机器以恒定角速度原地旋转。`command_gateway` 不做通用的速度/姿态数值限幅，实际生效的速度范围由当前激活 RL 策略配置中的 `min_commands` / `max_commands` 决定（例如四足默认 `rl_flat_np3o_still` 的 `lin_vel_x` 范围为 `[-3.0, 3.0] m/s`，`lin_vel_y` 与 `ang_vel_z` 为 `[-1.0, 1.0]`）。

- **姿态控制示例：**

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

当当前激活的策略包含姿态指令通道（例如双足 `d1h_loco` 支持 `head_pitch` / `head_roll`，四足 `rl_headrpy` 支持三轴 `head_roll` / `head_pitch` / `head_yaw`）时，机器人会按四元数解算出的目标姿态角调整机身姿态；姿态角限幅由对应策略的 `min_commands` / `max_commands` 决定（例如 `d1h_loco` 为 `±0.35 rad`，`rl_headrpy` 为 `±0.26 rad`）。

#### 3. 控制器状态反馈

```bash
source /opt/d1_ros2/env.sh
ros2 topic echo /$ROBOT_NS/rl_controller/fsm --once --qos-reliability reliable --qos-durability transient_local
# ---
# data: idle
# ---
```

`/rl_controller/fsm` 采用 `Transient-Local` QoS 且仅在状态发生变化时发布，因此 `--once` 可立即读取当前状态；静止状态下长时间无新消息输出属于正常现象。

#### 4. 关于关节底层直接控制

```{important}
现行 C++ `rl_controller` **已移除 `debug` 状态，也不再订阅 `/command/joint_command`**。向 `user_command` 发送 `fsm_mode: 'debug'` 会被控制器忽略；话题 `/$ROBOT_NS/rl_controller/joint_command` 仅用于只读观测控制器下发的关节指令，不是外部控制入口。

如果需要直接向电机下发 MIT（位置 / 速度 / 力矩 / `kp` / `kd`）控制指令，请先停止上层 ROS 2 控制服务，再使用底层硬件 SDK（`ddt_hardware`）进行开发，详见[底层 SDK（C++ / CAN FD）](SDK_Development.md)。
```
