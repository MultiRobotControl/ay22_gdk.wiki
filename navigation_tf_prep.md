# Setting up tf for navigation/mapping

## The Problem 

The navigation stack uses tf to determine the robot's location in the world and relate sensor data to a static map - [Publishing Odomatry Information Over ROS](http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom).  Similarly the Required tf Transforms for the [gmapping](http://wiki.ros.org/gmapping?distro=noetic) application require a tranform from the base_link -> odom.

The current example `roslaunch mrc_examples marina_1x.launch` only has the following tf tree:

[[images/tf_tree_before.png]]

To get the gmapping to work, we need to have a tf transform for the "odom" information.

## Solution

Because the P3D Gazebo plugin is publishing the odometry as a ROS message, we will use the [message_to_tf](http://wiki.ros.org/message_to_tf) node from the [hector_localization](http://wiki.ros.org/hector_localization?distro=noetic) package to create the tf transforms for the same odometry information.

### Setup

* Update your `mrc_examples` repository.  The name of of the base frame for the P3D navigation has changed from `map` to `world`.  This avoids a conflict with gmapping, which (we think) will generate a transform from `map`.  Unfortunately, for the P3D plugin, the frame name must be either `map` or `world` - we can't make it `odom`.
* Clone the [hector_localization](https://github.com/tu-darmstadt-ros-pkg/hector_localization) package into your catkin workspace.

Then build and re-source the setup.bash file.

### Demonstration

1. Run the simulation: `roslaunch mrc_examples marina_1x.launch`
2. Launch a message_to_tf node: `roslaunch ay22_gdk odom_to_tf.launch`
3. View the tf tree: `rosrun rqt_tf_tree rqt_tf_tree` which should look like...

[[images/tf_tree_after.png]] 

### Installing other Packages Required

1. In order for the code to work, other packages like `pointcloud_to_laserscan` is needed. 

```
sudo apt update
sudo apt install ros-noetic-pointcloud-to-laserscan
```

After the install, run:
```
rospack list | grep point cloud
```
to ensure that the package is installed.
