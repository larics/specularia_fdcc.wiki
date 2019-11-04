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



## Run FDCC
run in terminal
'rosrun fdcc FDCC_node'

Interactive marker 
'rosrun fdcc interactive_marker.py' 

ATTENTION: Be sure interactive marker is in the Robot flange position before using it. If not, restart the interactive marker node.


