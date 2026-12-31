# D1 各模块OTA

本章节介绍D1各模块OTA升级方法。

## 一、D1 ros2

1. 升级前请先确认机器人运行正常，并确认机器人处于趴下状态。**注意**：更新之前关闭 48V 电源，只留 12V，否则机器人容易失控。
   ![off_48v](../_static/off_48v.jpg)

```bash
# 先停止全部 ROS 2 运行服务
sudo systemctl stop d1_command.service d1_bringup.service d1_system.service

sudo apt update # 若安装 .deb 包失败，请先执行此命令再重新安装

# 在线安装或安装本地 deb 包（新版 d1-ros2 已内置 ddt_hardware，无需单独安装 ddt-hardware）
sudo apt install d1-ros2
# 本地 deb 包安装示例：
# sudo apt install ./d1-ros2_*.deb
```

查看已安装版本：

```bash
dpkg -l d1-ros2
```

如需彻底卸载并清理安装目录（**破坏性操作，按需单独执行**）：

```bash
sudo dpkg --purge d1-ros2
sudo rm -rf /opt/d1_ros2
```

安装后服务文件位于 `/lib/systemd/system/`，默认开机自启的三个主服务为 `d1_system.service`、`d1_bringup.service`、`d1_command.service`（另随包提供默认不自启的 `d1_logger.service` 与 `d1h_with_arm.service`，按需手动启停）。

```{warning}
如果用户在开发控制器或新功能时，请先停止全部三个运行服务（`d1_command.service`、`d1_bringup.service`、`d1_system.service`），并且不要进行双足/四足切换。
```

## 二、MCU模块OTA

由于 MCU 模块 OTA 升级需要使用到 OTA 升级工具，请先下载 OTA 升级工具。

```bash
sudo apt update
sudo apt-get install motor-upgrade

# 注意电脑中是否安装 python3-pip 依赖，若无请先安装

# 升级 MCU 模块固件与电机固件前，需先停止占用 CAN 的 ROS 2 服务
sudo systemctl stop d1_command.service d1_bringup.service d1_system.service
otafifth_demo -f $BIN_PATH

# 升级完成后可查询 MCU 版本
can-app -Version
```

```{note}
请注意！为保证升级正常，请先确定机器人运行正常（双轮足 8 个 / 四轮足 16 个电机均通讯正常），并将机器调为趴下状态。
```

## 各模块版本查询指令汇总

以下命令均在机器人内置电脑的 SSH 会话中执行。PMS、BMS、拼接件与电机的查询脚本随对应 OTA 升级包提供，目录名以实际解压出的升级包为准。

### 软件包版本

**d1-ros2 软件包**

```bash
dpkg -l d1-ros2
```

**crsf-app 遥控器配对软件**

```bash
sudo dpkg -l crsf-app
```

### MCU / 运控固件

```bash
# 先停止占用 CAN 的 ROS 2 服务
sudo systemctl stop d1_command.service d1_bringup.service d1_system.service
can-app -Version
# 查询完成后按需恢复服务
sudo systemctl start d1_command.service d1_bringup.service d1_system.service
```

### PMS

```bash
cd pms_upgrade_1201/get_pms_version/get_pms_version
bash get_pms_version.sh
```

### BMS

```bash
cd pms_upgrade_0923/get_pms_version/get_pms_version
bash get_bms_version.sh
```

### 拼接件 can-adapter / Box

```bash
cd adapter_upgrade_rc3.1/adapter_upgrade/get_adapter_version/
bash get_adapter_version.sh
```

- Box 需在四轮足趴下供电后，使用同一 adapter-ota 工具查询。

### 关节电机 P10 / 轮毂电机 M15

```bash
sudo systemctl stop d1_bringup.service
cd motor_upgrade-main/motor_upgrade_demo/
chmod 777 update-motor.sh
sudo ./update-motor.sh
```

