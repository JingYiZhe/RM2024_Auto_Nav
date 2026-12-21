# RM2024_Auto_Nav

RoboMaster 2024 机甲大师超级对抗赛地面全向/麦轮机器人 **ROS 1 自主导航功能包工作空间**（Catkin / C++）。

系统集成了思岚 **Slamware** 激光雷达建图与驱动、**FDILink AHRS** IMU、**ICP `scan_to_map` + `robot_localization`** 融合定位、**`move_base`（`GlobalPlanner`）** 全局路径规划、自研 **50 Hz `pid_position_follow`** 局部轨迹跟踪控制器以及 **STM32 串口底盘通信**。

---

## 系统架构

```text
Slamware 激光雷达 (192.168.11.1) ──▶ laser_filters ──┐
                                                     ├──▶ scan_to_map (ICP) + robot_localization (EKF)
FDILink AHRS IMU (/dev/ttyUSB0)  ────────────────────┘                       │
                                                                             ▼
map_server (RMUC 静态地图) ──▶ move_base (GlobalPlanner) ──▶ /move_base/GlobalPlanner/plan
                                                                             │
                                                                             ▼
                                                           auto_nav / pid_position_follow (50 Hz)
                                                                             │ /cmd_vel
                                                                             ▼
                                                       rm2023_jyz_auto / send_data ──▶ STM32 串口底盘
```

---

## 功能包说明（`src/`）

| 功能包 | 作用与核心内容 |
| :--- | :--- |
| **`auto_nav`** | 核心导航与控制包：包含 `pid_position_follow`（50 Hz 局部路径跟踪、三次样条插值 `cubic_spline`、前视裁剪与 `/game_state` 状态门控）、`move_base` 导航配置（`config/point_pid_params/`）、AMCL 配置、RMUC 赛场地图（`map/rmuc_map_draw.yaml`、`map/nav.yaml`）与 RViz 配置 |
| **`scan_to_map`** | 基于 2D 激光 ICP 的 `scan_to_map_location_node` 定位节点，结合 `robot_localization` 做 EKF 位姿融合（`param/icp_params.yaml`、`param/robot_localization.yaml`） |
| **`slamware_ros_sdk`** / **`slamware_sdk`** | 思岚 Slamware 设备 ROS 驱动、地图保存（`save_node.launch` / `save.launch`）与集成导航启动入口（`slamware_ros_sdk_intergated_with_teb.launch`） |
| **`fdilink_ahrs`** | 轮趣 / FDILink AHRS 惯导串口驱动（`ahrs_data.launch`、`tf.launch`） |
| **`rm2023_jyz_auto`** | 上下位机串口通信桥接（`send.cpp` / `recive.cpp`，`send_data` 节点将底盘速度 `x_speed / y_speed` 下发至 STM32 电控，并接收裁判系统/电控状态） |
| **`roborts_msgs`** | RoboMaster 裁判系统与机器人状态消息定义 |

---

## 环境依赖

- **系统与 ROS**：Ubuntu 18.04 / 20.04 + ROS 1（Melodic / Noetic）
- **常用 ROS 功能包**：
  ```bash
  sudo apt-get install ros-$ROS_DISTRO-navigation \
                       ros-$ROS_DISTRO-teb-local-planner \
                       ros-$ROS_DISTRO-robot-localization \
                       ros-$ROS_DISTRO-laser-filters \
                       ros-$ROS_DISTRO-map-server \
                       ros-$ROS_DISTRO-amcl
  ```

---

## 编译与运行

### 1. 编译工作空间
```bash
git clone https://github.com/JingYiZhe/RM2024_Auto_Nav.git
cd RM2024_Auto_Nav
catkin_make
source devel/setup.bash
```

### 2. 串口权限配置
```bash
sudo chmod 777 /dev/ttyUSB0
```

### 3. 一键启动集成导航（Slamware + IMU + ICP 定位 + GlobalPlanner + PID 跟踪 + RViz）
```bash
source devel/setup.bash
roslaunch slamware_ros_sdk slamware_ros_sdk_intergated_with_teb.launch ip_address:=192.168.11.1
```

### 4. 启动串口底盘通信节点（下发速度至 STM32）
```bash
source devel/setup.bash
rosrun rm2023_jyz_auto send_data
```

### 5. 其他常用独立启动项
```bash
# 仅启动 IMU 驱动
roslaunch fdilink_ahrs ahrs_data.launch

# 仅启动规划 + 定位 + PID 跟踪（离线/自定义底盘调试）
roslaunch auto_nav navi_simple_meca_car_pid.launch

# 保存 Slamware 地图
roslaunch slamware_ros_sdk save_node.launch
roslaunch slamware_ros_sdk save.launch

# 调试 TF 树与节点通信图
rosrun rqt_tf_tree rqt_tf_tree
rosrun rqt_graph rqt_graph
```

---

## 核心参数速查（`pid_position_follow`）

位于 `src/auto_nav/launch/pid_follow_planner.launch`：

| 参数 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `global_frame` | `map` | 全局定位坐标系 |
| `plan_frequency` | `50` Hz | PID 轨迹跟踪控制频率 |
| `max_x_speed` / `max_y_speed` | `2.0` m/s | 全向底盘 X/Y 最大线速度 |
| `goal_dist_tolerance` | `0.25` m | 到达目标点判定半径 |
| `prune_ahead_distance` | `0.6` m | 全局路径前视跟踪裁剪距离 |
| `p_value` / `i_value` / `d_value` | `1.5` / `1.0` / `1.0` | 位置跟踪 PID 增益 |

> **提示**：`pid_position_follow` 默认订阅 `/game_state`（当 `game_state == 4` 且服务 `/pid_planner_status` 处于 `planner_state == 2` 时启用跟踪输出），离线调试时需注意发布对应状态或调用该服务。
