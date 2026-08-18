# Navigation Based on Nav2 and Livox MID-360 基于 Nav2 和 Livox MID-360 的机器人导航系统启动指南


### Terminal1: Initialize LiDAR drive
# Source 
source /opt/ros/humble/setup.bash
source ~/ws_livox/install/setup.bash

# Configure Network(for reference), connect to MID-360s
sudo ip addr add 192.168.1.50/24 dev eth0
sudo ip link set eth0 up

# Verify network configurations
ip addr show eth0

# Add route
sudo ip route add 192.168.1.0/24 via 192.168.1.3 dev eth0

# Ping to test connection
ping -c 3 192.168.1.3

# Active LiDAR dirve
source /opt/ros/humble/setup.bash
source ~/ws_livox/install/setup.bash
ros2 launch livox_ros_driver2 msg_MID360s_launch.py

###Terminal2: Active pointcloud to laserscan
ros2 run pointcloud_to_laserscan pointcloud_to_laserscan_node --ros-args -r cloud_in:=/livox/lidar -r scan:=/scan -p target_frame:=livox_frame -p min_height:=-0.01 -p max_height:=0.2

###Terminal3: Emable static tf transformation 
ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 base_footprint livox_frame &
ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 base_footprint base_link &
ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 map odom 


###Terminal4: Active map server
ros2 run nav2_map_server map_server --ros-args -p yaml_filename:=/home/sunrise/my_map.yaml #8.17

###Terminal5: Active Rviz
ros2 run rviz2 rviz2 -d /opt/ros/humble/share/nav2_bringup/rviz/nav2_default_view.rviz

# Active map server in another terminal
ros2 lifecycle set /map_server configure
ros2 lifecycle set /map_server activate

###Terminal6: Active Nav2
ros2 launch nav2_bringup bringup_launch.py \
  map:=/home/sunrise/my_map.yaml \
  params_file:=/home/sunrise/ws_livox/config/nav2_params.yaml \
  use_amcl:=True

###Terminal7: Active robot chasis
source ~/ws_livox/install/setup.bash
ros2 launch tarkbot_robot robot.launch.py

###Terminal8: Active amcl
ros2 lifecycle set /amcl configure
ros2 lifecycle set /amcl activate

########################################################################
#Some commands for verifying
# Check chasis drive
ros2 node list | grep tarkbot

#check tf tree
ros2 run tf2_ros tf2_monitor
ros2 run tf2_tools view_frames

########################################################################
Packages:
    ROS2 Humble
    Nav2 (Navigation2)
    livox_ros_driver2
    pointcloud_to_laserscan
    tf2_ros
    tarkbot_robot

########################################################################  
Files and locations:
Nav2 parameters:	~/ws_livox/config/nav2_params.yaml
Map file:	~/my_map.yaml
LiDAR launch file:	livox_ros_driver2/msg_MID360s_launch.py
Chasis launch file:	tarkbot_robot/robot.launch.py

########################################################################  
Other Notes:
Network Configuration: Ensure that 192.168.1.50 is on the same subnet as the Livox MID-360.
Map File: Make sure that ~/my_map.yaml and its corresponding .pgm file exist.
Source Environment: Each terminal needs to source both ROS2 and the workspace.
Node Activation: Some nodes need to be manually activated using the lifecycle command.








