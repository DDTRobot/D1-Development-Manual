# Using the Manifold Tech Odin1 spatial memory module on D1

The [Odin1 on D1 project](https://github.com/DDTRobot/Odin_On_D1) adds autonomous navigation to the D1 robot. It builds on Manifold Tech’s [Odin-Nav-Stack](https://github.com/ManifoldTechLtd/Odin-Nav-Stack2.git) and combines Odin mapping and localization, global path planning, NeuPAN local obstacle avoidance, chassis control, and a web console.

![D1 navigation system architecture](../_static/odin1_on_D1.jpg)

![Web console demonstration](../_static/web.gif)
![D1 navigation demonstration](../_static/d1.gif)
![D1H navigation demonstration](../_static/d1h.gif)

## Repository layout

The five directories marked ★ are the starting points for D1 development.

```text
Odin-Nav-Stack2/
├── ddt_ws/                         # ★ D1 ROS 2 workspace
├── ros2_ws/                        # Upstream ROS 2 workspace
├── NeuPAN/                         # ★ Local planning and dynamic obstacle avoidance
├── web_console/                    # ★ Web console
├── scripts/                        # ★ Startup, shutdown, and utility scripts
├── robots/                         # ★ Robot-specific configurations
├── customer_file/                  # Local site maps and point clouds
├── perception/                     # Perception modules
├── odin_rtk_fusion/                # Combined Odin and RTK localization (submodule)
├── sru/                            # End-to-end mapless visual navigation
├── yolov5/                         # YOLOv5 object detection (submodule)
├── docs/                           # Technical documentation
├── figures/                        # Images and demo GIFs
├── .pytest_cache/                  # Python test cache
├── .git/                           # Git metadata
├── .gitignore                      # Git ignore rules
├── .gitmodules                     # Git submodule configuration
├── .dockerignore                   # Docker ignore rules
├── LICENSE                         # Open-source license
├── README.md                       # D1 project overview
└── README.zh-CN.md                 # Upstream README in Chinese
```

## D1 ROS 2 workspace (`ddt_ws`)

This workspace contains the navigation software that runs on the physical D1.

```text
ddt_ws/
├── src/                            # ROS 2 package sources
│   ├── ons2_bringup/               # Launch files and parameters
│   ├── nav_interfaces/             # Custom messages, services, and actions
│   ├── odin_ros_driver/            # Odin sensor driver
│   ├── mission_manager/            # Navigation missions
│   ├── map_planner/                # Global path planning
│   ├── sliding_map/                # Sliding local map and obstacle detection
│   ├── neupan_ros/                 # ROS 2 wrapper for NeuPAN
│   ├── d1_ros_control/             # D1 chassis control
│   ├── pointcloud_saver/           # Point cloud storage
│   ├── atomic_move/                # Basic motion control
│   ├── odin_vlm_terminal/          # Vision-language model interaction
│   └── sru_nav/                    # SRU mapless navigation interface
├── docs/                           # D1 workspace documentation
├── scripts/                        # Workspace utilities
├── image/                          # Documentation images
├── setup.bash                      # Workspace environment setup
├── CHANGELOG.md                    # Release history
├── README.md                       # Workspace overview
└── .gitignore
```

| Package | Responsibilities | Importance |
|---|---|---|
| `ons2_bringup` | Start the system, launch nodes, and load parameters | ★★★★★ |
| `odin_ros_driver` | Read pose, point cloud, and IMU data | ★★★★★ |
| `mission_manager` | Manage waypoints, execute missions, and track mission status | ★★★★★ |
| `map_planner` | Manage the 2D grid map and plan and update global paths | ★★★★★ |
| `sliding_map` | Build a local obstacle map and generate synthetic laser scans | ★★★★★ |
| `neupan_ros` | Plan local paths, avoid moving obstacles, and generate velocity commands | ★★★★★ |
| `d1_ros_control` | Communicate with the chassis and enforce speed limits and safety checks | ★★★★★ |
| `nav_interfaces` | Define communication interfaces between modules | ★★★★ |
| `pointcloud_saver` | Save point clouds during mapping | ★★★★ |
| `atomic_move` | Execute basic motion commands | ★★★ |
| `sru_nav` | Provide end-to-end mapless navigation | ★★★ |
| `odin_vlm_terminal` | Handle interaction with a vision-language model | ★★ |

## NeuPAN local planner

```text
NeuPAN/
├── neupan/                         # Core NeuPAN algorithms
├── example/                        # Usage examples
├── __init__.py
├── pyproject.toml                  # Python project and build settings
├── requirements.txt                # Python dependencies
├── README.md                       # Usage instructions
├── LICENSE
└── .gitignore
```

To change obstacle avoidance, path tracking, or local planning behavior, start with these three directories:

| Path | Responsibility |
|---|---|
| `NeuPAN/neupan/` | Implements planning and obstacle avoidance algorithms |
| `ddt_ws/src/neupan_ros/` | Receives ROS 2 data, runs the planner, and publishes control commands |
| `robots/d1/neupan/` | Stores D1-specific planner settings |

## Web console

```text
web_console/
├── frontend/                       # Web interface
├── server.py                       # Backend service
├── core.py                         # Core application logic
├── hub.py                          # Data distribution and communication
├── ros2_adapter.py                 # ROS 2 adapter
├── ros1_adapter.py                 # ROS 1 adapter
├── mission.py                      # Navigation mission management
├── camera.py                       # Camera data processing
├── intercom.py                     # Two-way audio
├── live_grid.py                    # Live grid map
├── map_catalog.py                  # Map catalog management
├── map_editor.py                   # 2D grid map editor
├── pcd_worker.py                   # PCD point cloud processing
├── pcd_workflow.py                 # Point cloud to map conversion
├── recorder.py                     # Data recording
├── odin_launch.py                  # Odin startup management
├── odin_legacy.py                  # Compatibility with older Odin versions
├── odin_pair.py                    # Odin pairing
├── pair_capture.py                 # Data capture during pairing
├── __init__.py
└── ...
```

Use the console to:

- View the live map, robot pose, and camera feed.
- Compare the planned global path with the robot’s actual trajectory.
- Send or cancel multi-waypoint missions.
- Take over from autonomous navigation and drive the robot manually.
- Edit 2D grid maps and convert PCD point clouds to PGM maps.
- Record data to bag files.

## Startup and utility scripts

```text
scripts/
├── ons2_d1.sh                      # Start D1 navigation
├── ons2_d1_web.sh                  # Start the D1 web console
└── ons2_d1_stop.sh                 # Stop D1 navigation
```

## Robot configuration

```text
robots/
├── d1/                             # D1
│   ├── robot.yaml                  # Robot parameters
│   ├── neupan/                     # NeuPAN settings
│   └── README.md                   # Instructions for the physical D1
└── d1h/                            # D1 in two-wheeled biped mode
```

## Site maps

```text
customer_file/
├── d1_site.bin                     # Odin localization map
├── d1_site_new.bin                 # Updated Odin localization map
└── d1_site_new.pcd                 # 3D point cloud of the site
```

| Format | Contents |
|---|---|
| `.bin` | Map for Odin relocalization |
| `.pcd` | 3D point cloud data |
| `.pgm` | 2D occupancy grid map |
| `.yaml` | Map metadata, including resolution, origin, and occupancy thresholds |

## Where to make changes

| Task | File or directory |
|---|---|
| Change the navigation startup sequence | `scripts/ons2_d1.sh` |
| Configure ROS 2 node launches | `ddt_ws/src/ons2_bringup/` |
| Change global path planning | `ddt_ws/src/map_planner/` |
| Modify the local planning algorithm | `NeuPAN/neupan/` |
| Update the local planner’s ROS interface | `ddt_ws/src/neupan_ros/` |
| Tune obstacle avoidance | `robots/d1/neupan/` |
| Change local obstacle detection | `ddt_ws/src/sliding_map/` |
| Modify waypoint mission logic | `ddt_ws/src/mission_manager/` |
| Adjust chassis speed and safety controls | `ddt_ws/src/d1_ros_control/` |
| Set robot parameters | `robots/d1/robot.yaml` |
| Update the web frontend | `web_console/frontend/` |
| Modify the web backend | `web_console/server.py` |
| Change how the console communicates with ROS 2 | `web_console/ros2_adapter.py` |
| Modify the map editor | `web_console/map_editor.py` |
| Change point cloud to map conversion | `web_console/pcd_workflow.py` |
| Update map processing tools | `scripts/map_processing/` |
| Modify custom communication interfaces | `ddt_ws/src/nav_interfaces/` |
| Change the mapless navigation algorithm | `sru/src/` |
