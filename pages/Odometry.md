# 里程计使用说明

D1 实机的里程计话题为 `/odom`。里程计提供机器人估计的位姿和速度，可用于查看短程运动、记录轨迹或为导航提供局部运动参考。本章只读取数据，不发送运动指令。

## 1. 查看 `/odom`

按[快速开始](Quick_Start.md)登录机器人并加载 ROS 2 环境。

```bash
ros2 topic info /odom --verbose
ros2 topic echo /odom --once
ros2 topic hz /odom
```

先用 `info --verbose` 查看消息类型、发布节点和 QoS。下文按标准里程计消息 `nav_msgs/msg/Odometry` 说明；坐标系名称和接收频率以设备实际输出为准。

`echo --once` 收到一条消息后退出；`hz` 显示当前订阅端测得的接收频率，按 **Ctrl+C** 停止。

**频率：约 400 Hz。** 该数值由 `ros2 topic hz /odom` 在机器人本机测得，表示 `/odom` 整条话题的接收频率，不是单个发布端的发布频率。

## 2. 解读位姿和速度

| 字段 | 如何解读 |
| --- | --- |
| `header.stamp` | 消息时间戳，用于与其他传感器数据对齐。 |
| `header.frame_id` | 位姿使用的参考坐标系，常见为 `odom`。 |
| `child_frame_id` | 速度使用的坐标系，常见为 `base_link`。 |
| `pose.pose.position` | 机器人在参考坐标系中的位置，单位为米。 |
| `pose.pose.orientation` | 机器人在参考坐标系中的朝向，以四元数 `(x, y, z, w)` 表示；`z` 不是偏航角。 |
| `twist.twist.linear` / `twist.twist.angular` | 在 `child_frame_id` 中表达的线速度（m/s）和角速度（rad/s）。 |
| `pose.covariance` / `twist.covariance` | 位姿和速度估计的协方差。用于融合时，应确认发布端如何填写这些值。 |

例如，只查看位置：

```bash
ros2 topic echo /odom --field pose.pose.position
```

## 3. 检查坐标系和 TF

话题名 `/odom` 和坐标系 `odom` 是两回事。收到了里程计消息，不代表系统也发布了对应的 TF 变换。将下例中的 `odom` 和 `base_link` 分别替换为实际消息的 `header.frame_id` 和 `child_frame_id`：

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

在 RViz2 中查看局部轨迹时，可将 **Fixed Frame** 设为消息的 `header.frame_id`，添加 **Odometry** 显示，并将 **Topic** 设为 `/odom`。

`odom` 适合做短时间内连续的运动参考，但会随时间漂移；不能把它当成 `map` 下的全局位置。接入导航时，应分别确认里程计话题和 TF 是否满足导航配置；不要用固定的静态变换代替随机器人运动变化的 `odom → base_link`。

## 4. 在 Python 节点中订阅

将示例保存为 `read_odom.py`，在已加载 ROS 2 环境的终端中运行。示例只订阅并打印位置与速度，不控制机器人。订阅使用传感器数据 QoS（`BEST_EFFORT`），可接收 `BEST_EFFORT` 或 `RELIABLE` 发布端的数据。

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

若当前配置使用其他话题名（例如 `/robot1/odom`），可在运行时重映射：

```bash
python3 read_odom.py --ros-args -r /odom:=/robot1/odom
```

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 找不到 `/odom` | 先在机器人本机运行 `ros2 topic find nav_msgs/msg/Odometry`，查看里程计是否发布在其他话题上。如果其他 D1 话题也不可见，先检查 ROS 2 环境；如果只有里程计缺失，确认当前启动配置是否启用了里程计发布节点或控制器。 |
| 找到话题，但收不到数据 | 用 `ros2 topic info /odom --verbose` 确认有发布端，并核对 QoS。若发布端的可靠性为 `BEST_EFFORT`，可用 `ros2 topic echo /odom --qos-reliability best_effort --once` 验证。 |
| 能收到消息，但查不到 TF | 核对两个坐标系的实际名称，以及是否有节点负责发布两者之间的变换。 |
