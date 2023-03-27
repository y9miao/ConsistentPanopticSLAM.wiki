# Installing voxblox++ on Ubuntu 16.04/18.04/20.04 
The following instructions is for main branch in Ubuntu 20.04. The branchs for other Ubuntu versions are comming soon. 

## Prerequisites  
- ROS: Install ROS following the instructions at the [ROS installation page](http://wiki.ros.org/ROS/Installation). The full install (ros-kinetic-desktop-full, ros-melodic-desktop-full, ros-noetic-desktop-full) are recommended. Make sure to source your ROS setup.bash script by following the instructions on the ROS installation page.
- Python 3.8 (required for ROS-noetic support)
- gcc & g++ >= 5.4
- [CMake](https://cmake.org/install/) 3.8 or later

## Install dependencies
'''
sudo apt update
sudo apt install python-dev python-pip python-wstool protobuf-compiler dh-autoreconf
'''

