Configuration

##Networking The best option to connect Antdroid is to create its own Wi-Fi network and connect to it. To get it working we will need to create an Ad-Hoc network.
Ad-Hoc network
Driver support

In order to set up the network we will need to know if our driver support it.

We are using EP-NG8508GS adapter which uses rt8192cu driver. This driver is not working with Ad-Hoc mode and we will need to install 8192cu instead.

In last Raspbian (2015-05-05) this driver is included in the kernel and its loaded as default.

**NOTE:**If you have an older version you can update your kernel using this command rpi-update.
Interface configuration

To create the network we need to change /etc/network/interfaces:

auto wlan0
iface wlan0 inet static
  address 192.168.100.1
  netmask 255.255.255.0
  wireless-channel 1
  wireless-essid Antdroid
  wireless-mode ad-hoc

This enable an Ad-Hoc network with ESSID Antdroid and establish the IP 192.168.100.1 for your device.
DHCP server configuration

If you want to get an IP automatically you will need to configure a DHCP server.

To do this we need the following package:

sudo apt-get update
sudo apt-get install isc-dhcp-server

And we will need to configure it editing /etc/dhcp/dhcpd.conf:

ddns-update-style interim;
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;
subnet 192.168.100.0 netmask 255.255.255.0 {
  range 192.168.100.5 192.168.100.150;
}

After this we only need to restart the network.

If we are working with Raspbian:

sudo service networking restart; sudo service isc-dhcp-server restart

And now you can connect to your Antdroid only connecting to the Wi-Fi and doing ssh into 192.168.100.1 if you have used the IP of the example.
Calibration

If your calibration is not completed you are not able to operate your hexapod.
Default position

If you start your hexapod without calibration process completed, hexapod will write default values to servo calibration positions.
	Left 	Right
Coxa 	90º 	90º
Femur 	130º 	50º
Tibia 	90º 	90º

And it will move servos to that position so you can see the error.
Starting calibration

To start a calibration just start Antdroid and it will go to default calibration position.

After that you must change the angles that you desire sending a Calibrate message: Args [Leg, member, angle]
	From 	To
Leg 	0 	5
Member 	0 	2
Angle 	0 	180

Example:

$ rostopic pub /antfirm/calibrate antdroid_msgs/Calibrate 0 2 90 

It will calibrate to 90 degree, tibia of leg 0.
Completed calibration

If your servors are all in your desired neutral position just send a Calibrate message with angle = 255:

$ rostopic pub /antfirm/calibrate antdroid_msgs/Calibrate 0 2 255

Your calibration will be successfully completed and now you will be able to run your hexapod.
Current Calibration

To see your current calibration stored in EEPROM you must send a Calibrate message with angle = 254:

$ rostopic pub /antfirm/calibrate antdroid_msgs/Calibrate 3 1 254

And your calibration will be listed.
Move servos while calibrating

By default, when you start the calibration mode after the first calibration, the hexapod will be in walk position. That means that the angles are not the calibration ones. If you want to see the real angles, you have to sen a Calibrate message with [angle = 253].

$ rostopic pub /antfirm/calibrate antdroid_msgs/Calibrate 0 0 253

The hexapod's servos will go to the calibration angles. If you don't turn off this mode, every time you send a new Calibration message the corresponding servo will go to the desired location.

If you don't want to move the servo when you calibrate it, you can turn off this mode sending a Calibration message with [angle = 252].

$ rostopic pub /antfirm/calibrate antdroid_msgs/Calibrate 0 0 252

##PS3 controller

###PS3 drivers in ROS

    Dependencies

$ sudo apt-get install libspnav-dev python-cwiid libusb-dev
$ cd ~/catkin_ws/src
$ git clone https://github.com/ros/diagnostics
$ cd ~/catkin_ws
$ catkin_make

    Source installation

$ cd ~/catkin_ws/src
$ git clone https://github.com/ros-drivers/joystick_drivers.git
$ cd ~/catkin_ws
$ catkin_make

###Bluetooth settings

Insert your bluetooth USB dongle. Chech if your board recognises it.

$ lsusb

You can see if the dongle is working

$ hciconfig

You should see sometingh like this

 hci0:  Type: BR/EDR  Bus: USB
    BD Address: 00:1A:7D:DA:71:0B  ACL MTU: 310:10  SCO MTU: 64:8
    UP RUNNING PSCAN 
    RX bytes:902 acl:0 sco:0 events:42 errors:0
    TX bytes:944 acl:0 sco:0 commands:42 errors:0

If the bluetooth is turned off, you can rise up:

$ sudo hciconfig hci0 up
$ sudo hcitool scan

You'll see:

Scanning ...
    54:44:08:20:3B:AC   206

###PS3 default settings

Antdroid

##Gaits
Change gait

To change gait you need to send Gait message.

Gait message form: Args [Type, leg0, leg1, leg2, leg3, leg4, leg5]

Where type is defined like this table:
	Type 	Sequence
Custom 	0 	What you want!
Tripod 	1 	{0, 1, 1, 0, 0, 1}
Ripple 	2 	{0, 2, 3, 1, 2, 0}

Note: by default Tripod is enabled.

Sequence is only for custom type.
Sequence explanation

Sequence is a vector that coincide it member with leg and its vaule means the turn in which the leg is going to move.

For example tripod gait with sequence: {0, 1, 1, 0, 0, 1}
Leg 	Turn to move
0 	0
1 	1
2 	1
3 	0
4 	0
5 	1

So, first move is legs{0,3,4} and second move involves legs{1,2,5}