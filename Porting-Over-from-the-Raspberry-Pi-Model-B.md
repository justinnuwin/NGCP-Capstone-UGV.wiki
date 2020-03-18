# Porting Over from a Raspberry Pi Model B to a Jetson Nano

## GPIO Pins
The Raspberry Pi Model B and Jetson Nano GPIO pins appear to be identical. It can be seen on **Figure 1** that each serves the same purpose on either board. This means that wiring should also be identical between platforms. 

[[images/Nano_gpio-pinout.png]]

_Figure 1: Jetson Nano GPIO Pinout Diagram_

## Using Python Code in ROS

### Running ROS Nodes
ROS provides a convenient way to run nodes from any directory on your machine using the command rosrun:
_rosrun <package_name> <script_name.py>_

Before doing this, make sure to source your workspace so that ROS is aware of your nodes and scripts. This is done by running the command: 

_source ~/catkin_ws/devel/setup.bash_
Where the **~** is your **home directory** (assuming that your catkin workspace folder (catkin_ws) is stored there

_**Note: Some ROS packages and nodes require a ROS core to run. If you're package/script isn't running, be sure to open up another terminal and run the "roscore" command to start up a core.**_


You don't need to always run Python nodes using rosrun. If you are in the same directory of the executable you can use

python ./patrolling.py
just like any other Python script. rosrun makes it very convenient to run your nodes from any directory (as long as you have your environment variables set properly), but it is not absolutely necessary (for Python).