Installation using Ubuntu

We recommend Ubuntu 14.04.
Adding ROS repositories

To add ROS repositories to your Ubuntu distribution you must follow one of this guides: (until sudo apt-get update)

    UbuntuARM(Raspberry Pi 2 and 3)
    Ubuntu

Installing ROS packages

Once you have added ROS repositories you will need to install this basics ROS packages which are ROS dependencies for Antdroid:

$ sudo apt-get install ros-indigo-ros-comm ros-indigo-diagnostics ros-indigo-joystick-drivers ros-indigo-rosserial ros-indigo-rosserial-server ros-indigo-rosserial-arduino ros-indigo-robot-upstart ros-indigo-bond-core ros-indigo-dynamic-reconfigure ros-indigo-nodelet-core ros-indigo-class-loader ros-indigo-image-common ros-indigo-vision-opencv ros-indigo-image-transport-plugins 

Environment setup

This allow you to access ROS commands:

$ echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc

References

    http://wiki.ros.org/indigo/Installation/UbuntuARM#indigo.2BAC8-Installation.2BAC8-DebEnvironment.Environment_setup

Additional dependencies

$ sudo apt-get install git arduino

##Raspicam node The Raspberry Pi has a lot of features and one of them is his incredible (and extremely cheap) camera. Have you ever heard about FPV? Would you like to see how your AntDroid chases a green ball or runs away from a red one? Watch this.
Installation

To get it working you need to install this package raspicam_node from Ubiquity Robotics (we didn't test it yet).

This guide must do the work: Build Instructions
Antdroid package

In this section you will learn how to clone the Antdroid package from the servers of GitHub and how to install and compile it.
Create catkin_ws

To create catkin workspace:

$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/src
$ catkin_init_workspace

You can built the workspace without packages:

$ cd ~/catkin_ws/
$ catkin_make

Then you must add this line to your .bashrc:

$ echo 'source ~/catkin_ws/devel/setup.bash' >> ~/.bashrc

Compiling Antdroid packages
Antdroid packages

To copy Antdroid packages source:

$ cd ~/catkin_ws/src
$ git clone https://github.com/antdroid-hexapod/antdroid.git 

Compiling

To compile all, just do:

$ cd ~/catkin_ws
$ catkin_make

Uploading firmware to arduino

$ catkin_make antdroid_antfirm_firmware_upload || rm -rf build && catkin_make antdroid_antfirm_firmware_upload'

Upgrading

If updates are available you can check it with:

$ cd ~/catkin_ws/src/antdroid
$ git pull

If there are any changes you must recompile your firmware like before:

$ cd ~/catkin_ws
$ catkin_make
$ catkin_make antdroid_antfirm_firmware_upload

Antdroid service

To create a service with your Antdroid robot you will need to run the command:

$ rosrun robot_upstart install antdroid_bringup/launch --interface wlan0

**Note:**You can change the nodes that you want to launch with the service adding and removing launchs files from antdroid_bringup/launch directory.