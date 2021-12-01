# Turtlebot3 gmapping in cloudsim

## Install Ubuntu packages

```
sudo apt update && sudo apt install -y \
    ros-noetic-turtlebot3 \
    ros-noetic-gmapping
```

## Make an independent workspace for the turtlebot work

```
mkdir -p ~/turtlebot_ws/src
cd turtlebot_ws/src/
git clone -b noetic-devel https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git
cd ~/turtlebot_ws
catkin_make
source devel/setup.bash
```

