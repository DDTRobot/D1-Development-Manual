# 底层 SDK（C++ / CAN FD）

## SDK 概述

本章面向底层 C++ / CAN FD 开发，介绍关节控制与电池、IMU、Dock 及关节状态读取接口。硬件通信链路采用 CAN FD，与通过 ROS 2 话题、服务进行应用开发是两条独立入口。

如果你希望调用机器人的上层状态机与运动控制能力，请先阅读[快速开始](Quick_Start.md)与[ROS 2 接口参考](ROS2_Reference.md)。

```{admonition} 使用前确认版本并停止上层服务
:class: important
1. **避免 CAN 接口争用：** 直接运行底层 CAN FD 程序前，请先停止上层 ROS 2 服务：
   `sudo systemctl stop d1_command.service d1_bringup.service d1_system.service`
2. **核对 SDK 版本：** 新版 `d1-ros2` 软件包已直接内置 `ddt_hardware`（位于 `/opt/d1_ros2/`）；公开仓库 `ddt_ros2_control` 的 `main` / `compress_v1` 分支仍保留旧版 `tita_robot` / `canfd_api` 接口。请以设备实际安装的头文件为准，不要混用不同版本的 API。
```

### 系统架构图

```{raw} html
<details class="architecture-details">
  <summary>查看 ROS 2 控制层与 CAN FD 通信链路</summary>
  <a class="image-reference" href="../_static/D1_Uint.png"><img src="../_static/D1_Uint.png" alt="D1 系统架构：指令管理、ROS 2 控制、CAN 消息桥接与 MCU" width="768" height="843" loading="lazy"></a>
</details>
```

---

## 新版内置 SDK（`ddt_hardware`）

新版 `d1-ros2` 安装包已内置 `ddt_hardware` 硬件通信库，安装目录位于 `/opt/d1_ros2/`（无需再额外安装独立的 `ddt-hardware` deb）：

- 头文件：`/opt/d1_ros2/include/ddt_hardware/ddt_hardware.hpp`、`hardware_types.hpp`
- 共享库与构建配置：`/opt/d1_ros2/lib/libddt_hardware.so`、`lib/cmake/ddt_hardware/`、`lib/pkgconfig/ddt_hardware.pc`
- 默认配置文件：`/opt/d1_ros2/share/ddt_hardware/config/d1.yaml`
- 内置命令行工具：`/opt/d1_ros2/bin/ddt_*`

### 内置命令行工具

| 工具 | 说明 | 常用命令 |
| --- | --- | --- |
| `ddt_read_dashboard` | 实时监控电机、IMU、电池、Dock 状态与收发频率 | `/opt/d1_ros2/bin/ddt_read_dashboard -f d1` |
| `ddt_send_motor_command` | 周期发送电机控制指令（`position` / `velocity` / `torque` / `zero`；未传 `-i <id>` 时作用于全部电机） | `/opt/d1_ros2/bin/ddt_send_motor_command -f d1 -m zero -d 5`（单电机测试可加 `-i 0`） |
| `ddt_send_box_control` | 控制箱体底锁与 HDriver（`lock` / `unlock` / `stop` / `hopen` / `hclose`） | `/opt/d1_ros2/bin/ddt_send_box_control -f d1 lock` |
| `ddt_leg_zero_calibration` | 读取关节零位或执行腿部零点标定（详见[常见问题](FAQ.md)） | `/opt/d1_ros2/bin/ddt_leg_zero_calibration -c can0` |

### C++ 最小示例与编译

```cpp
#include <chrono>
#include <cstdio>
#include <thread>
#include <vector>
#include "ddt_hardware/ddt_hardware.hpp"

int main() {
    ddt_hardware::DdtHardware hw("d1");  // 构造时自动初始化，默认读取内置 d1.yaml 配置
    // 等待异步 CAN 接收线程收到首帧硬件反馈
    std::this_thread::sleep_for(std::chrono::milliseconds(500));

    // 轮询读取电机与 IMU 状态
    auto motors = hw.get_motor_states();
    auto imu = hw.get_imu_state();
    auto batteries = hw.get_battery_states();
    std::printf("motors=%zu, batteries=%zu, quat=(%.3f, %.3f, %.3f, %.3f)\n",
                motors.size(), batteries.size(),
                imu.quaternion[0], imu.quaternion[1],
                imu.quaternion[2], imu.quaternion[3]);

    // 发送电机 MIT 控制指令（仅在安全台架下执行）
    std::vector<ddt_hardware::MotorCommand> cmds(hw.get_config().num_motors);
    cmds[0].position = 0.0f;
    cmds[0].velocity = 0.0f;
    cmds[0].kp = 20.0f;
    cmds[0].kd = 1.0f;
    cmds[0].torque = 0.0f;
    cmds[0].enable = true;
    hw.send_motors_command(cmds);
    return 0;
}
```

在外部 CMake 项目中链接内置 `ddt_hardware`：

```cmake
find_package(ddt_hardware REQUIRED)
target_link_libraries(my_app PRIVATE ddt_hardware::ddt_hardware)
```

构建时指定 `/opt/d1_ros2` 为前缀路径：

```bash
cmake -B build -DCMAKE_PREFIX_PATH=/opt/d1_ros2
cmake --build build -j
```

### `DdtHardware` 常用接口速查

