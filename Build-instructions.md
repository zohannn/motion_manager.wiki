# Build instructions
The following instructions have been tested on the operative system Linux Mint 17 Qiana 64 bit, but they should be compatible with more recent distributions of Linux Mint and Ubuntu. The motion manager was originally built and tested with [ROS indigo](http://wiki.ros.org/indigo) and the [simulator V-REP](https://www.coppeliarobotics.com/) EDU version 3.4.0.

## Dependencies
Firstly, the full version of [ROS indigo](http://wiki.ros.org/indigo) and the [simulator V-REP](https://www.coppeliarobotics.com/) need to be installed and tested. Then, the following ROS packages and external libraries need to be installed and the simulated scenarios need to be downloaded because the Motion manager is dependant on them. 

### Libraries
Essential dependencies. Check if they have been already installed in your OS distribution
* [Boost libraries](https://www.boost.org/) 
* [Doxygen](https://www.doxygen.nl/index.html)
* [OpenGL](https://www.opengl.org/) and [GLUT](https://www.opengl.org/resources/libraries/glut/)
* [Qt4 library](https://doc.qt.io/archives/qt-4.8/index.html)
* [MoveIt! libraries](https://moveit.ros.org/)

The following libraries are expected to be installed in the `/home/$ENV{USER}` folder, but can be installed elsewhere and their installation path need to be properly set in the [CMakeLists.txt](https://github.com/zohannn/motion_manager/blob/master/CMakeLists.txt) file of the Motion manager.
* [The Human-like Upper-limb Motion Planner (HUMP)](https://github.com/zohannn/HUMP)
* [QCustomPlot](https://github.com/zohannn/qcustomplot)
* [QCPDocumentObject](https://github.com/zohannn/qcpdocumentobject)
* [QwtPlot3D](https://github.com/zohannn/qwtplot3d)
* [EigenPCA](https://github.com/zohannn/EigenPCA)
* [Persistence1D](https://github.com/zohannn/Persistence1D)
* [LowPassFilter](https://github.com/zohannn/LowPassFilter)

### ROS packages
The following V-REP related packages need to be firstly downloaded into your catkin workspace folder.
* [V-REP common ROS package](https://github.com/zohannn/vrep_common)
* [V-REP joy](https://github.com/zohannn/vrep_joy)
* [V-REP plugin for ROS](https://github.com/zohannn/vrep_plugin)
* [V-REP plugin Skeleton](https://github.com/zohannn/vrep_plugin_skeleton)
* [V-REP plugin Skeleton msg and srv](https://github.com/zohannn/vrep_skeleton_msg_srv)

Then, building with the command `catkin_make` should generate the libraries `libv_repExtRos.so` and `libv_repExtRosSkeleton.so` into the `devel/lib` folder. These libraries need to be copied and pasted into the V-REP execution folder to ensure the connection between ROS and the simulator.
 
The following packages also need to be downloaded into the catkin workspace and built under the `catkin_make` command.
* [Open/Close ROS service for Barrett Hand](https://github.com/zohannn/open_close_BH)
* [ARoS moveit planner](https://github.com/zohannn/aros_moveit_planner)

### Scenarios
The following simulated scenarios with the robot **ARoS** are expected to the downloaded in the `/home/$ENV{USER}` folder, but they can be put elsewhere as long as the variable `PATH_SCENARIOS` is properly set in the [CMakeLists.txt](https://github.com/zohannn/motion_manager/blob/master/CMakeLists.txt) file of the Motion manager.
* [Scenarios](https://github.com/zohannn/scenarios)
## Build options

Here you find the required and the optional dependencies of the Motion Manager package.

## Code editing
editor 
## Communication with the humanoid robot ARoS
[**ARoS**](https://github.com/zohannn/aros_description)