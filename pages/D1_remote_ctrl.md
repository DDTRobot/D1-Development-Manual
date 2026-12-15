# 遥控器说明

![D1 遥控器按键说明](../_static/D1_remove_ctrl.png)

想详细了解如何进行遥控器配对，请查看[遥控器配对](how-to-pair.md)。

## 常用组合

### 双轮足模式（默认）

| 模式选择(mode)  | 启动按键 | 三级开关(左) | 三级开关(右) | 描述         | 左摇杆     | 右摇杆             |
| --------------- | -------- | ------------ | ------------ | ------------ | ---------- | ------------------ |
| 不选            | 按下     | 中           | 任意         | 高度调节     | 前进及转弯 | 前推升高、后推降低 |
| 不选            | 按下     | 上           | 任意         | 姿态调节（俯仰/横滚） | 前进及转弯 | 前推抬头、后推低头；左右横滚 |
| 03 (skill 1)    | 按下     | 中           | 任意         | RL全向平地模式（`d1h_loco_xy`） | 前进及转弯 | 侧走 |
| 04 (skill 2)    | 按下     | 中           | 任意         | RL上台阶模式（`rl_climb`） | 前进及转弯 | 无效 |
| 01 (crawl mode) | 弹起     | 任意         | 任意         | 车模式       | 前进及转弯 | 无效               |

### 四轮足模式（默认）

| 模式选择(mode) | 跳跃按键 | 三级开关(左) | 三级开关(右) | 描述         | 左摇杆     | 右摇杆   |
| -------------- | -------- | ------------ | ------------ | ------------ | ---------- | -------- |
| 不选           | 弹起     | 中           | 任意         | RL平地模式（`rl_flat_np3o_still`） | 前进及转弯 | 侧走     |
| 03 (skill 1)   | 弹起     | 中           | 任意         | RL全地形模式（`all_terrain`） | 前进及转弯 | 侧走     |
| 04 (skill 2)   | 弹起     | 中           | 任意         | RL高台模式（`platform`） | 前进及转弯 | 侧走     |
| 05 (skill 3)   | 弹起     | 上           | 任意         | 自由度/姿态展示（`rl_headrpy`） | 姿态展示   | 姿态展示 |
| 06 (skill 4)   | 弹起     | 中           | 任意         | RL低姿模式（`rl_dip`） | 前进及转弯 | 侧走     |
| 01 (crawl mode) | 弹起    | 任意         | 任意         | 车模式       | 前进及转弯 | 无效     |
| 不选           | 按下     | 中           | 任意         | 向前跳跃模式（`rl_forward_jump`） | 无效       | 无效     |

## 状态机

控制器内部状态机流转如下图所示，箭头方向表示可从 A 状态切换到 B 状态；菜单中带星号的项目表示当前已生效的状态。当前 `d1` / `d1h` 配置文件中 `car` 模式均已默认启用（旧版本四足无 `car` 模式），`rl_1` ~ `rl_N` 对应的实际技能以设备 `/opt/d1_ros2/share/rl_controller/config/<d1|d1h>/controllers.yaml` 中的 `fsm.other_rl_skills` 为准。（下图为早期版本示意，现行配置中 `allow_direct_joint_pd` 默认为 `false`，且包含 `jump` 与 `recovery` 状态。）

![D1 控制器状态机流转](../_static/D1_controler_state.png)

## 遥控器菜单页

按下右侧按键进入菜单页。通过右侧十字按钮切换页面：向右拨进入页面二，向左拨进入页面一。

### 页面一

<img src="../_static/menu1.png" alt="遥控器菜单页面一" width="448">

- 01 切换四足模式（通过 `/$ROBOT_NS/command/set_controller_status` 切换控制器组与 URDF）
- 02 解锁拼接机构（先切换为双轮足后解锁）
- 03 SDK 模式（调用 `/$ROBOT_NS/command/set_sdk_mode`，使 `command_gateway` 切换为接收 `/command/user_command` 并屏蔽遥控器运动/状态机输入）
- 04 远程开关配对
- 05 远程开关解除配对

### 页面二

<img src="../_static/menu2.png" alt="遥控器菜单页面二" width="448">

