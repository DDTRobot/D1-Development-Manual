# 常见问题

## 机器人连接处异响

若听见机器人连接处有异响，可能是由于连接机构螺丝松动导致。为了方便对接机构快速拆装/替换，连接处螺丝并未使用防松措施，用户可以在使用中定期检查连接处螺丝的紧固情况，如有松动请使用内六角扳手进行紧固。

![机器人拼接机构螺丝位置](../_static/faq1.webp)

## 腿部零位校准

```{warning}
校准前请先**分开前机和后机（确保 Dock 未连接）**，并停止上层 ROS 2 服务以避免争用 CAN 接口：
`sudo systemctl stop d1_command.service d1_bringup.service d1_system.service`
```

先将对应腿摆到机械零位，如下图所示：

![腿部机械零位示意](../_static/leg_setzero.webp)

### 方式一：使用内置 `ddt_leg_zero_calibration`（推荐，新版 `d1-ros2`）

新版 `d1-ros2` 在 `/opt/d1_ros2/bin/` 下直接内置了标零工具，无需启动 ROS 2 环境：

```bash
# 查看当前各关节位置与机械零位偏差（误差 ≤ 0.0175 rad 绿色高亮）
/opt/d1_ros2/bin/ddt_leg_zero_calibration -c can0

# 分别校准左腿与右腿（按提示摆好机械零位后按回车）
/opt/d1_ros2/bin/ddt_leg_zero_calibration -c can0 -l left
/opt/d1_ros2/bin/ddt_leg_zero_calibration -c can0 -l right
```

两腿校准完成后重启机器人即可生效。

### 方式二：使用 `canfd_api` 工具（旧版镜像兼容）

先加载 ROS 2 环境（新版镜像执行 `source /opt/d1_ros2/env.sh`；若旧版镜像无 `env.sh`，改为执行 `source /opt/ros/humble/setup.bash && source /opt/d1_ros2/setup.bash`），再查看帮助与执行校准：

```bash
ros2 run canfd_api leg_zero_calibration -h
# Usage: leg_zero_calibration [options]
# Options:
#   -c, --can-interface  CAN interface name (default: can0)
#   -r, --read           Read joint imu status
#   -l, --leg            Leg name (left/right) (default: left)
#   -h, --help           Show this help message
```

- 校准零位（分开主从机后依次校准）：

```bash
ros2 run canfd_api leg_zero_calibration -l left
# Please place the left leg at the zero position, then press Enter...
```

将对应腿摆到机械零位后回车；另一条腿将 `left` 换成 `right` 重复上述步骤，完成后重启机器人。

- 打印当前位置与机械零位的差值，查验校准结果：

```bash
ros2 run canfd_api leg_zero_calibration -r
# Read joint imu status...
# motor[0] Kinematics Position: 0.229697  Mechanical Position: -0.555701
# motor[1] Kinematics Position: 1.29583   Mechanical Position: -2.10756
# motor[2] Kinematics Position: -2.75634  Mechanical Position: -1.88839
# motor[3] Kinematics Position: -2.69203  Mechanical Position: -2.69203
# motor[4] Kinematics Position: -0.237942 Mechanical Position: 0.547456
# motor[5] Kinematics Position: 1.29602   Mechanical Position: -2.10737
# motor[6] Kinematics Position: -2.75768  Mechanical Position: -1.88973
# motor[7] Kinematics Position: -2.32942  Mechanical Position: -2.32942
```
