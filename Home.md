Welcome to the specularia_fdcc wiki!

## Install Eigen
Download Eigen from: http://bitbucket.org/eigen/eigen/get/3.3.7.tar.bz2

Extract it.

Make build folder:
`mkdir -p build`
`cd build`

Cmake it.
`cmake -D RBDL_USE_SIMPLE_MATH=TRUE ../`

Make and install
`sudo make install`

# Install RBDL
First make folder for RBDL

`mkdir -p ~/libraries`
`cd ~/libraries`


Download RBDL
`wget https://bitbucket.org/rbdl/rbdl/get/default.zip`

Extract it.

## Installing RBDL
Locate in unziped folder.

Create build folder:
`mkdir build` \
`cd build` \
`cmake  -D CMAKE_BUILD_TYPE=Release -D RBDL_BUILD_ADDON_URDFREADER=true ../ ` \
`make` \

To install it run
`sudo make install`

## Run robot 
### RSI communication
run in terminal:
`roslaunch kuka_rsi_hw_interface test_hardware_interface sim:=false`

Select ros_rsi, press Select in footer. 
1. Press activation button ( 2 white line buttons under Teach pendant) and play button. Robot will come to init position.
2. Switch to AUTO mode by turning key to right, pressing AUT, switch key back to the left.
3. Press activation button and play button again and hold while connection is established.

### Run FDCC
run in terminal
'rosrun fdcc FDCC_node'

Interactive marker 
'rosrun fdcc interactive_marker.py' 

ATTENTION: Be sure interactive marker is in the Robot flange position before using it. If not, restart the interactive marker node.


### Run trajectory
#### Run TOPP node
`rosrun topp_ros genere_toppra_trajectory.py`

#### Load and execute trajectory. 
`rosrun fdcc loadPath.py`

ATTENTION: Before running a trajectory, be sure the robot is close to the start of the trajectory. If not, use the interactive marker to bring the robot near the start point. For the first execution of a new trajectory, it is highly recommend to turn the FDCC node off, and visualize trajectory in Rviz.

## Install low-latency kernel
TODO: how to install

### Set priority permission to user
`sudo addgroup realtime`

`sudo usermod -a -G realtime $(whoami)`

`sudo gedit /etc/security/limits.conf`

add lines:

`@realtime soft rtprio 99`

`@realtime soft priority 99`

`@realtime soft memlock 102400`

`@realtime hard rtprio 99`

`@realtime hard priority 99`

`@realtime hard memlock 102400`

source: https://github.com/andrewrk/genesis/wiki/warning:-unable-to-set-high-priority-thread:-Operation-not-permitted

source: https://frankaemika.github.io/docs/installation.html
