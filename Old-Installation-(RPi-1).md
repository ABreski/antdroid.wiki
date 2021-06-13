Installation
Raspbian OS

In this section you will learn from scratch how to install Raspbian and the ROS framework in your Raspberry Pi, how to configure your OS and how to connect remotely to the hexapod from your computer.
Installing Raspbian on Rasberry Pi

To begin, download the last version of the Raspbian OS from this link

In our case we downloaded the 2014-12-24-wheezy-raspbian version.

Plug the Rasp SD card in your PC and copy the image.

$ sudo umount /dev/sdb
$ sudo dd bs=1M if=2014-12-24-wheezy-raspbian.img of=/dev/sdb

NOTE: you can see other methods in http://www.raspberrypi.org/documentation/installation/installing-images/README.md
Remote conection with Raspi

You can prepare your raspbian to auto connect your wifi network and using a static IP to find it easy.

To do this you need to introduce your SD Card with raspbian in a pc.

Mount sdX2 to /mnt:

$ sudo mount /dev/sdb2 /mnt

And edit these files:

$ sudo nano /mnt/etc/wpa_supplicant/wpa_supplicant.conf

If you din't mount the image in /mnt, you'll have to edit the file in

$ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
        ssid="NAME_WIFI_NETWORK"
        psk="PASSWORD"
        proto=RSN
        key_mgmt=WPA-PSK
        pairwise=CCMP
        auth_alg=OPEN
}

    proto could be either RSN (WPA2) or WPA (WPA1).
    key_mgmt could be either WPA-PSK (most probably) or WPA-EAP (enterprise networks)
    pairwise could be either CCMP (WPA2) or TKIP (WPA1)
    auth_alg is most probably OPEN, other options are LEAP and SHARED

$ sudo nano /mnt/etc/network/interfaces

auto lo

iface lo inet loopback
iface eth0 inet dhcp

allow-hotplug wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet static
   address 192.168.0.9
   netmask 255.255.255.0
   network 192.168.0.0
   gateway 192.168.0.1
   dns-nameservers 8.8.8.8 8.8.4.4

NOTE: change addess to the IP that you want to use for your raspi and put your correct values in netmask, network and gateway according to your wifi network.

You now can access to your raspberry using ssh like this:

User/password: pi/rasberry

 $ ssh pi@192.168.0.9

First boot on your raspberry

Once you are connecting to your raspberry you must prepare it.

$ sudo raspi-config

You could:

    Expand filesystem.
    Change your password.
    Set up language and regional settion
    ...

Watchdog

Now we’re going to install watchdog. Its purpose is to automatically restart RPi if it becomes unresponsive.

$ sudo apt-get install watchdog
$ sudo modprobe bcm2708_wdog
$ sudo su
$ echo 'bcm2708_wdog' >> /etc/modules

ROS indigo
Installing ROS in raspbian
Prerequisites
Setup ROS Repositories

$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu wheezy main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -

Now, make sure your Debian package index is up-to-date:

$ sudo apt-get update
$ sudo apt-get upgrade

Install bootstrap dependencies

$ sudo apt-get install python-setuptools
$ sudo easy_install pip
$ sudo pip install -U rosdep rosinstall_generator wstool rosinstall

Initializing rosdep

$ sudo rosdep init
$ rosdep update

Installation

Now we will download and build ROS indigo.
Create a catkin Workspace

In order to build the core packages, you will need a catkin workspace. Create one now:

$ mkdir ~/ros_catkin_ws
$ cd ~/ros_catkin_ws

Next we will want to fetch the core packages so we can build them. We will use wstool for this. We will install ROS-Comm (ROS package, build, and communication libraries without GUI tools)+ Rosserial (needed to comunicate with arduino rosnode):

$ rosinstall_generator ros_comm diagnostics joystick_drivers robot_upstart bond_core dynamic_reconfigure nodelet_core rosserial class_loader image_common vision_opencv image_transport_plugins --rosdistro indigo --deps --wet-only --exclude roslisp --tar > indigo-antdroid-wet.rosinstall
$ wstool init -j8 src indigo-antdroid-wet.rosinstall

NOTE: If wstool init fails or is interrupted, you can resume the download by running:

$ wstool update -j 4 -t src

Resolve Dependencies

Before you can build your catkin workspace you need to make sure that you have all the required dependencies. We use the rosdep tool for this, however, first, a couple of dependencies not available in the repositories must be manually built. ###Dependencies not available in the Raspbian stable branch We need install libconsole-bridge-dev and liblz4-dev for Ros_Comm: These packages can be built from source in a new directory (Also install checkinstall and cmake):

$ mkdir ~/ros_catkin_ws/external_src
$ sudo apt-get install checkinstall cmake

libconsole-bridge-dev: Install with the following:

