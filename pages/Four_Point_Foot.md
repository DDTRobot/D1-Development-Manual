---
myst:
  html_meta:
    description: D1 四点足模式的切换、遥控器操作和恢复四轮足模式的方法。
---

# 四点足使用方法

## 准备工作

- 确认 D1 四轮足的 ROS 2 软件与嵌入式软件均为 2026 年 9 月 28 日之后的版本。
- 保留设备原配的 `d1-ros2` 和 `ddt-hardware` 安装包，以便恢复四轮足模式。
- 下载以下四点足模式安装包：
  - {download}`d1-ros2（ARM64，约 52 MB） <../downloads/four-point-foot/d1-ros2_2.2.47-0local.20261020.183705+dirty_arm64.deb>`
  - {download}`ddt-hardware（ARM64） <../downloads/four-point-foot/ddt-hardware_2.2.14+693c82d-dirty_arm64.deb>`

```{warning}
更换足端前，务必关闭前机和后机。
```

## 切换到四点足模式

1. 关闭前机和后机，将两台机器的轮足均更换为点足。
2. 启动前机，用 `scp` 将两个安装包上传到前机主机。通过 SSH 登录前机，在安装包所在目录执行：

   ```bash
   sudo apt install ./d1-ros2_2.2.47-0local.20261020.183705+dirty_arm64.deb
   sudo apt install ./ddt-hardware_2.2.14+693c82d-dirty_arm64.deb
   ```

   安装完成后关闭前机。
3. 启动后机，通过 SSH 登录后机，禁用以下服务的开机自启动：

   ```bash
   sudo systemctl disable d1_bringup d1_system d1_command
   ```

   完成后关闭后机。
4. 重新开机，进入四点足模式。

## 遥控器操作

站立和趴下的操作与四轮足模式相同。平地和楼梯模式沿用[四轮足遥控器按键组合](D1_remote_ctrl.md#四轮足模式默认)，对应关系如下：

| 四点足模式 | 对应的四轮足模式 |
| --- | --- |
| 平地 | 平地（`loco`） |
| 楼梯 | 楼梯（`skill 1`） |

## 恢复四轮足模式

1. 关闭前机和后机，将两台机器的点足均更换为轮足。
2. 启动前机，通过 SSH 登录前机，重新安装原配的 `d1-ros2` 和 `ddt-hardware` 安装包，然后关闭前机。
3. 启动后机，通过 SSH 登录后机，恢复以下服务的开机自启动：

   ```bash
   sudo systemctl enable d1_bringup d1_system d1_command
   ```

   完成后关闭后机。
4. 按四轮足的常规流程开机。
