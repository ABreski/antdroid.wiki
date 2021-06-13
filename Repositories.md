

    Repositories
        Antdroid
        Antdroid-hardware
        Antdroid-board

#Repositories The AntDroid project is composed of three repositories in which you will find all you need to assembly and program your own device.

##Antdroid In this repository you can find the free open-source code you have to install in your device to bring it to life. You can run it under Raspbian, a free operating system based on Debian optimized for the Raspberry Pi hardware. However, Raspbian provides more than OS: it comes with over 35,000 packages, pre-compiled software bundled in a nice format for easy installation on your Raspberry Pi.

The firmware of the robot is also powered by ROS, a flexible framework for writing robot software. ROS is a collection of tools, libraries, and conventions that aim to simplify the task of creating complex and robust robot behavior across a wide variety of robotic platforms.

The complete list of documents of the repository is described below:

    antdroid_antfirm: A fully functional free open-source firmware to control the Arduino MEGA microcontroller using either the serial port or the ROS system. The firmware has been programmed to control the six-ledge robot using an inverse kinematics algorithm programmed in C++ language.

    antdroid_bringup:

    antdroid_cam_control:

    antdroid_control_interpreter:

    antdroid_msgs: A ROS package with a bunch of different prototipes of messages.

    antdroid_teleop:

##Antdroid-hardware

In this repository you can find the 3D pritable parts of the hexapod's frame. The hardware repository has 4 folders:

    assembly: This folder contains pictures of the robot. You can watch pics from the whole body or parts of it.
    render: This folder contains high quality rendered pictures of the robot.
    src: This folder contains the original .part and .product files designed with the CAD software CATIA V5r21.
    stl: This folder contains the stl parts ready to be printed.

##Antdroid-board In this reporitory you can find...
