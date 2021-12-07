= Setting up tf for navigation/mapping

The navigation stack uses tf to determine the robot's location in the world and relate sensor data to a static map - [Publishing Odomatry Information Over ROS](http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom).  Similarly the Required tf Transforms for the [gmapping](http://wiki.ros.org/gmapping?distro=noetic) application require a tranform from the base_link -> odom.

The current example `roslaunch mrc_examples marina_1x.launch` only has the following tf tree:

[[images/tf_tree_before.png]]
