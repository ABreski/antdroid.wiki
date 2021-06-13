Advanced
Installing Antdroid package in other machine

You can install the Antdroid ROS package on your computer in order to develop new applications or simply to control your robot.
Installation
Install ROS on your system:

For Ubuntu: http://wiki.ros.org/indigo/Installation/Ubuntu Additional packages:

sudo apt-get install ros-indigo-rosserial-arduino
sudo apt-get install ros-indigo-rosserial
sudo apt-get install ros-indigo-cv-bridge
sudo apt-get install ros-indigo-joy
sudo apt-get install ros-indigo-joystick-drivers
sudo apt-get install ros-indigo-image-transport

####Activate ROS: Temporally: source /opt/ros/indigo/setup.bash

Permanent: Add source /opt/ros/indigo/setup.bash at the end of your ~/.bashrc file.

####Create "catkin_ws":

mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace

####Activate "catkin_ws": Temporally: source ~/catkin_ws/devel/setup.bash

Permanent: Add source ~/catkin_ws/devel/setup.bash at the end of your ~/.bashrc file.

####Installing Antdroid package: Clone repo:

git clone https://github.com/antdroid-hexapod/antdroid

Compile:

cd ~/catkin_ws
rosrun rosserial_arduino make_libraries.py .
catkin_make antdroid

##Scripts

###Keyboard script

####Writing the script Create a new folder to hold the scripts together.

$ mkdir -p ~/your/path/Scripts

Copy the code below in a new empty file and add .sh extension to it

New file

$ gedit keyboard_remote_control.sh

Code:

#!/bin/bash
export ROS_MASTER_URI=http://192.168.x.xxx:11311
export ROS_IP=`hostname -I`

rosrun antdroid_teleop antdroid_teleop_key 

You have to change the 192.168.x.xxx IP to the static IP you assigned to your Raspberry Pi.

`hostname -I` for Debian and derivated.
`hostname -i` for Arch.

####Execute Add execution privileges to the file

$ chmod 777 keyboard_remote_control.sh

And execute the script

$ ./keyboard_remote_control.sh

Now you should see a window with the keys you can press to control your hexapod. Enjoy!

###PS3 script

####Writing the script Create a new folder to hold the scripts together. (Only if you haven't done this step before).

$ mkdir -p ~/your/path/Scripts
$ cd ~/your/path/Scripts

Copy the code below in a new empty file and add .sh extension to it

New file:

$ gedit ps3_remote_control.sh

Code:

#!/bin/bash
export ROS_MASTER_URI=http://192.168.1.254:11311
export ROS_IP=`hostname -I`

roslaunch antdroid_teleop ps3_teleop.launch 

You have to change the 192.168.x.xxx IP to the static IP you assigned to your Raspberry Pi.

`hostname -I` for Debian and derivated.
`hostname -i` for Arch.

Save the file.

####Execute Add execution privileges to the file

$ chmod 777 ps3_remote_control.sh

And execute the script

$ ./ps3_remote_control.sh

Connect your ps3 controller to your PC and have fun!

###Camera script
Code:

#!/bin/bash
export ROS_MASTER_URI=http://192.168.1.254:11311
export ROS_IP=`hostname -I`

rosservice call /camera/start_capture
rosrun image_view image_view image:=/camera/image _image_transport:=compressed

###Log script
Code:

#!/bin/bash
export ROS_MASTER_URI=http://192.168.1.254:11311
export ROS_IP=`hostname -I`

rostopic pub /Log antdroid_msgs/Log 4

rqt_logger_level

###Console script
Code:

#!/bin/bash
export ROS_MASTER_URI=http://192.168.1.254:11311
export ROS_IP=`hostname -I`

rqt_console

###Control Camera script
Code:

#!/bin/bash
export ROS_MASTER_URI=http://192.168.1.254:11311
export ROS_IP=`hostname -I`

rosservice call /camera/start_capture
roslaunch antdroid_cam_control cam_control_pc_test.launch