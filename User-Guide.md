## What does the System Do?

To date, we have been able to design an autonomous navigation system capable of simultaneous mapping and pathing of unknown rugged environments using the LiDAR and the stereoscopic camera.

## System Architecture

[[images/SoftwareSchematic.png]]

## System Setup

### Dependencies

ROS:
- rplidar_ros
- zed-ros-wrapper
    - robot_state_publisher
- mavros (mavlink)

### ROS Project Setup

1) Install ZED dependencies: https://www.stereolabs.com/blog/ros-and-nvidia-jetson-nano/

2) Install MAVLink Dependneices: https://github.com/mavlink/mavros/tree/master/mavros#installation

3) Build ros nodes

```
$ cd ros
$ rosdep install --from-paths src --ignore-src -r -y
$ catkin build
```
### Launching the System

```
$ roslaunch bugv bugv_start.launch
```

## Porting Raspberry Pi