- 01 匍匐/车模式（双轮足与四轮足均默认启用）
- 02 锁定关节
- 03 强化控制策略 1（双轮足 `d1h_loco_xy` / 四轮足全地形 `all_terrain`）
- 04 强化控制策略 2（双轮足爬台阶 `rl_climb` / 四轮足高台 `platform`）
- 05 强化控制策略 3（双轮足未启用 / 四轮足姿态展示 `rl_headrpy`）
- 06 强化控制策略 4（双轮足未启用 / 四轮足低姿 `rl_dip`）

## 解锁/拼接切换

> 注：下图中旧版菜单序号 `06 crawl mode` / `07 lock joint` 在现行固件中已调整为页面二 `01` / `02`，且双/四足切换时的关节锁定取消已由 `controller_switcher` 自动处理。

![D1 解锁与拼接切换说明](../_static/lock.png)

## 配置修改

### 遥控器与指令链路参数

机器人运行时的指令链路参数统一位于 `/opt/d1_ros2/share/ddt_bringup/config/params.yaml`，涉及以下节点（修改后需重启 `d1_command.service` / `d1_system.service`）：

```yaml
/**:
  teleop_command:
    ros__parameters:
      update_rate: 10                      # 参数刷新频率（Hz）；运动发布由 /joy 回调驱动
      use_sdk: false                       # 默认是否启用 SDK 模式
      linx_gear: [0.75, 1.5, 3.0]          # 三挡最大前进线速度（m/s）
      liny_gear: [0.25, 0.5, 1.0]          # 三挡最大横向线速度（m/s）
      linz_gear: [0.25, 0.25, 0.25]        # 三挡最大升降速度（m/s）
      angz_gear: [1.5, 3.0, 6.0]           # 三挡最大偏航角速度（rad/s）
      max_rpy: [15.0, 15.0, 15.0]          # 姿态控制最大 roll / pitch / yaw（度）
      error_code_ignore_sec: 10.0          # 启动后忽略瞬态错误码的时长（s）

  command_gateway:
    ros__parameters:
      update_rate: 10                      # 仲裁循环频率（Hz）
      teleop_timeout: 2.0                  # 遥控 / SDK 输入超时保护阈值（s）
      disable_dock_quadruped_check: false  # 非四足 Dock 保护开关

  crsf_joy:
    ros__parameters:
      device_path: /dev/ttyTHS1            # CRSF 接收机串口路径

  system_status_broadcaster:
    ros__parameters:
      update_rate: 1                       # 诊断汇总频率（Hz）
      battery:
        enable_low_battery_check: true     # 低电量检测开关
        percentage_threshold: [10.0, 20.0] # [低电阈值%, 中低电阈值%]
        battery_shutdown_delay: 5          # 关机延时（s）
```

```{note}
现行 `teleop_command` 已使用三挡数组参数 `linx_gear` / `liny_gear` / `linz_gear` / `angz_gear` 与 `max_rpy`，旧版字段 `speed_ratio` / `max_twist_linear` / `max_twist_angular` / `max_roll` / `max_pitch` 不再生效；低电检测与断连超时保护已分别迁移至 `system_status_broadcaster` 与 `command_gateway`。
```

## 运动控制

修改控制频率时，先打开对应构型的配置文件：

**四轮足：**

```bash
vim /opt/d1_ros2/share/rl_controller/config/d1/controllers.yaml
```

**双轮足：**

```bash
vim /opt/d1_ros2/share/rl_controller/config/d1h/controllers.yaml
```

查找对应的 `update_rate` 字段，修改控制器中的整数值（控制频率，单位 Hz），**目前默认为 400 Hz**。注意需同步保持以下位置一致，修改后重启 `sudo systemctl restart d1_bringup.service`（四足模式下建议同时重启 `d1_command.service`）：
- `rl_controller/config/<d1|d1h>/controllers.yaml` 中的 `update_rate`（RL 推理频率按 `控制频率 / decimation` 计算）；
- `wheeled_legged_odometry/config/<d1|d1h>/controllers.yaml` 中的 `update_rate`（里程计积分步长 `dt = 1 / update_rate` 依赖该值）；
- `ddt_bringup/launch/d1_robots.launch.py` 中 `controller_manager` 的 `update_rate`。

> 注：下方截图为旧版配置界面位置参考（旧版曾使用 `500 Hz` 与 `y1v0_rl_controller`），现行版本请以 `400 Hz` 与 `d1` / `d1h` 配置为准。

![控制频率配置文件位置](../_static/control_motion.png)

