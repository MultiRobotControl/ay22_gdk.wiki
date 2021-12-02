# Turtlebot3 gmapping in cloudsim

This example is a modified version of the example described in the simulation and SLAM sections of the [Turtlebot3 eManual](https://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/)

## Install Ubuntu packages

```
sudo apt update && sudo apt install -y \
    ros-noetic-turtlebot3 \
    ros-noetic-gmapping
```

## Add the turtlebot3 simulation package to our work space (the path to your workspace will vary)

```
cd me4823_ws/src/
git clone -b noetic-devel https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git
cd ..
catkin_make
source devel/setup.bash
```

## Run the example
This will require a few terminal windows.

### Start the Gazebo simulation

```
source ~/me4823_ws/devel/setup.bash
export TURTLEBOT3_MODEL=burger
roslaunch turtlebot3_gazebo turtlebot3_world.launch
```

[[images/turtlebot_gazebo.png]]

### Keyboard teleoperation

```
source ~/me4823_ws/devel/setup.bash
export TURTLEBOT3_MODEL=burger
roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
```
### Gmapping node and RVIZ

```
source ~/me4823_ws/devel/setup.bash
export TURTLEBOT3_MODEL=burger
roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping
```

[[images/turtlebot_rviz.png]]


[[images/turtlebot_graph.png]]

[[images/turtlebot_tf_tree.png]]

## Make the map

* Using the keyboard teleoperation - drive the robot around the simulated environment, as illustrated in [this video](https://vimeo.com/652114964).
* Then save the map as an image file and an associated yaml parameter file with the command: `rosrun map_server map_saver -f ~/map`


