# 留形科技 odin1 空间记忆模组在 D1 上的控制指南
开源仓库: [Odin1_on_D1](https://github.com/DDTRobot/Odin_On_D1)

本项目基于留形科技开源项目[Odin-Nav-Stack](https://github.com/ManifoldTechLtd/Odin-Nav-Stack2.git)开发，主要面向本末科技 D1 机器人自主导航，集成 Odin 建图定位、全局路径规划、NeuPAN 局部避障、底盘控制及 Web 可视化控制台，整体系统架构图如下：

![odin1_on_d1](../_static/odin1_on_D1.jpg)

![odin1_on_d1](../_static/web.gif)
![odin1_on_d1](../_static/d1.gif)
![odin1_on_d1](../_static/d1h.gif)

## 仓库总体结构

```bash
Odin-Nav-Stack2/
├── ddt_ws/                         # ★ D1 机器人 ROS 2 工作区
├── ros2_ws/                        # 原工程 ROS 2 工作区
├── NeuPAN/                         # ★ 局部路径规划与动态避障算法
├── web_console/                    # ★ Web 可视化控制台
├── scripts/                        # ★ 启动、停止与辅助工具脚本
├── robots/                         # ★ 各机器人配置文件
├── customer_file/                  # 用户现场地图及点云数据（本地）
├── perception/                     # 感知模块
├── odin_rtk_fusion/                # Odin 与 RTK 融合定位（子模块）
├── sru/                            # 端到端无地图视觉导航
├── yolov5/                         # YOLOv5 目标检测（子模块）
├── docs/                           # 项目技术文档
├── figures/                        # 项目图片、演示 GIF
├── .pytest_cache/                  # Python 测试缓存
├── .git/                           # Git 版本管理
├── .gitignore                      # Git 忽略规则
├── .gitmodules                     # Git 子模块配置
├── .dockerignore                   # Docker 忽略规则
├── LICENSE                         # 开源许可证
├── README.md                       # D1 项目说明
└── README.zh-CN.md                 # 原工程中文说明
```
其中标记 ★ 的目录是当前 D1 项目开发的核心目录。

## D1 ROS 2 工作区（ddt_ws）
D1 实机导航的核心代码目录。
```bash 
ddt_ws/
├── src/                            # ROS 2 功能包源码
│   ├── ons2_bringup/               # 导航系统启动与参数配置
│   ├── nav_interfaces/             # 自定义消息、服务、动作接口
│   ├── odin_ros_driver/            # Odin 传感器驱动
│   ├── mission_manager/            # 导航任务管理
│   ├── map_planner/                # 全局路径规划
│   ├── sliding_map/                # 局部滑动地图与障碍物感知
│   ├── neupan_ros/                # NeuPAN ROS 2 封装
│   ├── d1_ros_control/             # D1 底盘控制
│   ├── pointcloud_saver/           # 点云数据保存
│   ├── atomic_move/                # 基础运动控制
│   ├── odin_vlm_terminal/          # 视觉语言模型交互
│   └── sru_nav/                    # SRU 无地图导航接口
├── docs/                           # D1 工作区技术文档
├── scripts/                        # 工作区辅助脚本
├── image/                          # 文档图片
├── setup.bash                      # 工作区环境加载
├── CHANGELOG.md                    # 更新日志
├── README.md                       # 工作区说明
└── .gitignore
```
核心功能包说明
| 功能包 | 主要功能 | 重要程度 |
|---|---|---|
| `ons2_bringup` | 系统启动、节点组织、参数加载 | ★★★★★ |
| `odin_ros_driver` | 获取位姿、点云、IMU 等传感器数据 | ★★★★★ |
| `mission_manager` | 航点管理、任务执行、任务状态管理 | ★★★★★ |
| `map_planner` | 二维栅格地图、全局路径规划与更新 | ★★★★★ |
| `sliding_map` | 局部障碍物地图、合成激光扫描 | ★★★★★ |
| `neupan_ros` | 局部路径规划、动态避障、速度生成 | ★★★★★ |
| `d1_ros_control` | 底盘通信、速度限制、安全门控 | ★★★★★ |
| `nav_interfaces` | 定义模块间通信接口 | ★★★★ |
| `pointcloud_saver` | 建图过程中保存点云 | ★★★★ |
| `atomic_move` | 基础运动指令执行 | ★★★ |
| `sru_nav` | 无地图端到端导航 | ★★★ |
| `odin_vlm_terminal` | 视觉语言模型及智能交互 | ★★ |



## NeuPAN 局部规划算法

```bash 
NeuPAN/
├── neupan/                         # NeuPAN 核心算法源码
├── example/                        # 算法运行示例
├── __init__.py
├── pyproject.toml                  # Python 项目及构建配置
├── requirements.txt                # Python 依赖
├── README.md                       # 算法使用说明
├── LICENSE
└── .gitignore
```
NeuPAN 相关代码分为三个部分：
| 路径 | 职责 |
|---|---|
| `NeuPAN/neupan/` | 核心规划与避障算法 |
| `ddt_ws/src/neupan_ros/` | ROS 2 数据接收、算法调用、控制指令发布 |
| `robots/d1/neupan/` | D1 机器人专用算法配置 |

如果需要修改避障效果、路径跟踪效果、局部规划行为，重点关注这三个目录。

## Web 可视化控制台
```bash 

web_console/
├── frontend/                       # Web 前端界面
├── server.py                       # Web 后端服务
├── core.py                         # 核心业务逻辑
├── hub.py                          # 数据分发与通信
├── ros2_adapter.py                 # ROS 2 通信适配
├── ros1_adapter.py                 # ROS 1 通信适配
├── mission.py                      # 导航任务管理
├── camera.py                       # 相机数据处理
├── intercom.py                     # 语音对讲
├── live_grid.py                    # 实时栅格地图
├── map_catalog.py                  # 地图列表管理
├── map_editor.py                   # 二维栅格地图编辑
├── pcd_worker.py                   # PCD 点云处理
├── pcd_workflow.py                 # 点云地图转换工作流
├── recorder.py                     # 数据录制
├── odin_launch.py                  # Odin 启动管理
├── odin_legacy.py                  # Odin 旧版兼容
├── odin_pair.py                    # Odin 配对
├── pair_capture.py                 # 配对采集
├── __init__.py
└── ...
```
主要功能包括：
- 实时地图显示
- 机器人位姿显示
- 全局路径与路径跟踪可视化
- 多航点任务下发与取消
- 手动控制与人工接管
- 二维栅格地图编辑
- PCD 转 PGM 地图处理
- 相机画面显示
- 数据录包

## 启动与工具脚本
```bash
scripts/
├── ons2_d1.sh                      # ★ D1 导航启动
├── ons2_d1_web.sh                  # ★ D1 Web 控制台启动
├── ons2_d1_stop.sh                 # ★ D1 导航停止

```

## 机器人配置目录
```bash
robots/
├── d1/                             #  D1
│   ├── robot.yaml                  # 机器人配置参数
│   ├── neupan/                     # NeuPAN 专用配置
│   └── README.md                   # D1 实机使用手册
├── d1h/                            # D1 双轮足模式 机器人
```

## 用户地图
```bash
customer_file/
├── d1_site.bin                     # Odin 定位地图
├── d1_site_new.bin                 # 新版 Odin 定位地图
└── d1_site_new.pcd                 # 现场三维点云地图
```
常见地图文件的区别
| 文件格式 | 用途 |
|---|---|
| `.bin` | Odin 重定位地图 |
| `.pcd` | 三维点云数据 |
| `.pgm` | 二维占据栅格地图 |
| `.yaml` | 地图分辨率、原点及占据阈值等信息 |

## 二次开发快速定位

| 开发需求 | 对应文件或目录 |
|---|---|
| 修改导航启动流程 | `scripts/ons2_d1.sh` |
| 修改 ROS 2 节点启动配置 | `ddt_ws/src/ons2_bringup/` |
| 修改全局路径规划 | `ddt_ws/src/map_planner/` |
| 修改局部规划算法 | `NeuPAN/neupan/` |
| 修改局部规划 ROS 接口 | `ddt_ws/src/neupan_ros/` |
| 修改避障参数 | `robots/d1/neupan/` |
| 修改局部障碍物感知 | `ddt_ws/src/sliding_map/` |
| 修改航点任务逻辑 | `ddt_ws/src/mission_manager/` |
| 修改底盘速度及安全控制 | `ddt_ws/src/d1_ros_control/` |
| 修改机器人配置 | `robots/d1/robot.yaml` |
| 修改 Web 前端 | `web_console/frontend/` |
| 修改 Web 后端 | `web_console/server.py` |
| 修改 Web 与 ROS 2 通信 | `web_console/ros2_adapter.py` |
| 修改地图编辑功能 | `web_console/map_editor.py` |
| 修改点云转地图功能 | `web_console/pcd_workflow.py` |
| 修改地图处理工具 | `scripts/map_processing/` |
| 修改自定义通信协议 | `ddt_ws/src/nav_interfaces/` |
| 修改无地图导航算法 | `sru/src/` |


总结：当前 D1 项目最核心的是五个目录：ddt_ws/、NeuPAN/、web_console/、scripts/、robots/d1/，分别负责导航系统、规划算法、人机交互、系统启停和机器人参数配置。