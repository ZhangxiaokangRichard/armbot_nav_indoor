# Armbot 机器人导航系统部署指南

本文档整合了 `armbot_nav` 和 `rrt_exploration` 两个功能包的说明，涵盖从环境配置到自主探索的完整部署流程。

---

## 目录

1. [系统要求](#1-系统要求)
2. [环境准备](#2-环境准备)
3. [Gazebo 在线模型库更新](#3-gazebo-在线模型库更新)
4. [工作空间克隆与编译](#4-工作空间克隆与编译)
5. [手动遥控建图](#5-手动遥控建图)
6. [离线地图导航](#6-离线地图导航)
7. [在线导航与自主探索（RRT）](#7-在线导航与自主探索rrt)
8. [RRT 探索节点说明](#8-rrt-探索节点说明)
9. [常见问题排查](#9-常见问题排查)

---

## 1. 系统要求

- **操作系统**：Ubuntu 20.04 LTS
- **ROS 版本**：ROS Noetic Ninjemys
- **Python**：3.8（ROS Noetic 默认）
- **Gazebo**：11.x（随 ROS Noetic 安装）

---

## 2. 环境准备

### 2.1 安装 ROS Noetic

参考官方文档：http://wiki.ros.org/noetic/Installation/Ubuntu

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu focal main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt install curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update
sudo apt install ros-noetic-desktop-full
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 2.2 安装功能包依赖

```bash
# SLAM 建图
sudo apt install ros-noetic-gmapping

# ROS 控制器
sudo apt install ros-noetic-ros-control ros-noetic-ros-controllers

# 导航栈
sudo apt install ros-noetic-navigation

# 机器人定位
sudo apt install ros-noetic-robot-localization

# Catkin 构建工具
sudo apt install python3-catkin-tools

# Python 依赖（rrt_exploration 所需）
sudo apt install python3-opencv python3-numpy python3-sklearn
```

---

## 3. Gazebo 在线模型库更新

Gazebo 在仿真时需要从网络下载模型（如地面、障碍物、建筑物等）。国内网络访问 Gazebo 官方模型库（`https://models.gazebosim.org`）可能较慢或失败，建议提前手动下载。

### 3.1 自动下载所有模型（推荐）

```bash
# 安装 git（如未安装）
sudo apt install git

# 克隆官方模型库到本地缓存目录
mkdir -p ~/.gazebo/models
git clone https://github.com/osrf/gazebo_models ~/.gazebo/models_repo
cp -r ~/.gazebo/models_repo/* ~/.gazebo/models/
echo "Gazebo 模型库下载完成，共 $(ls ~/.gazebo/models | wc -l) 个模型"
```

### 3.2 验证模型库

```bash
ls ~/.gazebo/models | head -20
```

常见必要模型：`ground_plane`、`sun`、`aws_robomaker_bookstore_world` 等。

### 3.3 修改 Gazebo 模型搜索路径（可选）

如需使用自定义模型路径，在 `~/.bashrc` 中添加：

```bash
export GAZEBO_MODEL_PATH=~/.gazebo/models:$GAZEBO_MODEL_PATH
```

然后执行 `source ~/.bashrc` 生效。

### 3.4 更新 Gazebo 本身

```bash
sudo apt update
sudo apt upgrade ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-plugins
```

---

## 4. 工作空间克隆与编译

### 4.1 克隆仓库

本仓库已包含 `armbot_nav` 和 `rrt_exploration` 两个功能包，无需单独安装 `rrt_exploration`。

```bash
# 创建并进入工作空间
mkdir -p ~/armbot_ws/src
cd ~/armbot_ws/src

# 克隆本仓库（包含 armbot_nav_indoor 和 rrt_exploration）
git clone https://github.com/ZhangxiaokangRichard/armbot_nav_indoor.git

# 进入工作空间根目录
cd ~/armbot_ws
```

### 4.2 安装 rosdep 依赖

```bash
sudo rosdep init    # 若已初始化可跳过
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

### 4.3 编译工作空间

```bash
cd ~/armbot_ws
catkin build
```

> 若提示 `catkin: command not found`，先执行 `sudo apt install python3-catkin-tools`

### 4.4 加载环境

```bash
source ~/armbot_ws/devel/setup.bash

# 建议写入 ~/.bashrc 永久生效
echo "source ~/armbot_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 5. 手动遥控建图

通过人工遥控机器人在 Gazebo 环境中移动，利用 `gmapping` 实时生成地图。

### 步骤 1：启动 Gazebo 仿真

```bash
roslaunch armbot_nav armbot_gazebo.launch
```

此命令将：
- 启动 Gazebo 仿真器并加载机器人模型
- 启用差速驱动插件，发布 `odom -> base_link` 的里程计变换
- 启动 `joint_state_publisher` 和 `robot_state_publisher`，维护完整 TF 树
- 打开 RViz 可视化窗口（全局坐标系设为 `map`）

### 步骤 2：启动 SLAM 建图

```bash
roslaunch armbot_nav armbot_gmapping.launch
```

此命令启动 `gmapping` SLAM 节点，发布 `map -> odom` 变换，使 TF 树完整连通，RViz 中地图可视化开始更新。

### 步骤 3：遥控机器人

```bash
rosrun armbot_nav armbot_nav_teleop.py
```

按照终端提示操作键盘控制机器人移动。在机器人移动过程中，地图会在 RViz 中实时更新。

### 步骤 4：保存地图

建图完成后，执行以下命令保存地图：

```bash
rosrun map_server map_saver -f ~/armbot_ws/src/armbot_nav_indoor/maps/my_map
```

---

## 6. 离线地图导航

使用已保存的地图文件，通过 AMCL 进行自主定位和路径规划导航。

### 步骤 1：启动 Gazebo

```bash
roslaunch armbot_nav armbot_gazebo.launch
```

### 步骤 2：启动离线导航

```bash
roslaunch armbot_nav armbot_offline_nav.launch
```

此命令启动：
- `map_server`：发布离线地图
- `amcl`：调整 `map -> odom` 变换，在地图中定位机器人
- `move_base`：初始化全局与局部代价地图，执行路径规划

### 步骤 3：发送导航目标

在 RViz 中点击 **2D Nav Goal** 按钮，然后在地图上单击目标位置。机器人将自动规划路径并移动至目标点。

---

## 7. 在线导航与自主探索（RRT）

利用 RRT（快速扩展随机树）算法，机器人在未知环境中自主探索，同步完成建图与导航，无需人工遥控。

`rrt_exploration` 功能包已集成在本工作空间，编译后可直接使用。

### 步骤 1：启动 Gazebo

```bash
roslaunch armbot_nav armbot_gazebo.launch
```

### 步骤 2：启动在线导航

```bash
roslaunch armbot_nav armbot_online_nav.launch
```

此命令启动 `gmapping` 和 `move_base`，建立完整 TF 树，初始化代价地图。

### 步骤 3：启动 RRT 探索

```bash
roslaunch armbot_nav rrt_explore.launch
```

### 步骤 4：在 RViz 中初始化探索区域

启动后需在 RViz 中按顺序发布 **5 个点** 来定义探索区域：

1. 点击 RViz 工具栏中的 **Publish Point** 按钮
2. 依次点击地图上 **4 个角点**，围成待探索的矩形区域
3. 最后点击 **1 个起始点**，作为 RRT 树的生长起点

成功初始化后，机器人将开始自主探索未知区域，Gazebo 和 RViz 中均可实时观察到探索过程。

> 详细教程参考：http://wiki.ros.org/rrt_exploration/Tutorials/singleRobot

---

## 8. RRT 探索节点说明

`rrt_exploration` 包含 5 个节点，协同完成探索任务：

### 8.1 global_rrt_frontier_detector（全局前沿点检测器）

通过 RRT 算法在全局地图中检测前沿点（未探索区域的边界），整个机器人团队只需一个实例。

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `~map_topic` | `/robot_1/map` | 订阅的地图话题 |
| `~eta` | `0.5` | RRT 增长步长（米），影响检测速度与精度 |

**订阅话题**：地图话题、`clicked_point`（RViz 中发布的 5 个初始化点）  
**发布话题**：`detected_points`（检测到的前沿点）、`~shapes`（RViz 可视化）

### 8.2 local_rrt_frontier_detector（局部前沿点检测器）

每次检测到前沿点后重置 RRT 树，专注于机器人附近的快速探索。多机器人配置中每台机器人运行一个实例。

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `~robot_frame` | `/robot_1/base_link` | 机器人坐标系，用于确定树的起始位置 |
| `~map_topic` | `/robot_1/map` | 订阅的地图话题 |
| `~eta` | `0.5` | RRT 局部增长步长（米） |

### 8.3 frontier_opencv_detector（OpenCV 前沿点检测器）

基于 OpenCV 图像处理的前沿点检测器，不依赖 RRT，可与 RRT 检测器配合使用以提升检测速度。整个系统只需一个实例。

### 8.4 filter（过滤节点）

接收所有检测器的前沿点，过滤无效点（已探索区域的旧点、代价地图中障碍物内的点、重复点），将有效点传递给分配节点。

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `~map_topic` | `/robot_1/map` | 地图话题 |
| `~costmap_clearing_threshold` | `70.0` | 代价地图阈值，超过此值的点视为无效 |
| `~info_radius` | `1.0` | 信息增益计算半径（米） |
| `~n_robots` | `1.0` | 机器人数量 |
| `~rate` | `100` | 节点频率（Hz） |

**发布话题**：`frontiers`（前沿点可视化）、`centroids`（过滤后的点可视化）、`filtered_points`（传给分配节点的点数组）

### 8.5 assigner（分配节点）

接收过滤后的前沿点，根据信息增益和移动代价计算最优目标，通过 `move_base` 的 Actionlib 接口指派机器人前往探索。

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `~map_topic` | `/robot_1/map` | 地图话题（多机器人时为全局合并地图） |
| `~info_radius` | `1.0` | 信息增益计算半径（米） |
| `~info_multiplier` | `3.0` | 信息增益权重（相对于移动代价） |
| `~hysteresis_radius` | `3.0` | 滞后半径（米），避免频繁切换目标 |
| `~hysteresis_gain` | `2.0` | 滞后增益 |
| `~n_robots` | `1.0` | 机器人数量 |
| `~delay_after_assignement` | `0.5` | 每次分配后的延迟（秒） |

### 8.6 多机器人配置要点

- 所有机器人的 TF 坐标系和话题名称必须以机器人名称为前缀：`/robot_1/`、`/robot_2/` ...
- 多机器人情形需要 [multirobot_map_merge](http://wiki.ros.org/multirobot_map_merge) 合并各机器人的局部地图
- 各机器人的 `ROS_MASTER_URI` 需指向同一 ROS Master

---

## 9. 常见问题排查

### Gazebo 启动时卡在模型加载

**原因**：无法访问 Gazebo 在线模型库。  
**解决**：参考第 3 节提前下载模型到 `~/.gazebo/models`。

### `catkin build` 报依赖缺失

```bash
# 重新安装所有依赖
rosdep install --from-paths src --ignore-src -r -y
```

### RViz 中没有激光扫描显示

确认 `armbot_gazebo.launch` 已正常启动，检查话题：

```bash
rostopic list | grep scan
rostopic hz /scan
```

### AMCL 定位漂移严重

在 RViz 中使用 **2D Pose Estimate** 手动给定初始位置，帮助 AMCL 收敛。

### RRT 探索不启动（5 个点发布后无响应）

- 确认 `gmapping` 和 `move_base` 已正常运行
- 检查点的发布顺序：先 4 个角点，最后 1 个起始点
- 检查话题连通性：

```bash
rostopic echo /detected_points
rostopic echo /filtered_points
```

### Python 脚本权限错误

```bash
chmod +x ~/armbot_ws/src/rrt_exploration/scripts/*.py
chmod +x ~/armbot_ws/src/armbot_nav_indoor/scripts/*.py
```

---

*本指南基于 `armbot_nav_indoor` 和 `rrt_exploration` 功能包整合编写。*  
*`rrt_exploration` 原作者：Hassan Umari，基于其硕士论文研究成果开发。*
