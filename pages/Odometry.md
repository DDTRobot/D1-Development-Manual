# Using odometry

D1 publishes odometry on `/odom`. Odometry provides the robot's estimated pose and velocity. Use it to monitor short-range motion, record a trajectory, or provide a local motion reference for navigation. The examples on this page read data without sending motion commands.

## 1. Inspect `/odom`

Follow the [Quick Start](Quick_Start.md) to log in to the robot and load the ROS 2 environment.

```bash
ros2 topic info /odom --verbose
ros2 topic echo /odom --once
ros2 topic hz /odom
```

Use `info --verbose` to check the message type, publishing nodes, and QoS settings. This guide uses the standard `nav_msgs/msg/Odometry` message. Check your robot's output for the actual frame names and receive rate.

`echo --once` exits after receiving one message. `hz` displays the rate at which its subscriber receives messages. Press **Ctrl+C** to stop it.

**Measured receive rate: approximately 400 Hz.** This was measured on the robot with `ros2 topic hz /odom`. It is the receive rate for the entire `/odom` topic, not the publish rate of any individual publisher.

## 2. Interpret pose and velocity

| Field | Meaning |
| --- | --- |
| `header.stamp` | Message timestamp, used to align odometry with other sensor data. |
| `header.frame_id` | Reference frame for the pose, commonly `odom`. |
| `child_frame_id` | Frame in which velocity is expressed, commonly `base_link`. |
| `pose.pose.position` | Robot position in the reference frame, in meters. |
| `pose.pose.orientation` | Robot orientation in the reference frame, represented as a quaternion `(x, y, z, w)`. The `z` component is not the yaw angle. |
| `twist.twist.linear` / `twist.twist.angular` | Linear velocity (m/s) and angular velocity (rad/s), expressed in `child_frame_id`. |
| `pose.covariance` / `twist.covariance` | Covariance of the pose and velocity estimates. Before using these estimates for sensor fusion, check how the publisher populates these fields. |

To display only the position:

```bash
ros2 topic echo /odom --field pose.pose.position
```

## 3. Check coordinate frames and TF

The `/odom` topic and the `odom` frame are separate. Receiving odometry messages does not mean that the corresponding TF transform is available. Replace `odom` and `base_link` below with the frames from the message's `header.frame_id` and `child_frame_id`, respectively. If a frame ID starts with `/`, omit that leading slash in the TF query.

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

To view the local trajectory in RViz2, set **Fixed Frame** to the message's `header.frame_id`, add an **Odometry** display, and set its **Topic** to `/odom`.

The `odom` frame provides a continuous local motion reference over short periods, but it drifts over time. Do not treat a pose in `odom` as a global pose in `map`. When connecting odometry to a navigation stack, check that both the topic and the TF transforms match the navigation configuration. Do not substitute a static transform for the `odom → base_link` transform, which changes as the robot moves.

## 4. Subscribe from a Python node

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
