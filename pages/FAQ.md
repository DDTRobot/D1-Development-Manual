# FAQ

## Abnormal noise at the robot's connection joint

If abnormal noise is heard at the robot's connection joint, it may be caused by loosened screws in the connecting mechanism. To facilitate quick disassembly/installation or replacement of the docking mechanism, no anti-loosening measures are applied to the screws at the connection. Users should regularly check the tightness of the connection screws during use. If any looseness is found, tighten them with an Allen (hex) key.

![Docking mechanism screw locations](../_static/faq1.webp)

## Leg Zero Position Calibration

```{warning}
Before calibrating, **separate the front and rear units (ensure the dock is disconnected)** and stop the upper-level ROS 2 services to avoid CAN bus contention:
`sudo systemctl stop d1_command.service d1_bringup.service d1_system.service`
```

Place the target leg at its mechanical zero position first, moving each marked joint to its mechanical stop as indicated by the red arrows:

![Leg mechanical zero position](../_static/leg_setzero.webp)

### Method 1: Use the bundled `ddt_leg_zero_calibration` (Recommended, current `d1-ros2`)

Current `d1-ros2` releases bundle the calibration tool directly under `/opt/d1_ros2/bin/` without requiring a ROS 2 environment:

```bash
# Inspect current joint angles and deviations from mechanical zero (errors <= 0.0175 rad highlighted in green)
/opt/d1_ros2/bin/ddt_leg_zero_calibration -c can0

# Calibrate the left and right legs individually (place each leg at mechanical zero when prompted, then press Enter)
/opt/d1_ros2/bin/ddt_leg_zero_calibration -c can0 -l left
/opt/d1_ros2/bin/ddt_leg_zero_calibration -c can0 -l right
```

Restart the robot after calibrating both legs.

### Method 2: Use `canfd_api` (Legacy system images)

Load the ROS 2 environment first (`source /opt/d1_ros2/env.sh`, or on older images without `env.sh`, run `source /opt/ros/humble/setup.bash && source /opt/d1_ros2/setup.bash`), then view help and run calibration:

```bash
ros2 run canfd_api leg_zero_calibration -h
# Usage: leg_zero_calibration [options]
# Options:
#   -c, --can-interface  CAN interface name (default: can0)
#   -r, --read           Read joint status
#   -l, --leg            Leg name (left/right) (default: left)
#   -h, --help           Show this help message
```

- **Perform zero position calibration** (separate master and slave units first, then calibrate one by one):

```bash
ros2 run canfd_api leg_zero_calibration -l left
# Please place the left leg at the zero position, then press Enter...
```

Move the corresponding leg to the mechanical zero position and press Enter. For the other leg, replace `left` with `right` and repeat, then restart the robot.

- **Print the deviation between current position and mechanical zero position** to verify calibration:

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