在显示 Y/N 选择处选 **N** 不升级，返回日志中读取 P10 与轮毂 M15 的版本号；演示脚本见 [motor_upgrade_demo](https://github.com/wyz1475579882/motor_upgrade/tree/main/motor_upgrade_demo)。

```{warning}

查询版本过程中会变更 MCU 固件，查询结束后需补升最新 MCU 固件：`otafifth_demo -f <zephyr 固件包>`，等待出现 `MCU install success`。
```

### 遥控器本体、发射机与接收机

在遥控器设置菜单中进入「固件查询」，可查看遥控器本体、发射机、接收机与 ROS 的版本号。

### 接收机 ELRS 固件

```bash
sudo systemctl stop d1_system.service
crsf-app -version
sudo systemctl start d1_system.service
```

## 三、系统恢复出厂设置

**注意事项**

1. 请仔细阅读使用须知及刷机文档。如开始进行刷机，即视为已阅读下述须知。
2. 该系统的刷机是不可逆的过程，本质上是将系统恢复出厂状态，注意个人数据进行备份。
3. 刷机过程中请勿进行任何操作，请勿断电。

**一、准备工作**
刷机工具：**Ubuntu 22.04 系统电脑**
硬件准备：D1 随包装的刷机线（插入 DBG 口，先插线再上电，本地电脑输入 `lsusb` 检查有没有 NVIDIA 设备）；
此操作需要将刷机包下载至电脑（必须 Linux 系统）中，并创建新的文件夹，将刷机包解压至新建的文件夹中。

```bash
# in ubuntu22.04 host computer
sudo apt install abootimg binfmt-support binutils cpio cpp device-tree-compiler dosfstools \
        lbzip2 libxml2-utils nfs-kernel-server openssl python3-yaml qemu-user-static \
        sshpass udev uuid-runtime whois rsync zstd lz4
# 全部复制，这是 NVIDIA 刷机所需要的依赖，请首先将以上依赖安装在刷机的电脑中，而不是机器人
```

1. Download apollo-ubuntu-${date}.tar （下载对应日期的系统软件包；目前最新系统包可找我司FAE同事获取)
2. mkdir apollo-ubuntu（可在电脑系统的任意位置创建文件夹）
3. tar -xf apollo-ubuntu-${date}.tar -C apollo-ubuntu （解压系统软件包至新建文件夹中）

**二、开始刷机**
进入刚刚创建的文件夹

1. cd  apollo-ubuntu
2. sudo ./flash_robot.sh
   注意！部分Ubuntu中可能缺少sshpass和nfs-kernel-server两个插件，缺哪个装哪个
   ![f1](../_static/flash1.JPEG)
   ![f2](../_static/flash2.JPEG)

**三、结束标记**
刷机完成时可以看到以下信息

```text
1. Flash is successful
2. Reboot device
3. Cleaning up...
4. Log is saved to Linux_for_Tegra/initrdlog/flash_3-1_0_20240821-140503.log
```

并且输入指令`lsusb`能看到这个信息
![f3](../_static/flash3.JPEG)

## 四、遥控器固件升级

**工具准备**： windows系统（11以上）、USB-C数据线
**操作步骤**
**1.使手柄进入固件更新模式**
（1） 同时按下以下两个地方的按钮，如图
![cup1](../_static/cup1.PNG)
![cup2](../_static/cup2.PNG)
（2）按下按钮后会进入如图界面，即成功进入固件更新模式
![cup3](../_static/cup3.PNG)
**2.开始更新**
（1）使用USB-C数据线连接手柄与电脑，电脑会弹出U盘界面（该界面是手柄内置存储器的界面）
![cup4](../_static/cup4.PNG)
（2）将最新的`firmware.bin`放到`FIRMWARE`目录下，如上图所示。（Ps.若没有手柄固件或最新固件的用户可联系我司售后工程师索要。）
（3）将USB-C数据线与手柄断开，按下右边按钮，一直按着直到手柄界面出现**writing**的界面，即在烧写固件中。随即请耐心等待其烧写完毕出现**Writing Complete**的界面。如图
![cup5](../_static/cup5.PNG)
![cup6](../_static/cup6.PNG)
![cup7](../_static/cup7.PNG)
（4）随后按下开关机键重启手柄，按下右边按钮，朝中间按下，会出现 `mode select` 界面
![手柄 mode select 界面](../_static/remote_1.png)
**3.更新接收机**
完成以上步骤就是完成了第一阶段固件更新！
接下来就是更新接收机的时候。
（1）首先遥控器开机后，右边按键向左推进入界面后 按键依次进入 `Tools -> ExpressLRS -> WiFi Connectivity -> Enable WiFi`
![进入 Tools 菜单](../_static/cup8.PNG)
![选择 ExpressLRS](../_static/cup9.PNG)
![进入 WiFi Connectivity](../_static/cup10.png)
![开启 Enable WiFi](../_static/cup11.png)
（2）电脑连接 Wi-Fi，Wi-Fi 账号：`ExpressLRS TX`，密码：`expresslrs`
连接 Wi-Fi 后，浏览器会弹出 update Web 端，如果弹不出，手动输入 `10.0.0.1`，同时确保 Wi-Fi 正常连接，并选择要更新的文件
![选择接收机固件更新文件](../_static/cup12.png)
（3）点击 `UPDATE`，如果更新不成功，如上图，先更新第一文件夹的模块
![点击 UPDATE 更新固件](../_static/cup13.png)
（4）更新成功会有如图界面
![接收机更新成功界面](../_static/cup14.png)
（5）完成以上步骤后，重启手柄，配置遥控器控制速率，右边按键向左推进入界面后依次进入 `Tools -> ExpressLRS -> Telem Ratio 1:128`（按下选中，出现闪烁，说明选中），如图
![选择 Telem Ratio 选项](../_static/cup15.png)
（6）向下推至 `1:8`，按下中间确定，配置完成！
![设置 Telem Ratio 为 1:8](../_static/cup16.png)
至此手柄固件已全部升级完成！！
