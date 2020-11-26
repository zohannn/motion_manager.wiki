# Build instructions
The following instructions have been tested on the operative system Linux Mint 17 Qiana 64 bit, but they should be compatible with more recent distributions of Linux Mint and Ubuntu. The motion manager was originally built and tested with [ROS indigo](http://wiki.ros.org/indigo) and the [simulator V-REP](https://www.coppeliarobotics.com/) EDU version 3.4.0.

## Dependencies
Firstly, the full version of [ROS indigo](http://wiki.ros.org/indigo) and the [simulator V-REP](https://www.coppeliarobotics.com/) need to be installed and tested. Then, the following ROS packages and external libraries need to be installed because the Motion manager is dependant on them. 

### ROS packages

### External libraries
Essential dependencies that are probably already installed in your OS distribution
* [Boost libraries](https://www.boost.org/) 
* [OpenGL](https://www.opengl.org/) and [GLUT](https://www.opengl.org/resources/libraries/glut/)
* [Qt4 library](https://doc.qt.io/archives/qt-4.8/index.html)

The following libraries are expected to be installed in the `/home/$ENV{USER}` folder, but can be installed elsewhere and their installation path need to be properly set in the [CMakeLists.txt](https://github.com/zohannn/motion_manager/blob/master/CMakeLists.txt) file of the Motion manager.
* [The Human-like Upper-limb Motion Planner (HUMP)](https://github.com/zohannn/HUMP)
* [QCustomPlot](https://github.com/zohannn/qcustomplot)
* [QCPDocumentObject](https://github.com/zohannn/qcpdocumentobject)
* [QwtPlot3D](https://github.com/zohannn/qwtplot3d)
* [EigenPCA](https://github.com/zohannn/EigenPCA)
* [Persistence1D](https://github.com/zohannn/Persistence1D)
* [LowPassFilter](https://github.com/zohannn/LowPassFilter)

## Build options

Here you find the required and the optional dependencies of the Motion Manager package.

## Code editing
editor 
## Communication with the humanoid robot ARoS
[**ARoS**](https://github.com/zohannn/aros_description)