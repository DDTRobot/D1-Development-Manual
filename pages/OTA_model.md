# D1 modules OTA

This chapter describes the OTA upgrade methods for each D1 module.

## 1. D1 ros2
1. Before upgrading, please ensure that the robot is operating normally and that the robot is in the prone position.

```{warning}
Before updating, switch off the 48 V supply and leave only the 12 V supply on. Otherwise, the robot may move uncontrollably.
```

![Remote switch controls: turn off only the 48 V supply before updating](../_static/off_48v.png)

```bash
# Stop all running ROS 2 services first
sudo systemctl stop d1_command.service d1_bringup.service d1_system.service

sudo apt update # If installing the .deb package fails, run this first and retry

# Install online or from a local .deb package (current d1-ros2 bundles ddt_hardware; no separate ddt-hardware package needed)
sudo apt install d1-ros2
# Example for installing a local .deb package:
# sudo apt install ./d1-ros2_*.deb
```

Check the installed version:

```bash
dpkg -l d1-ros2
```

To completely uninstall and remove the installation directory (**destructive operation — run separately only when needed**):

```bash
sudo dpkg --purge d1-ros2
sudo rm -rf /opt/d1_ros2
```

After installation, service unit files are placed under `/lib/systemd/system/`. The three primary services enabled at boot are `d1_system.service`, `d1_bringup.service`, and `d1_command.service` (the package also installs `d1_logger.service` and `d1h_with_arm.service`, both disabled by default for on-demand use).

```{warning}
When developing custom controllers or new features, stop all three running services (`d1_command.service`, `d1_bringup.service`, `d1_system.service`) first and do not perform biped-wheeled/quadruped mode switching.
```

## 2. MCU Module OTA

Since MCU module OTA requires the OTA upgrade tool, please download it first.

```bash
sudo apt update
sudo apt-get install motor-upgrade

# Note: Please check whether python3-pip is installed. Install if necessary.

# Stop ROS 2 services using the CAN bus before upgrading MCU and motor firmware
sudo systemctl stop d1_command.service d1_bringup.service d1_system.service
otafifth_demo -f $BIN_PATH

# After upgrading, you may check the MCU version
can-app -Version
```

```{note}
Please note: To ensure successful upgrading, confirm that the robot is functioning normally (all 8 motors in biped mode / all 16 motors in quadruped mode communicate properly), and place the robot in the prone posture.
```

(component-versions)=

## Component version reference

Run these commands over SSH on the robot’s onboard computer. The PMS, BMS, docking adapter, and motor scripts come with their respective OTA packages. Start each example in the directory containing the extracted package and adjust the path to match your package.

### Software packages

**D1 ROS 2 package**

```bash
dpkg -l d1-ros2
```

**Remote controller pairing software**

```bash
sudo dpkg -l crsf-app
```

(mcu-version)=

### MCU (motion control firmware)

```bash
# Stop the ROS 2 services that use the CAN bus.
sudo systemctl stop d1_command.service d1_bringup.service d1_system.service
can-app -Version
# Restart the services as needed after the check.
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

### Docking adapter (can-adapter) and Box

```bash
cd adapter_upgrade_rc3.1/adapter_upgrade/get_adapter_version/
bash get_adapter_version.sh
```

For the Box, put the robot in quadruped mode and lower it to the prone position. Once the Box has power, use the same `adapter-ota` tool to check its version.

### P10 joint motors and M15 wheel hub motors

```{warning}
Checking motor versions changes the MCU firmware even if you skip the motor upgrade. Have the latest Zephyr firmware package ready before you start.
```

```bash
sudo systemctl stop d1_bringup.service
cd motor_upgrade-main/motor_upgrade_demo/
chmod u+x update-motor.sh
sudo ./update-motor.sh
```

At the **Y/N** prompt, choose **N** to skip the motor upgrade. Read the P10 and M15 versions in the log output. See [motor_upgrade_demo](https://github.com/wyz1475579882/motor_upgrade/tree/main/motor_upgrade_demo) for the script.

After the check, **reinstall the latest MCU firmware**. Set `BIN_PATH` to the path of the latest Zephyr firmware package, run `otafifth_demo -f "$BIN_PATH"`, and wait for `MCU install success`.

### Remote controller, transmitter, and receiver

Open **Firmware Query** in the remote controller’s settings menu to view the versions of the controller, transmitter, receiver, and ROS.

### Receiver ELRS firmware

```bash
sudo systemctl stop d1_system.service
crsf-app -version
sudo systemctl start d1_system.service
```

## 3. System Restore to Factory Settings

**Precautions**

1. Carefully read the instructions and flashing documentation. Once flashing begins, it is deemed that the user has read the following notes.
2. System flashing is an irreversible process. Essentially, it restores the system to factory state. Please ensure you back up personal data.
3. Do not operate the robot or power it off during the flashing process.

**Preparation**

Flashing tool: **Ubuntu 22.04 computer**

Hardware: The flashing cable packaged with D1 (insert it into the DBG port; plug in the cable before powering on). Run `lsusb` on the host computer to check for an NVIDIA device.

This process requires downloading the flashing package to the computer (Linux system only). Create a new folder and extract the flashing package into this new folder.

```bash
# on the Ubuntu 22.04 host computer
sudo apt install abootimg binfmt-support binutils cpio cpp device-tree-compiler dosfstools \
        lbzip2 libxml2-utils nfs-kernel-server openssl python3-yaml qemu-user-static \
        sshpass udev uuid-runtime whois rsync zstd lz4
