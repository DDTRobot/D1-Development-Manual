# D1 ROS 2 开机服务与跨主机发现配置

本页介绍 D1 机器人 ROS 2 开机自启动服务、Cyclone DDS 网络发现，以及开发主机连接机器人的配置方法。

## 配置目标

- 机器人开机后自动启动 ROS 2 服务。
- 机器人统一通过 `/opt/d1_ros2/env.sh` 配置 ROS Domain ID（出厂默认 `42`，下文以自定义 `69` 为例）与 Cyclone DDS。
- 开发主机通过有线网络发现机器人 ROS 2 节点。
- 避免 ROS 2 daemon 使用错误的 RMW 实现。
- 避免开机时 `eth0` 尚未就绪导致节点启动失败。

## 网络参数

| 设备 | 网卡 | IPv4 地址 | ROS Domain ID | RMW 实现 |
| --- | --- | --- | --- | --- |
| D1 机器人 | `eth0` | `192.168.19.90/24` | `69`（示例，默认 `42`） | `rmw_cyclonedds_cpp` |
| 开发主机 | `eno1` | `192.168.19.93/24` | `69`（需与机器人一致） | `rmw_cyclonedds_cpp`（推荐） |

开始配置前确认主机可以访问机器人：

```bash
ping -c 3 192.168.19.90
```

## 机器人 ROS 2 环境

机器人登录 shell 与 systemd 服务统一使用 `/opt/d1_ros2/env.sh` 加载 ROS 2 环境。在 `/home/robot/.bashrc` 末尾添加：

```bash
# D1 ROS 2 environment
source /opt/d1_ros2/env.sh
```

不要再单独配置 `/opt/ros/humble/setup.bash` 和 `ROS_DOMAIN_ID`，避免登录 shell 与 systemd 服务使用不同的 RMW 或 Domain 配置。

`/opt/d1_ros2/env.sh` 默认绑定 `lo` 回环接口（仅本机通信）并使用 `ROS_DOMAIN_ID=42`。需要跨主机通信时，编辑 `/opt/d1_ros2/env.sh`，将 `CYCLONEDDS_INTERFACE` 改为实际网卡名（例如 `eth0`），并按需调整 `ROS_DOMAIN_ID`：

```bash
export ROS_DOMAIN_ID=69
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI="file:///opt/d1_ros2/cyclonedds.xml"

# 默认为 lo（仅本机）；跨主机发现请改为实际网卡名（如 eth0）
export CYCLONEDDS_INTERFACE="${CYCLONEDDS_INTERFACE:-eth0}"
```

当 `CYCLONEDDS_INTERFACE` 不是 `lo` 时，`env.sh` 会自动派生以下参数，避免超过以太网 MTU 导致 IP 分片：

- `CYCLONEDDS_MULTICAST=true`（`lo` 时为 `false`）
- `CYCLONEDDS_MAX_MESSAGE_SIZE=1400`（`lo` 时为 `65500`）

```{note}
- 如设备仍为较早版本系统且存在单独的 `/opt/d1_ros2/ros2.env`，请在 `ros2.env` 中修改 `ROS_DOMAIN_ID`、`ROS_LOCALHOST_ONLY=0` 并在 `cyclonedds.xml` 中手动指定网卡名；新版本 `d1-ros2` 已将全部配置合并到 `/opt/d1_ros2/env.sh`。
- 升级 `d1-ros2` 软件包会覆盖 `/opt/d1_ros2/env.sh` 为默认值，OTA 升级后请重新核对或恢复自定义网卡与 `ROS_DOMAIN_ID` 配置。
```

## Cyclone DDS 网络配置

机器人 `/opt/d1_ros2/cyclonedds.xml` 默认通过环境变量占位符读取 `env.sh` 注入的网卡、组播与最大报文长度，**通常无需手工改动**：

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

如果 `CYCLONEDDS_INTERFACE` 保持默认的 `lo`，ROS 2 节点只能在机器人本机发现，外部开发主机无法发现机器人话题。

## systemd 开机服务

机器人开机自启动以下三个主服务（另随包安装默认不自启的 `d1_logger.service` 用于按需录制 bag/日志，以及 `d1h_with_arm.service` 用于机械臂惯量计算）：

| 服务 | 启动内容 |
| --- | --- |
| `d1_system.service` | `crsf_joy`、`system_status_broadcaster`（遥控输入、硬件反馈与系统诊断） |
| `d1_bringup.service` | `controller_manager`、RL / 里程计控制器插件、`robot_state_publisher` |
| `d1_command.service` | `teleop_command`、`command_gateway`、`controller_switcher`（遥控处理、SDK 仲裁与模式切换） |

服务启动顺序为：