$ cd ~/ros_catkin_ws/external_src
$ sudo apt-get install libboost-system-dev libboost-thread-dev
$ git clone https://github.com/ros/console_bridge.git
$ cd console_bridge
$ cmake .
$ sudo checkinstall make install

When check-install asks for any changes, the name (2) needs to change from "console-bridge" to "libconsole-bridge-dev" otherwise the rosdep install wont find it.

liblz4-dev: Install with the following: Install with the following:

$ cd ~/ros_catkin_ws/external_src
$ wget http://archive.raspbian.org/raspbian/pool/main/l/lz4/liblz4-1_0.0~r122-2_armhf.deb
$ wget http://archive.raspbian.org/raspbian/pool/main/l/lz4/liblz4-dev_0.0~r122-2_armhf.deb
$ sudo dpkg -i liblz4-1_0.0~r122-2_armhf.deb liblz4-dev_0.0~r122-2_armhf.deb

Resolving Dependencies with rosdep

The remaining dependencies should be resolved by running rosdep:

$ cd ~/ros_catkin_ws
$ rosdep install --from-paths src --ignore-src --rosdistro indigo -y -r --os=debian:wheezy

NOTE: Rosdep may report that python-rosdep, python-catkin-pkg, python-rospkg, and python-rosdistro failed to install; however, you can ignore this error because they have already been installed with pip. ###Building the catkin Workspace Once you have completed downloading the packages and have resolved the dependencies, you are ready to build the catkin packages.

NOTE: before this you must be interesting in using a program like screen to close your ssh connexion if you want and raspi continues working http://raspi.tv/2012/using-screen-with-raspberry-pi-to-avoid-leaving-ssh-sessions-open

Invoke catkin_make_isolated:

$ sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/indigo

Now ROS should be installed! Remember to source the new installation:

$ echo 'source /opt/ros/indigo/setup.bash' >> ~/.bashrc

Then you must reboot or execute:

$ source /opt/ros/indigo/setup.bash

References

    http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Indigo%20on%20Raspberry%20Pi

Arduino IDE
Installing Arduino-1.0.5

$ sudo apt-get install arduino
$ cd /tmp
$ wget http://downloads.arduino.cc/arduino-1.0.5-linux32.tgz
$ tar zxvf arduino-1.0.5-linux32.tgz
$ cd arduino-1.0.5
$ rm -rf hardware/tools
$ sudo su
$ cp -ru lib /usr/share/arduino
$ cp -ru libraries /usr/share/arduino
$ cp -ru tools /usr/share/arduino
$ cp -ru hardware /usr/share/arduino
$ cp -ru examples /usr/share/doc/arduino-core 
$ cp -ru reference /usr/share/doc/arduino-core

NOTE: The open-source Arduino IDE has reached the 1.6.6 release recently with lots of changes. However, the version in the repository is still 1.0.5. This version is still completely functional and you wont have any kind of problem for uploading the code to your Arduino from this IDE.
References

    http://tech.cyborg5.com/2013/05/30/irlib-tutorial-part-3d-installing-the-arduino-ide-on-a-raspberry-pi/

Once you have installed the Arduino IDE, plug the board in the Raspberry. Depending on your Arduino model you will have to configure certain parameters.

$ ls -l /dev

Unplug the Arduino from the Raspberry and run the line again. You will find that one of the devices is no longer available. Now, start by listing the permissions of the Arduino. Plug the Arduino in again and choose one of the lines below according to your device, where the X is the number of the device.

$ ls -l /dev/ttyACMX
$ ls -l /dev/ttyUSBX (less common)

You will see something similar to:

$ crw-rw-XX- 1 root dialout 166, 0 20016-10-27 14:18 /dev/ttyACM0

If XX is rw: the Arduino is configured properly. If XX is --: the Arduino is not configured properly and you need to exectute one of the two lines below:

$ sudo chmod a+rw /dev/ttyACMX 
$ sudo chmod a+rw /dev/ttyUSBX 

If your device was ttyUSBX you have to change some lines in the Antdroid firmware, but this will be explained later. For further details, please check the next section.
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

NOTE: If you get a compiler internal error while compiling ude to problems with the rosserial package, unplug the WIFI dongle and recompile.

Then you must add this line to your .bashrc:

$ echo 'source ~/catkin_ws/devel/setup.bash' >> ~/.bashrc

Compiling Antdroid packages
Dependencies needed

Rosserial: rosserial, rosserial_arduino, rosserial_msgs.

$ cd ~/catkin_ws/src
$ git clone https://github.com/ros-drivers/rosserial.git

Antdroid packages

To copy Antdroid packages source:

$ cd ~/catkin_ws/src
$ git clone https://github.com/antdroid-hexapod/antdroid.git 

Compiling

To compile all, just do:

$ cd ~/catkin_ws
$ catkin_make

Uploading firmware to arduino