![控制器 update_rate 配置示例](../_static/control_motion_yaml.png)

## ERROR CODE

系统诊断话题 `/$ROBOT_NS/system_status_broadcaster/diagnostic` 与遥控器上行遥测使用统一的 32 位十六进制错误码段：

| 错误码段 / 格式 | 含义说明 |
| --- | --- |
| `0x8000 + battery_id` | 电池反馈超时（后机上行遥控器显示时翻译为 `0x8001`）。诊断中另有 `0x8100 + battery_id`（低于 10% 低电）与 `0x8200 + battery_id`（`[10%, 20%)` 中低电），这两项不上报为遥控器故障码 |
| `0x10000 + (error << 8) + motor_id` | 电机硬件故障：`error` 为下方电机故障码，`motor_id` 为 0 起始电机编号（如 `0x16203` 表示 3 号电机堵转 `0x62`，`0x10303` 表示 3 号电机过压 `0x03`）。通用离线码 `0x10000` 为前机、后机翻译为 `0x10008`（旧版固件/遥控器可能以 4 位格式显示，如 `0x1623`、`0x1000`、`0x1008`、`0x1010`、`0x1033`） |
| `0x20000 + motor_id` | 指定编号电机反馈超时（如 `0x20000` 表示 0 号电机超时） |
| `0x21F00 + motor_id` | 指定编号电机过热（温度超过 `motor.overheat_threshold`，默认 `115 ℃`） |
| `0x30000 + dock.group` | 拼接机构（Dock）反馈超时（较旧固件版本中拼接件 CAN 异常可能显示 `0x385`，请检查线束与插头连接） |
| `0x40000 + imu.group` | IMU 反馈超时 |

### 轮毂电机错误码

轮毂电机故障码使用十六进制表示。

| 故障码 | 故障描述 |
| ------ | -------- |
| `0x00` | 无故障 |
| `0x02` | 欠压 2：母线电压 < 36 V |
| `0x01` | 欠压 1：36 V < 母线电压 < 40 V |
| `0x03` | 过压：母线电压 > 60 V |
| `0x0A` | 过流：默认母线电流 > 16 A |
| `0x20` | 过温 1：电机绕组温度 > 80 ℃ |
| `0x1F` | 过温 2：电机绕组温度 > 110 ℃ |
| `0x29` | 采样电阻故障 |
| `0x2A` | 位置传感器自身故障 |
| `0x2B` | 位置传感器信号被干扰 |
| `0x2D` | 温度传感器超出量程 |
| `0x3C` | 通信超时：默认无保护，需用户自行开启 |
| `0x62` | 堵转 |

### 关节电机错误码

以下为关节电机驱动器的故障码，使用十进制编号。遥控器目前仅显示关节电机的 `01` 报错，以下编号用于查阅驱动器故障含义。

| 故障码 | 故障 | 触发条件 | 说明 |
| ------ | ---- | -------- | ---- |
| `1` | 总线掉线 | 使能总线心跳后，在设置的时间内未接收到 CAN 指令；检测周期：1 ms | — |
| `2` | 母线过压 | 母线电压大于设置的过压值；检测周期：1 ms | — |
| `3` | 母线欠压 | 母线电压小于设置的值并持续 100 ms；检测周期：1 ms | — |
| `4` | 过流 | 电流大于设定的电流；检测周期：1 ms | 可能原因：母线电流过大、缺相、MOS 损坏或其他问题 |
| `5` | ADC 偏移量过大 | 相对于 1.65 基准的偏差大于设置的值；仅在初始化时检测 | — |
| `6` | 位置错误 | 读到的位置信号连续多次错误 | — |
| `7` | 过载 | 电流大于设置的额定电流值并持续一定时间 | 连续超过额定电流的 1.5 倍时，15 s 保护；2 倍时，5 s 保护；2.5 倍时，2 s 保护 |
| `8` | 超速 | 转速大于转速限制的 1.5 倍 | — |
| `9` | MOS 过热 | MOS 温度达到 100 ℃ | 可能原因：持续运行过热、MOS 损坏 |
| `10` | 电机过热 | 电机温度大于设置的值 | 可能原因：持续运行过热、MOS 损坏 |
| `11` | 过流 | 电流大于设定的电流；检测周期：50 μs | 三相电流不平衡 |
| `12` | 过流 | 电流大于设定的电流；检测周期：50 μs | 相电流过大 |