```text
d1_system.service
        ↓
d1_bringup.service
        ↓
d1_command.service
```

### 等待 eth0 就绪

Cyclone DDS 指定 `eth0` 后，服务必须等待网卡获得 IPv4 地址。分别创建：

```text
/etc/systemd/system/d1_system.service.d/wait-for-eth0.conf
/etc/systemd/system/d1_bringup.service.d/wait-for-eth0.conf
/etc/systemd/system/d1_command.service.d/wait-for-eth0.conf
```

三个文件内容相同：

```ini
[Unit]
Wants=network-online.target
After=network-online.target NetworkManager-wait-online.service

[Service]
ExecStartPre=/usr/bin/timeout 60 /bin/bash -c 'until /usr/sbin/ip -4 -o address show dev eth0 scope global | /usr/bin/grep -q "inet "; do /usr/bin/sleep 1; done'
```

应用配置：

```bash
sudo systemctl daemon-reload
sudo systemctl enable d1_system.service
sudo systemctl enable d1_bringup.service
sudo systemctl enable d1_command.service
```

按依赖顺序重启：

```bash
sudo systemctl stop d1_command.service d1_bringup.service d1_system.service
sudo systemctl start d1_system.service
sudo systemctl start d1_bringup.service
sudo systemctl start d1_command.service
```

## 开发主机配置

推荐在开发主机上同样安装并使用 `rmw_cyclonedds_cpp`，避免跨 RMW 带来的发现与 QoS 兼容问题：

```bash
sudo apt install ros-humble-rmw-cyclonedds-cpp
```

在开发主机 `~/.bashrc` 末尾添加（`ROS_DOMAIN_ID` 需与机器人保持一致）：

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=69
export ROS_LOCALHOST_ONLY=0
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

如果开发主机有多张网卡（如同时连着 Wi-Fi 与有线网口 `eno1`），可参考机器人侧编写本机 `cyclonedds.xml` 并设置 `CYCLONEDDS_URI` 绑定到连接机器人的网卡。

应用并确认配置：

```bash
source ~/.bashrc
echo "$ROS_DOMAIN_ID"
echo "$ROS_LOCALHOST_ONLY"
echo "$RMW_IMPLEMENTATION"
```

预期输出：

```text
69
0
rmw_cyclonedds_cpp
```

## ROS 2 daemon 刷新

如果修改环境后仍看不到机器人 topic，停止旧 daemon 并重新启动：

```bash
ros2 daemon stop
ros2 daemon start
ros2 topic list
```

也可以绕过 daemon 直接检查 DDS 发现结果：

```bash
ros2 topic list --no-daemon
```

正常情况下可以看到带机器人命名空间的 topic，例如：

```text
/d15039751/joint_states
/d15039751/robot_description
/d15039751/command/cmd_twist
/d15039751/system_status_broadcaster/diagnostic
/tf
/tf_static
```

## 状态检查

在机器人上检查服务：

```bash
systemctl is-enabled d1_system.service d1_bringup.service d1_command.service
systemctl is-active d1_system.service d1_bringup.service d1_command.service
```

查看本次开机日志：

```bash
journalctl -b -u d1_system.service \
  -u d1_bringup.service \
  -u d1_command.service --no-pager
```

检查网卡、控制器插件与生命周期节点状态：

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

正常运行时，上述 5 个节点均应返回 `active [3]`，且 `controller_manager` 中当前构型对应的 `*_rl_controller` 与 `*_wheeled_legged_odometry` 处于 `active`。

## 常见问题

### 只能看到 `/parameter_events` 和 `/rosout`

通常是 ROS 2 daemon 使用了错误的 RMW 实现。检查 daemon：

```bash
pgrep -af ros2-daemon
```

机器人应显示：

```text
--ros-domain-id 69 --rmw-implementation rmw_cyclonedds_cpp
```

重新加载环境并刷新 daemon：

```bash
source /opt/d1_ros2/env.sh
ros2 daemon stop
ros2 daemon start
```

### 当前主机看不到机器人 topic

首先检查当前终端，而不是只检查 `.bashrc` 文件：

```bash
echo "$ROS_DOMAIN_ID"
```

如果输出为 `42`，说明当前终端仍然保留旧环境。执行：

```bash
source ~/.bashrc
ros2 daemon stop
ros2 daemon start
```

### `eth0: does not match an available interface`

该错误表示服务启动时 `eth0` 尚未创建或尚未获得 IPv4 地址。确认三个 systemd drop-in 文件已经安装，然后执行：

```bash
sudo systemctl daemon-reload
sudo systemctl restart d1_system.service
sudo systemctl restart d1_bringup.service
sudo systemctl restart d1_command.service
```

