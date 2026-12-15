# Low-level SDK (C++ / CAN FD)

## SDK Overview

This chapter covers low-level C++ / CAN FD development, including joint control and interfaces for reading battery, IMU, dock, and joint state. Hardware communication uses CAN FD, which is an independent development path from ROS 2 topics and services.

To use the robot's high-level FSM and motion control interfaces, start with [Quick Start](Quick_Start.md) and the [ROS 2 interface reference](ROS2_Reference.md).

```{admonition} Check SDK version and stop upper-level services first
:class: important
1. **Avoid CAN bus contention:** Before running any low-level CAN FD program directly, stop all upper-level ROS 2 services:
   `sudo systemctl stop d1_command.service d1_bringup.service d1_system.service`
2. **Verify your SDK version:** Current `d1-ros2` releases bundle `ddt_hardware` directly under `/opt/d1_ros2/`. The public `ddt_ros2_control` repository (`main` / `compress_v1` branches) still retains the legacy `tita_robot` / `canfd_api` APIs. Always refer to the headers installed on your robot and do not mix APIs across versions.
```

### System Architecture Diagram

```{raw} html
<details class="architecture-details">
  <summary>View the ROS 2 control layer and CAN FD communication path</summary>
  <a class="image-reference" href="../_static/D1_Uint.png"><img src="../_static/D1_Uint.png" alt="D1 architecture: command management, ROS 2 control, CAN message bridging, and MCU" width="768" height="843" loading="lazy"></a>
</details>
```

---

## Bundled Low-Level SDK (`ddt_hardware`)

Current `d1-ros2` packages bundle the `ddt_hardware` library directly under `/opt/d1_ros2/` (no separate `ddt-hardware` deb package is required):

- Headers: `/opt/d1_ros2/include/ddt_hardware/ddt_hardware.hpp`, `hardware_types.hpp`
- Shared library & build metadata: `/opt/d1_ros2/lib/libddt_hardware.so`, `lib/cmake/ddt_hardware/`, `lib/pkgconfig/ddt_hardware.pc`
- Default configuration: `/opt/d1_ros2/share/ddt_hardware/config/d1.yaml`
- Bundled CLI utilities: `/opt/d1_ros2/bin/ddt_*`

### Bundled CLI Utilities

| Tool | Description | Typical Usage |
| --- | --- | --- |
| `ddt_read_dashboard` | Monitor motors, IMU, batteries, dock status, and TX/RX rates in real time | `/opt/d1_ros2/bin/ddt_read_dashboard -f d1` |
| `ddt_send_motor_command` | Periodically send motor commands (`position` / `velocity` / `torque` / `zero`; targets all motors unless `-i <id>` is specified) | `/opt/d1_ros2/bin/ddt_send_motor_command -f d1 -m zero -d 5` (add `-i 0` for a single motor) |
| `ddt_send_box_control` | Control box bottom lock and HDriver (`lock` / `unlock` / `stop` / `hopen` / `hclose`) | `/opt/d1_ros2/bin/ddt_send_box_control -f d1 lock` |
| `ddt_leg_zero_calibration` | Read joint zero offsets or calibrate leg mechanical zero (see [FAQ](FAQ.md)) | `/opt/d1_ros2/bin/ddt_leg_zero_calibration -c can0` |

### Minimal C++ Example and Build

```cpp
#include <chrono>
#include <cstdio>
#include <thread>
#include <vector>
#include "ddt_hardware/ddt_hardware.hpp"

int main() {
    ddt_hardware::DdtHardware hw("d1");  // Initializes automatically using the bundled d1.yaml
    // Wait for the async CAN RX thread to receive initial hardware feedback
    std::this_thread::sleep_for(std::chrono::milliseconds(500));

    // Poll motor, IMU, and battery states
    auto motors = hw.get_motor_states();
    auto imu = hw.get_imu_state();
    auto batteries = hw.get_battery_states();
    std::printf("motors=%zu, batteries=%zu, quat=(%.3f, %.3f, %.3f, %.3f)\n",
                motors.size(), batteries.size(),
                imu.quaternion[0], imu.quaternion[1],
                imu.quaternion[2], imu.quaternion[3]);

    // Send MIT motor commands (run only on a safe test bench)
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

Link against the bundled `ddt_hardware` in an external CMake project:

```cmake
find_package(ddt_hardware REQUIRED)
target_link_libraries(my_app PRIVATE ddt_hardware::ddt_hardware)
```

Pass `/opt/d1_ros2` as the prefix path when configuring CMake:

```bash
cmake -B build -DCMAKE_PREFIX_PATH=/opt/d1_ros2
cmake --build build -j
```

### `DdtHardware` API Quick Reference

| Category | Methods | Notes |
| --- | --- | --- |
| Lifecycle | `DdtHardware(config)` / `is_ready()` / `initialize()` / `shutdown()` | Accepts a robot name (e.g. `"d1"`), YAML path, or `HardwareConfig`; initializes on construction, and both `initialize()` and `is_ready()` return current readiness |
| State polling | `get_motor_states()` / `get_imu_state()` / `get_battery_states()` / `get_dock_state()` / `get_dock_ex_state()` / `get_dock_nfc_state()` / `get_box_state()` | Thread-safe polling of the latest hardware feedback |
| Callbacks | `set_motor_state_callback(cb)` / `set_imu_state_callback(cb)` / `set_battery_state_callback(cb)` / `set_dock_state_callback(cb)` | Invoked when new hardware frames arrive |
| Motor control | `send_motor_command(id, cmd)` / `send_motors_command(cmds)` | Automatically matches the underlying protocol to send MIT (`position` / `velocity` / `kp` / `kd` / `torque` / `enable`) commands |
| RPC & mechanisms | `set_ready_next(mode)` / `set_motor_zero(leg)` / `send_rpc_request(key, value)` / `send_unlock_command()` / `send_box_control_command(ctrl)` | CAN ID `0x170` RPC commands, dock unlock, and box lock control |

---

## Legacy Low-Level API Reference (`tita_robot` / `compress_v1`)

The C++ signatures below are retained from the original manual for developers working with older system images or the public [ddt_ros2_control (`compress_v1`)](https://github.com/DDTRobot/ddt_ros2_control/tree/compress_v1/hardware/examples) examples (`compress_v1` uses `canfd_api` / `CanfdApi`; refer to that repository's README for exact usage).

### Motion Control Interfaces

(1) Set motor torque

```cpp
 /**
     * @brief Set the target joint feed-forward torques.
     * @param t the target joint feed-forward torques.
     * @return return true if the target is set successfully.
     */
  bool set_target_joint_t(const std::vector<double> & t);
```

(2) Set MIT PD control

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

### Legacy Data Reading Interfaces

#### Battery Status Query Interfaces

Used to obtain real-time battery parameters for power management and low-battery warnings.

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

#### Robot Core State Interfaces

These interfaces provide essential data for motion control and state estimation, covering IMU, motor, and joint modules.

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