# Copy everything — these are dependencies required by NVIDIA for flashing.
# Install all dependencies on the computer used for flashing, NOT on the robot.
```
1. Download `apollo-ubuntu-${date}.tar` (download the system package of the corresponding date; contact our FAE team for the latest system package).
2. `mkdir apollo-ubuntu` (you may create this folder anywhere on the computer).
3. `tar -xf apollo-ubuntu-${date}.tar -C apollo-ubuntu` (extract the package into the newly created folder).

**2. Start Flashing**

Enter the folder you just created:

1. `cd apollo-ubuntu`
2. `sudo ./flash_robot.sh`
Note: Some Ubuntu systems may lack **sshpass** and **nfs-kernel-server**. Install whichever is missing.
![Flashing step 1](../_static/flash1.JPEG)
![Flashing step 2](../_static/flash2.JPEG)

**3. Completion Indication**
When flashing is complete, you will see the following information:

```text
1. Flash is successful
2. Reboot device
3. Cleaning up...
4. Log is saved to Linux_for_Tegra/initrdlog/flash_3-1_0_20240821-140503.log
```
Running `lsusb` will also show information similar to the following:
![Flashing completion lsusb check](../_static/flash3.JPEG)



## 4. Remote Controller Firmware Upgrade

**Required tools**: Windows system (Windows 11 or later), USB-C cable
 **Procedure**
**Enter Firmware Update Mode**
(1) Press the two buttons shown in the image simultaneously:
![cup1](../_static/cup1.PNG)
![cup2](../_static/cup2.PNG)
(2) After pressing the buttons, the controller enters the interface shown below, indicating successful entry into firmware update mode:
![cup3](../_static/cup3.PNG)
**2.  Start Updating**
(1) Connect the controller to the PC via USB-C. A USB drive window will appear (this is the controller’s internal storage):
![cup4](../_static/cup4.PNG)
(2) Place the latest `firmware.bin` into the `FIRMWARE` directory as shown above.
 (PS. If you do not have a firmware file or need the latest version, please contact our support engineers.) 

(3) Disconnect the USB-C cable, press the right button, and hold it until the screen displays **writing**, indicating that the firmware is being flashed. Wait patiently until **Writing Complete** appears:
![cup5](../_static/cup5.PNG)
![cup6](../_static/cup6.PNG)
![cup7](../_static/cup7.PNG)
(4) Restart the controller by pressing the power button. Then press the right button inward to enter the `mode select` interface:
![Remote controller Mode menu after restarting](../_static/remote_1.png)
**3.Update the Receiver**

Completing the above steps finishes the first stage of the firmware upgrade.
 Next, update the receiver:

(1) After powering on the controller, push the right button leftwards, then navigate:
 `Tools → ExpressLRS → WiFi Connectivity → Enable WiFi`
![Enter Tools menu](../_static/cup8.PNG)
![Select ExpressLRS](../_static/cup9.PNG)
![Open WiFi Connectivity](../_static/cup10.png)
![Enable WiFi](../_static/cup11.png)
(2) Connect your PC to the Wi-Fi network:
 Wi-Fi name: **ExpressLRS TX**
 Password: **expresslrs**

After connecting to Wi-Fi, the update page should open in your browser. If it does not, enter `10.0.0.1` manually and make sure the Wi-Fi connection is active. Select the file to update.

![Select receiver firmware file](../_static/cup12.png)
(3) Click **UPDATE**. If the update fails as shown, update the module in the first folder first:
![Click UPDATE to flash firmware](../_static/cup13.png)
(4) Updating successfully will display the following interface:
![Receiver firmware update complete](../_static/cup14.png)
(5) After completing the above, restart the controller and configure the telemetry ratio:
 `Tools → ExpressLRS → Telem Ratio` → Set to **1:128**
 Press to select (flashing indicates selected):
![Select Telem Ratio](../_static/cup15.png)
(6) Scroll down to **1:8**, press the middle button to confirm. Configuration complete:
![Set Telem Ratio to 1:8](../_static/cup16.png)

At this point, the controller firmware has been fully upgraded.
