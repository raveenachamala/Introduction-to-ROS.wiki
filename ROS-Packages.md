#ROS packages
Software in ROS is organized in packages. A package might contain ROS nodes, a ROS-independent library, a dataset, configuration files, a third-party piece of software, or anything else that logically constitutes a useful module. The goal of these packages it to provide this useful functionality in an easy-to-consume manner so that software can be easily reused. In general, ROS packages follow a "Goldilocks" principle: enough functionality to be useful, but not too much that the package is heavyweight and difficult to use from other software. 
Packages are easy to create by hand or with tools like catkin_create_pkg. A ROS package is simply a directory descended from ROS_PACKAGE_PATH (see ROS Environment Variables) that has a package.xml file in it. Packages are the most atomic unit of build and the unit of release. This means that a package is the smallest individual thing you can build in ROS and it is the way software is bundled for release (meaning, for example, there is one debian package for each ROS package), respectively. 
We can discuss the use of each folder as follows:


•**config:** All configuration files that are used in this ROS package are kept in this folder. This folder is created by the user and is a common practice to name the folder config to keep the configuration files in it.

•** include/package_name:** This folder consists of headers and libraries that we need to use inside the package.


• **scripts:** This folder keeps executable Python scripts. In the block diagram, we can see two example scripts.


•** src:** This folder stores the C++ source codes. We can see two examples of the source code in the block diagram.


•** launch:** This folder keeps the launch files that are used to launch one or more ROS nodes.


•** msg:** This folder contains custom message definitions.


• **srv:** This folder contains the service definitions.


• **action:**This folder contains the action definition. We will see more about actionlib in the upcoming sections.


• **package.xml:** This is the package manifest file of this package.


• **CMakeLists.txt:** This is the CMake build file of this package. We need to know some commands to create, modify, and work with the ROS packages. Here are some of the commands used to work with ROS packages:


• ** catkin_create_pkg:** This command is used to create a new package


• **rospack:** This command is used to get information about the package in the file system


• **catkin_make:** This command is used to build the packages in the workspace


• **rosdep:** This command will install the system dependencies required for this package To work with packages, ROS provides a bash-like command called rosbash(http://wiki.ros.org/rosbash), which can be used to navigate and manipulate the ROS package. Here are some of the rosbash commands:


• **roscd:** This command is used to change the package folder. If we give the argument a package name, it will switch to that package folder.


• **roscp:** This command is used to copy a file from a package.


• **rosed:** This command is used to edit a file.


• **rosrun:** This command is used to run an executable inside a package.
