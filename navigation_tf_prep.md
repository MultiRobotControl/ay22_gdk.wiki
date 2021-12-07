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
3. View the tf tree: `roslaunch rqt_tf_tree rqt_tf_tree` which should look like...

[[images/tf_tree_after.png]] 







## Odometry ROS Publisher - from P3D plugin

The odometry information is published on the topic `cora1/cora/sensors/p3d`, e.g.,

```
header: 
  seq: 27239
  stamp: 
    secs: 2724
    nsecs: 267000000
  frame_id: "world"
child_frame_id: "cora1/cora/base_link"
pose: 
  pose: 
    position: 
      x: 12.009841994703203
      y: -492.35231060070976
      z: -0.6101337731977841
    orientation: 
      x: 0.0008507053644301259
      y: 0.0008830535649800959
      z: -0.0015704376730875536
      w: 0.9999980151191797
  covariance: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
twist: 
  twist: 
    linear: 
      x: 0.00083848006203786
      y: -0.053018592840846486
      z: -0.065387359493584
    angular: 
      x: -0.011584687720670499
      y: 0.008589453631125484
      z: 2.4655403197562875e-06
  covariance: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
```



git clone git@github.com:tu-darmstadt-ros-pkg/hector_localization.git