$ catkin_make antdroid_antfirm_firmware_upload

If your Arduino board was connected to the Raspberry through the ttyUSB port, then you have to change the following lines in the code:

$ sudo nano ~/catkin_ws/sr/antdroid/antdroid_antfirm/firmware/CMakeLists.txt

Replace the line

$ PORT /dev/ttyACM0
by
$ PORT /dev/ttyUSB0

Now run the line

$ sudo nano ~/catkin_ws/src/antdroid/antdroid_antfirm/launch/antfirm.launch

Replace the line:

$ <param name="~port" value="/dev/ttyACM0" />
by
$ <param name="~port" value="/dev/ttyUSB0" />

Finally, run:

$ sudo nano ~/catkin_ws/src/antdroid/antdroid_antfirm/launch/antfirm_debug.launch

Replace the line:

$ <param name="~port" value="/dev/ttyACM0" />
by
$ <param name="~port" value="/dev/ttyUSB0" />

Executing

$ roscore

To inicialice Arduino open a new session and execute:

$ rosrun rosserial_python serial_node.py /dev/ttyACM0

Upgrading

If updates are available you can check it with:

$ cd ~/catkin_ws/src/antdroid
$ git pull

If there are any changes you must recompile your firmware like before:

$ cd ~/catkin_ws
$ catkin_make
$ catkin_make antdroid_antfirm_firmware_upload

Note: if there are new antdroid_msgs added you must to remove your build/antdroid/antdroid_firmware dir.

$ rm -rf ~/catkin_ws/build/antdroid/antdroid_antfirm

References

    http://wiki.ros.org/catkin/Tutorials/create_a_workspace

##Raspicam node The Raspberry Pi has a lot of features and one of them is his incredible (and extremely cheap) camera. Have you ever heard about FPV? Would you like to see how your AntDroid chases a green ball or runs away from a red one? Watch this.
Enable RaspiCam

First of all we must to enable cam in our Raspberry Pi.

To do this just:

$ sudo raspi-config

Activate option -> 5: Enable Camera

Finish and reboot raspberry.
Dependencies
Ros package image_common

$ sudo apt-get update
$ sudo apt-get install libyaml-cpp-dev libpoco-dev
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros/class_loader.git
$ git clone https://github.com/ros/pluginlib
$ git clone https://github.com/ros-perception/image_common.git
$ git clone https://github.com/ros-perception/image_transport_plugins
$ cd ~/catkin_ws
$ catkin_make

Ros package image_transport_plugins

$ sudo apt-get update
$ sudo apt-get install libopencv-dev python-opencv libtheora-dev
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros-perception/vision_opencv
$ git clone https://github.com/ros/dynamic_reconfigure
$ git clone https://github.com/ros/nodelet_core
$ git clone https://github.com/ros/bond_core
$ git clone https://github.com/ros-perception/image_transport_plugins
$ rm -r vision_opencv/opencv_apps  #examples of opencv usage
$ cd ~/catkin_ws
$ catkin_make

Adding ARM libraries for interfacing to Raspberry Pi GPU

$ git clone https://github.com/raspberrypi/userland.git /home/pi/userland

Install raspicam node

$ cd ~/catkin_ws/src
$ git clone https://github.com/fpasteau/raspicam_node.git raspicam
$ cd ~/catkin_ws
$ catkin_make

##Ros robot_upstart

It's a package from Clearpath Robotics that allows us to create a suite of scripts to assist with launching background ROS processes on Ubuntu Linux PCs.
Installing packages

Github link
Install Upstart

The first thing that we must do it is install upstart and say good bye to sysvinit in raspbian.

$ sudo apt-get install upstart

Confirm all and your system will remove sysvinit and start use upstart.
Updating the workspace

$ cd ~/ros_catkin_ws
$ rosinstall_generator robot_upstart --rosdistro indigo --deps --wet-only --exclude roslisp --tar > indigo-custom_ros.rosinstall
$ wstool merge -t src indigo-custom_ros.rosinstall
$ wstool update -t src
$ rosdep install --from-paths src --ignore-src --rosdistro indigo -y -r --os=debian:wheezy
$ sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/indigo

Rebuild catkin_ws

$ cd ~/catkin_ws/
$ catkin_make

Reboot your sistem before using the upstart service.
Usage

To create a service with your antdroid robot you will need to run the command:

$ rosrun robot_upstart install antdroid_bringup/launch --interface wlan0

Camera permissions

$ sudo su
$ echo 'SUBSYSTEM=="vchiq",GROUP="dialout",MODE="0660"' > /etc/udev/rules.d/10-vchiq-permissions.rules
$ exit

After that you will need to change user principal group to serial privileges group with command:

$ sudo usermod -g dialout pi

**Note:**That's because robot_upstart launch roslaunch with setuidgid command before.