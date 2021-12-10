# Page created to track steps of getting lidar to map harbor
## The following steps are as far as we've gotten on map creation

### The following steps use multiple terminal windows:
Using the config and launch files from kd/feature/map_creation_issue9
1. Run the simulation: `roslaunch mrc_examples marina_1x.launch`
2. Launch a message_to_tf node: `roslaunch ay22_gdk odom_to_tf.launch`
3. Launch keyboard teleop: `roslaunch ay22_gdk cora_keydrive.launch`
   Increase speed up to about 5-6 using `q`.
4. Launch rviz for gmapping: `roslaunch ay22_gdk cora_slam.launch`
   You should start to see returns from the harbor walls as you drive the USV near them.

### This is the rqt_tf_tree obtained
Using `rosrun rqt_tf_tree rqt_tf_tree`

![](https://github.com/MultiRobotControl/ay22_gdk/blob/kd/feature/map_creation_issue9/images/rqt_tree.png)

### This is the rqt_graph obtained
Using `rosrun rqt_graph rqt_graph`

![](https://github.com/MultiRobotControl/ay22_gdk/blob/kd/feature/map_creation_issue9/images/rosgraph.png)

### This is an image of rviz mapping
It appears that it's only getting periodic updates and it's only following the USV and not actually mapping the environment. 

![](https://github.com/MultiRobotControl/ay22_gdk/blob/kd/feature/map_creation_issue9/images/cora_rvis.png)
![](https://github.com/MultiRobotControl/ay22_gdk/blob/kd/feature/map_creation_issue9/images/cora_gazebo.png)