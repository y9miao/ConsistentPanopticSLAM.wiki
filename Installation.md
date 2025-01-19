# Installation on Ubuntu 16.04/18.04/20.04 
The following instructions is for main branch in Ubuntu 20.04. The branchs for other Ubuntu versions are comming soon. 

## Prerequisites  
- ROS: Install ROS following the instructions at the [ROS installation page](http://wiki.ros.org/ROS/Installation). The full install (ros-kinetic-desktop-full, ros-melodic-desktop-full, ros-noetic-desktop-full) are recommended. Make sure to source your ROS setup.bash script by following the instructions on the ROS installation page.
- Python 3.8 (required for ROS-noetic support)
- gcc & g++ >= 5.4
- [CMake](https://cmake.org/install/) 3.8 or later

## Install mapping backends
Install some dependencies
```
sudo apt update
sudo apt install python3-dev python3-pip python3-wstool protobuf-compiler dh-autoreconf python3-catkin-tools python3-osrf-pycommon
pip install catkin_pkg pyyaml empy==3.3.4 
```


Get the codes:
```
git clone --recurse-submodules https://github.com/y9miao/volumetric-semantically-consistent-3D-panoptic-mapping.git
```
Initialize catkin workspace and get dependencies of catkin packages:
```
export ROS_VERSION=noetic
cd volumetric-semantically-consistent-3D-panoptic-mapping/mapping_ros_ws
catkin init
catkin config --extend /opt/ros/$ROS_VERSION --merge-devel
catkin config --cmake-args -DCMAKE_CXX_STANDARD=14 -DCMAKE_BUILD_TYPE=Release
wstool init src

cd src
wstool merge -t . consistent_panoptic_mapping/consistent_panoptic_mapping.rosinstall
wstool update
```
Compile the mapping backends:
```
cd volumetric-semantically-consistent-3D-panoptic-mapping/mapping_ros_ws/src
catkin build consistent_gsm
```

## Install panoptic segmentation server 
The code for panoptic segmentation server is taken from [Interactive-Scene-Reconstruction](https://github.com/hmz-15/Interactive-Scene-Reconstruction/tree/main/mapping/rp_server).
```
# conda environment for panoptic segmentation server
conda update -n base -c defaults conda
conda update libgcc
conda create --name robot-scene-recon python=3.7 -y
conda activate robot-scene-recon
pip install pip --upgrade

# other dependencies
cd volumetric-semantically-consistent-3D-panoptic-mapping/scripts/semantics/rp_server
pip install -r requirements.txt

# detectron2
pip install torch torchvision opencv-python==4.2.*
python -m pip install detectron2 -f \
  https://dl.fbaipublicfiles.com/detectron2/wheels/cu113/torch1.10/index.html

# install detectron2 server
make dev
```
Also please install [Mask2Former](https://github.com/facebookresearch/Mask2Former/blob/main/INSTALL.md) in the robot-scene-recon environment. 

Note that you may need to adjust the version of [torch, torchvision](https://pytorch.org/), [detectron2](https://detectron2.readthedocs.io/en/latest/tutorials/install.html) and [opencv](https://pypi.org/project/opencv-python/) based on your environment.