| 分类 | 方法 | 说明 |
| --- | --- | --- |
| 生命周期 | `DdtHardware(config)` / `is_ready()` / `initialize()` / `shutdown()` | 支持设备名（如 `"d1"`）、YAML 路径或 `HardwareConfig`；构造时自动初始化，`initialize()` 与 `is_ready()` 均返回当前就绪状态 |
| 状态读取 | `get_motor_states()` / `get_imu_state()` / `get_battery_states()` / `get_dock_state()` / `get_dock_ex_state()` / `get_dock_nfc_state()` / `get_box_state()` | 线程安全轮询最新硬件反馈 |
| 状态回调 | `set_motor_state_callback(cb)` / `set_imu_state_callback(cb)` / `set_battery_state_callback(cb)` / `set_dock_state_callback(cb)` | 硬件帧到达时回调通知 |
| 控制下发 | `send_motor_command(id, cmd)` / `send_motors_command(cmds)` | 自动匹配底层协议发送 MIT（`position` / `velocity` / `kp` / `kd` / `torque` / `enable`）指令 |
| RPC 与机构 | `set_ready_next(mode)` / `set_motor_zero(leg)` / `send_rpc_request(key, value)` / `send_unlock_command()` / `send_box_control_command(ctrl)` | CAN ID `0x170` RPC 控制、Dock 解锁与箱锁控制 |

---

## 旧版底层接口参考（`tita_robot` / `compress_v1`）

以下保留原手册中基于旧版 `tita_robot` 封装的 C++ 函数签名，供使用旧版镜像或公开仓库 [ddt_ros2_control（compress_v1）](https://github.com/DDTRobot/ddt_ros2_control/tree/compress_v1/hardware/examples) 的开发者对照参考（`compress_v1` 示例使用 `canfd_api` / `CanfdApi`，具体以对应仓库 README 为准）。

### 运动控制接口
（1） 设置电机力矩
```cpp
 /**
     * @brief Set the target joint feed-forward torques.
     * @param t the target joint feed-forward torques.
     * @return return true if the target is set successfully.
     */
  bool set_target_joint_t(const std::vector<double> & t);
```

（2）设置电机PD控制
```cpp
  /**
     * @brief MIT control method. Set the target joint positions, velocities, kp, kd and feed-forward torques of the
     motors.
     * @param q the target joint positions in radians.
     * @param v the target joint velocities in radians per second.
     * @param kp the target joint proportional gains.
     * @param kd the target joint derivative gains.
     * @param t the target joint feed-forward torques.
     *
     * @return return true if the target is set successfully
     */
  bool set_target_joint_mit(
    const std::vector<double> & q, const std::vector<double> & v, const std::vector<double> & kp,
    const std::vector<double> & kd, const std::vector<double> & t);
```

------

### 旧版数据读取接口

#### 电池状态查询接口
用于实时获取机器人电池的各项关键参数，支撑电量管理、低电量预警等功能。

```cpp
  /**
     * @brief Get the current battery is connected.
     * @param index: the index of battery.
     * @return bool: if battery is connected, return true.
     */
  bool get_battery_is_connected(int index) const;
  /**
     * @brief Get the current battery voltage.
     * @param index: the index of battery.
     * @return float: current battery voltage in volts.
     */
  float get_battery_voltage(int index) const;
  /**
     * @brief Get the current battery temperature.
     * @param index: the index of battery.
     * @return float: current battery temperature in degrees Celsius.
     */
  float get_battery_temperature(int index) const;
  /**
     * @brief Get the current battery current.
     * @param index: the index of battery.
     * @return float: current battery current in amperes.
     */
  float get_battery_current(int index) const;
  /**
     * @brief Get the current battery percentage.
     * @param index: the index of battery.
     * @return float: current battery percentage in percent.
     */
  float get_battery_percentage(int index) const;
  /**
     * @brief Get the current battery cell voltage.
     * @param index: the index of battery.
     * @return std::vector<float>: current battery cell voltage in volts.
     */
  std::vector<float> get_battery_cell_voltage(int index) const;
```

#### 机器人核心状态获取接口
用于获取机器人运动控制、姿态感知的关键数据，为运动规划、姿态调整提供基础，涵盖 IMU（惯性测量单元）、电机、关节三大模块：

```cpp
/**
     * @brief Get the current states update timeout.
     * @return bool: if current states not update, return true.
     */
  bool imu_data_timeout() const;
  /**
     * @brief Get the current states update timeout.
     * @return bool: if current states not update, return true.
     */
  bool motors_data_timeout() const;
  /**
     * @brief Get the current joint positions in joint space.
     * @return std::vector<double>: current joint positions in radians.
     */
  std::vector<double> get_joint_q() const;

  /**
     * @brief Get the current joint velocities in joint space.
     * @return std::vector<double>: current joint velocities in radians per second.
     */
  std::vector<double> get_joint_v() const;

  /**
     * @brief Get the current joint torques in joint space.
     * @return std::vector<double>: current joint torques in Newton meters.
     */
  std::vector<double> get_joint_t() const;

  /**
     * @brief Get the current joint status.
     * @note Joints status now is in bool value, true means the joint is online(TODO).
     * @return std::vector<uint16_t>: current joint status.
     */
  std::vector<uint16_t> get_joint_status() const;
  /**
     * @brief Get the current imu quaternion of mcu.
     * @note Quaternion sequence is x y z w.
     * @return std::array<double, 4>: current quaternion.
     */
  std::array<double, 4> get_imu_quaternion() const;  // x y z w

  /**
     * @brief Get the current imu acceleration of mcu.
     * @return std::array<double, 3>: current acceleration.
     */
  std::array<double, 3> get_imu_acceleration() const;

  /**
     * @brief Get the current imu angular velocity of mcu.
     * @return std::array<double, 3>: current angular velocity.
     */
  std::array<double, 3> get_imu_angular_velocity() const;
```
