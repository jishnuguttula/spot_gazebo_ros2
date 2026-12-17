# spot_gazebo_ros2 — `petdog` branch (fork)

This is a fork of [justyx404/spot_gazebo_ros2](https://github.com/justyx404/spot_gazebo_ros2)
by Yixiang Gao. The `petdog` branch holds the changes I made while using
this simulation for **PetDog**, my servo-driven quadruped. The full project
(test scripts, sim-to-hardware tools, results) is in
[jishnuguttula/PetDog-ROS2-Quadruped-Simulation](https://github.com/jishnuguttula/PetDog-ROS2-Quadruped-Simulation).

Everything below the line is upstream's original README, unchanged.

### Changes on this branch

| File | Change |
|---|---|
| `champ/include/champ/leg_controller/phase_generator.h` | Added a stance-phase branch for negative leg-clock values (the diagonal legs). Before, part of the negative half-cycle had neither a stance nor a swing signal; after the fix the robot walked forward continuously in my tests. This is a fix to CHAMP's gait generator, not a new gait. |
| `spot_description/models/spot/model.sdf` | Mesh URIs changed from `package://spot_description/models/spot/meshes/…` to relative `meshes/…`, so the model can be spawned with `ros_gz_sim create -file`. |
| `spot_bringup/launch/spot.gazebo.launch.py` | `robot_description` gets the meshes as `package://` URIs again, so RViz can load them. The SDF file and the Gazebo spawn are unchanged. |
| `spot_description/hooks/*`, `spot_gazebo/hooks/*` | Also export `GZ_SIM_RESOURCE_PATH`, which Gazebo Sim 8 reads (upstream only set the Ignition-era `IGN_GAZEBO_RESOURCE_PATH`), so the worlds can find `package://spot_description/models/spot`. |
| `spot_gazebo/worlds/petdog_test.sdf` | New flat ground-plane test world (no robot included; spawn it, see below). |

### Tested setup

Ubuntu 24.04 · ROS 2 **Jazzy** · Gazebo Sim **8 (Harmonic)**, not the
Humble / Fortress setup described in upstream's README below.

Checked on this branch: `simple_tunnel` (default), `edgar_mine` and
`electrical_substation` load with the robot, `petdog_test` + spawn works,
joint states / odometry / LiDAR publish, `/cmd_vel` makes the robot walk,
and RViz loads the robot meshes. I did **not** test the SLAM, LiDAR
odometry, object detection or navigation parts of upstream's README.

### Quick start (Jazzy)

```bash
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build && source install/setup.bash

# Option A: flat test world, then spawn the robot (second terminal)
ros2 launch spot_bringup spot.gazebo.launch.py world_file:=petdog_test.sdf
ros2 run ros_gz_sim create -world petdog_test \
  -file $(ros2 pkg prefix spot_description)/share/spot_description/models/spot/model.sdf \
  -name spot -x 0 -y 0 -z 0.5

# Option B: an upstream world, which already includes the robot
ros2 launch spot_bringup spot.gazebo.launch.py        # simple_tunnel
```

Gazebo starts **paused**: press ▶ in the Gazebo window before odometry and
LiDAR publish. Drive with `/cmd_vel`, for example
`ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}}"`.

Changes on this branch are by Jishnu Guttula
([LinkedIn](https://www.linkedin.com/in/jishnu-guttula)), under the
repository's Apache-2.0 license; CHAMP files keep their BSD license.

---

# Spot Simulation in Gazebo

A ROS 2 Humble simulation package for the Boston Dynamics Spot robot using Ignition/Gazebo Sim (the successor to Gazebo Classic). This package provides:

- Full URDF/SDF robot description for simulation
- Integration with CHAMP quadruped controller
- Launch files for easy simulation setup
- Gazebo world configurations
- ROS 2/Gazebo bridge configuration for sensor and control interfaces

<div style="display: flex; gap: 10px;">
    <img src="assets/walking_rviz.gif" height="200">
    <img src="assets/simple_tunnel_nav.gif" height="200">
    <img src="assets/edgar_mine_nav.gif" height="200">
</div>

## ROS graph
![rosgraph](assets/rosgraph.png)

## Note
1. All mesh and material files are referenced using Fuel URLs from fuel.gazebosim.org for convenience.
2. Currently all body camera and depth sensors are not used. Thus they are disabled to save computations.

## Included packages

* `champ` - Core CHAMP quadruped controller integration package adapted for ROS 2 Humble and Spot
* `champ_base` - Base implementation of quadruped controller with gait generators and kinematics
* `champ_config` - Configuration package containing robot-specific parameters and settings for the CHAMP quadruped controller
* `champ_msgs` - Custom ROS 2 message definitions for quadruped control and state information
* `spot_bringup` - Launch files and configuration to start Spot simulation with all required nodes
* `spot_description` - URDF and SDF robot description files defining Spot's model for ROS 2 and Gazebo
* `spot_gazebo` - Ignition Gazebo simulation specific files including worlds and simulation plugins
    * [Simple Tunnel](https://app.gazebosim.org/OpenRobotics/fuel/worlds/Tunnel%20Simple%2002)
        
        <div style="display: flex; gap: 10px;">
            <img src="assets/simple_tunnel_1.png" height="200" width="400">
            <img src="assets/simple_tunnel_2.png" height="200" width="200">
        </div>

    * [Edgar Mine](https://app.gazebosim.org/OpenRobotics/fuel/models/Edgar%20Mine%20Virtual%20STIX)

        <div style="display: flex; gap: 10px;">
            <img src="assets/edgar_mine_2.png" height="200" width="400">
            <img src="assets/edgar_mine_1.png" height="200" width="200">
        </div>

## Install

### Requirements

- Ubuntu 22.04
- [ROS 2 humble](https://docs.ros.org/en/humble/Installation.html) 
- [Gazebo Fortress](https://gazebosim.org/docs/fortress/install/)

## Usage

1. Install dependencies
    ```bash
    cd ~/ros2_ws
    source /opt/ros/humble/setup.bash
    sudo rosdep init
    rosdep update
    rosdep install --from-paths src --ignore-src -r -i -y --rosdistro humble
    ```
2. Build the project
    ```bash
    colcon build --cmake-args -DBUILD_TESTING=ON
    ```
3. Source the workspace
    ```bash
    source ~/ros2_ws/install/setup.sh
    ```
4. Launch the simulation
    ```bash
    ros2 launch spot_bringup spot.gazebo.launch.py
    ```

## Tasks Demonstration

### SLAM
<div style="display: flex; gap: 10px;">
    <img src="assets/demo_MOLA_rviz.png" width="400">
</div>

### LiDAR Odometry
<div style="display: flex; gap: 10px;">
    <img src="assets/trajectory_comparison.png" width="400">
</div>

### Object Detection, Segmentation and Pose Estimation
<div style="display: flex; gap: 10px;">
    <img src="assets/yolo_thermal_1.png" height="200" width="200">
    <img src="assets/yolo_thermal_3.png" height="200" width="200">
    <img src="assets/yolo_thermal_2.png" height="200" width="200">
</div>

### Navigation
1. Start the gazebo siimulation
```
ros2 launch spot_bringup spot.gazebo.launch.py rviz:=false
```

2. Use `SLAM` to build a map
```
ros2 launch spot_navigation online_async_launch.py
```

3. Once the map is built and saved
```
ros2 launch spot_navigation localization_launch.py map:=simple_tunnel.yaml use_sim_time:=true rviz:=true
```
NOTE currently the quality of AMCL is really bad so better find something better to use

## TODO
1. Integrate a better controller like
    * https://github.com/ShuoYangRobotics/A1-QP-MPC-Controller
    * https://github.com/dfki-ric-underactuated-lab/dfki-quad
    * https://github.com/bostoncleek/quadruped_control


## Acknowledgement
* [champ](https://github.com/chvmp/champ/tree/ros2) ros2 branch.
* [spot_config](https://github.com/chvmp/robots/tree/master/configs/spot_config) with some modification.
* [spot_description](https://github.com/clearpathrobotics/spot_ros) for URDF.
