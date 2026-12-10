---
myst:
  html_meta:
    description: Switch the D1 to four-point-foot mode, operate it with the remote controller, and return to wheeled quadruped mode.
---

# Four-Point-Foot Mode

## Before You Begin

- Verify that both the ROS 2 software and the embedded software on the D1 in its wheeled quadruped configuration were released after September 28, 2026.
- Keep the original `d1-ros2` and `ddt-hardware` packages so you can restore wheeled quadruped mode.
- **Click to download** the packages for four-point-foot mode:
  - {download}`d1-ros2 (ARM64, approximately 52 MB) <../downloads/four-point-foot/d1-ros2_2.2.64-0local.20261123.185837+dirty_arm64.deb>`
  - {download}`ddt-hardware (ARM64) <../downloads/four-point-foot/ddt-hardware_2.2.17+0020d1a_arm64.deb>`

```{warning}
Power off both the front and rear units before changing the feet.
```

## Switch to Four-Point-Foot Mode

1. Power off both units and replace the wheels on both units with point feet.
2. Power on the front unit. Use `scp` to copy both packages to the front unit's onboard computer. Connect to it over SSH and run these commands from the directory containing the packages:

   ```bash
   # Use the actual filenames of the two packages downloaded in "Before You Begin"
   sudo apt install ./d1-ros2_xxxxx+dirty_arm64.deb
   sudo apt install ./ddt-hardware_xxxxx_arm64.deb
   ```

   Power off the front unit when installation is complete.
3. Power on the rear unit and connect to it over SSH. Prevent the following services from starting automatically at boot:

   ```bash
   sudo systemctl disable d1_bringup d1_system d1_command
   ```

   Then power off the rear unit.
4. Power on both units to enter four-point-foot mode.

## Remote Controller Operation

Use the same controls to stand up and lie down as in wheeled quadruped mode. See the **Quadruped Mode (Default)** table in the [remote controller instructions](D1_remote_ctrl.md) for the flat-ground and stair-climbing controls.

| Four-point-foot mode | Corresponding wheeled quadruped mode |
| --- | --- |
| Flat-ground walking | Flat-ground locomotion (`loco`) |
| Stair climbing | Stair mode (`skill 1`) |

## Restore Wheeled Quadruped Mode

1. Power off both units and replace the point feet on both units with wheels.
2. Power on the front unit and connect to it over SSH. Reinstall the original `d1-ros2` and `ddt-hardware` packages, then power off the front unit.
3. Power on the rear unit and connect to it over SSH. Re-enable the following services at boot:

   ```bash
   sudo systemctl enable d1_bringup d1_system d1_command
   ```

   Then power off the rear unit.
4. Power on the robot as you normally would for wheeled quadruped mode.
