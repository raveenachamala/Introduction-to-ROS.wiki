The roscore can be launched using the roscore executable:
 
roscore

It will also automatically be launched part of any roslaunch process if roslaunch detects that it is not running. 
You can also specify a port to run the master on: 

roscore -p 1234

NOTE: if you use the port switch, you will probably have to pass in this switch to any separate roslaunch files you launch as well. In addition, do not forget to change the environment variable ROS_MASTER_URI before, e.g.

$export ROS_MASTER_URI=http://YourPC:1234/
$roscore -p 1234
roscore.xml

