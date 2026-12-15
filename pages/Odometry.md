# Using odometry

D1's wheeled-legged odometry is published by the `wheeled_legged_odometry` controller plugin on `/odom` (a global topic without the `$ROBOT_NS` prefix; contact-point poses are also published on `/wheeled_odometry/contact_points`). Odometry provides the robot's estimated pose and velocity. Use it to monitor short-range motion, record a trajectory, or provide a local motion reference for navigation. The examples on this page read data without sending motion commands.

## Inspect the odometry topic

Follow the [Quick Start](Quick_Start.md) to log in to the robot and run `source /opt/d1_ros2/env.sh` to load the ROS 2 environment.

```bash
ros2 topic info /odom --verbose
ros2 topic echo /odom --once
ros2 topic hz /odom
```

Use `info --verbose` to check the message type, publishing nodes, and QoS settings. This guide uses the standard `nav_msgs/msg/Odometry` message; the publisher uses `RELIABLE / VOLATILE` QoS by default. Check your robot's output for the actual frame names and receive rate.

`echo --once` exits after receiving one message. `hz` displays the rate at which its subscriber receives messages. Press **Ctrl+C** to stop it.

**Publish rate: approximately 400 Hz** (synchronized with the current 400 Hz `controller_manager` update rate).

## Interpret pose and velocity

| Field | Meaning |
| --- | --- |
| `header.stamp` | Message timestamp, used to align odometry with other sensor data. |
| `header.frame_id` | Reference frame for the pose, fixed to `odom`. |
| `child_frame_id` | Base frame in which velocity is expressed, prefixed with the robot namespace by default (e.g. `/$ROBOT_NS/base_link`, or `/base_link` without a namespace). |
| `pose.pose.position` | Robot position in the reference frame, in meters. |
| `pose.pose.orientation` | Robot orientation in the reference frame, represented as a quaternion `(x, y, z, w)`. The `z` component is not the yaw angle. |
| `twist.twist.linear` / `twist.twist.angular` | Linear velocity (m/s) and angular velocity (rad/s), expressed in `child_frame_id` (body frame). |
| `pose.covariance` / `twist.covariance` | Not populated in the current implementation (all zeros). When fusing odometry with other sensors, do not treat all-zero covariance as high-confidence observations. |

To display only the position:

```bash
ros2 topic echo /odom --field pose.pose.position
```

## Check coordinate frames and TF

`wheeled_legged_odometry` broadcasts the `odom → child_frame_id` TF transform alongside `/odom`. On hardware, the frame usually carries the `$ROBOT_NS` namespace prefix—verify the actual `child_frame_id` before querying TF (note that `child_frame_id` in `/odom` has a leading `/`, but ROS 2 Humble `tf2` queries **must omit the leading `/`**, i.e. `$ROBOT_NS/base_link`, or `base_link` without a namespace):

```bash
ros2 topic echo /odom --field child_frame_id --once
ros2 run tf2_ros tf2_echo odom $ROBOT_NS/base_link
```

To view the local trajectory in RViz2, set **Fixed Frame** to the message's `header.frame_id`, add an **Odometry** display, and set its **Topic** to `/odom`.

The `odom` frame provides a continuous local motion reference over short periods, but it drifts over time. Do not treat a pose in `odom` as a global pose in `map`. When connecting odometry to a navigation stack, check that both the topic and the TF transforms match the navigation configuration. Do not substitute a static transform for the `odom → base_link` transform, which changes as the robot moves.

## Subscribe from a Python node

Save this example as `read_odom.py` and run it in a terminal where the ROS 2 environment is loaded. The example subscribes to odometry and prints position and velocity without controlling the robot. It uses the sensor data QoS profile (`BEST_EFFORT`), so it can receive data from both `BEST_EFFORT` and `RELIABLE` publishers.

```python
import rclpy
from nav_msgs.msg import Odometry
from rclpy.qos import qos_profile_sensor_data


def main():
    rclpy.init()
    node = rclpy.create_node('read_odom')

    def on_odom(msg):
        position = msg.pose.pose.position
        velocity = msg.twist.twist.linear
        node.get_logger().info(
            f'{msg.header.frame_id}: x={position.x:.3f}, y={position.y:.3f} m; '
            f'{msg.child_frame_id}: vx={velocity.x:.3f} m/s',
            throttle_duration_sec=1.0,
        )

    node.create_subscription(Odometry, '/odom', on_odom, qos_profile_sensor_data)
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

```bash
python3 read_odom.py
```

If your configuration uses a different topic name, such as `/robot1/odom`, remap it at runtime:

```bash
python3 read_odom.py --ros-args -r /odom:=/robot1/odom
```

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `/odom` is missing | On the robot, run `ros2 topic find nav_msgs/msg/Odometry` to see whether odometry is available on another topic. If other D1 topics are also missing, check the ROS 2 environment. If only odometry is missing, check whether the current launch configuration enables an odometry publisher or controller. |
| The topic exists, but no messages arrive | Run `ros2 topic info /odom --verbose` to verify that a publisher exists and check its QoS settings. If the publisher uses `BEST_EFFORT` reliability, try `ros2 topic echo /odom --qos-reliability best_effort --once`. |
| Messages arrive, but TF lookup fails | Check the actual names of both frames and verify that a node publishes the transform between them. |
