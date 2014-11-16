## Overview
<b>Per each Pan-Tilt host platform, the following installation instructions
must be performed once.</b>

This page provides detailed configuration and installation instructions for the Pan-Tilt ROS interface on a development host machine.

The Pan-Tilt ROS packages are supported under Ubuntu Linux 12.04 (64 bit).
Effective use of the Pan-Tilt software requires a working knowledge of Linux
and the BASH command line. If you're new to Linux, git/github, or the
BASH command line - visit these pages first to get your bearings: 

* [Setup Git](https://help.github.com/articles/set-up-git)
* [linuxcommand.org](http://www.linuxcommand.org/)

### &#9654; Step One: Install Ubuntu 12.04 (64-Bit)
**Instructions for installing Ubuntu 12.04 (Long Term Support LTS) 64-Bit can be found here:**
  * [http://www.ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop) - (be sure to install the 64 bit version!)

### &#9654; Step Two: Install ROS Groovy
**Instructions for installing ROS on you new Ubuntu System can be found here:**
  * [http://www.ros.org/wiki/groovy/Installation/Ubuntu](http://www.ros.org/wiki/groovy/Installation/Ubuntu)

Be sure to install additional utilities for the _catkin_ build system...
``` bash 
user@host$ sudo apt-get install python-wstool
```

... and the ROS [_MoveIt!_](http://moveit.ros.org/wiki/MoveIt!) motion planning framework...
``` bash 
user@host$ sudo apt-get install ros-groovy-moveit-full ros-groovy-robot-model-visualization
```

... _and_ the control-msgs package
``` bash 
user@host$ sudo apt-get install ros-groovy-control-msgs
```

... don't forget to run rosdep...
```bash
user@host$ sudo rosdep init
user@host$ rosdep update
```

... and finally, source the ROS configuration files:
``` bash 
user@host$ source /opt/ros/groovy/setup.bash
```

**Recommended**: If you want the ROS setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
user@host$ echo "source /opt/ros/groovy/setup.bash" >> ~/.bashrc
```
**Before moving on, please follow some of the [ROS Tutorials](http://www.ros.org/wiki/ROS/Tutorials).**

### &#9654; Step Three: Install RoadNarrows System SDK Dependencies
RoadNarrows maintains a debian package repository for their core software libraries. 

Add the RoadNarrows GPG public key using "apt-key add"
```bash
user@host$ wget -O - http://roadnarrows.com/packages.roadnarrows.key | sudo apt-key add -
```

Add the RoadNarrows repository to your list of apt-get sources
``` bash
user@host$ sudo sh -c "echo 'deb [arch=amd64] http://roadnarrows.com/distro/apt precise main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

Update the apt cache
``` bash
user@host$ sudo apt-get update
```

Install the required RoadNarrows packages
``` bash
user@host$ sudo apt-get install rnr-dynamixel-dev rnr-peripherals-dev
```

Also install the python-imaging libraries for GUI support.
```bash
user@host$ sudo apt-get install python-imaging python-imaging-tk
```

#### Sub-Step 1: Compiling - Linking Fix-Ups 
The next two sub-steps will be automated in the future. But for now require
manual execution.

Download and install the dynamic linker configuration file and update the
system cache.
``` bash
user@host$ sudo wget -P /etc/ld.so.conf.d http://roadnarrows.com/distro/extras/rnr.conf
user@host$ sudo ldconfig
```

Download and install the rnr-config.cmake file. This file informs RoadNarrows
ROS packages where the RoadNarrows system libraries reside.
```bash
user@host$ sudo wget -P /usr/local/lib/cmake/rnr http://roadnarrows.com/distro/extras/rnr-config.cmake
```

#### Sub-Step 2: Hot Plug-In Device Manager Rules (Optional)
When the Pan-Tilt is plugged into the host computer, a `/dev/ttyUSBn` serial
USB device is created. Typically `n` is 0, but can be other integer values.
Depending on the host system configuration, the device may not be read/writable
by the user. Create and edit the following rule to the `udev` system:
```bash
user@host$ sudo vi /etc/udev/rules.d/55-rn-dyna.rules
# dynabus device
ATTRS{idProduct}=="6001",ATTRS{idVendor}=="0403",MODE="666",SYMLINK+="dynabus"
<WRITE-QUIT>

user@host$ 
```

Finally - You are ready to install the Pan-Tilt ROS packages!!!

### &#9654; Step Four: Installing the Pan-Tilt ROS packages
We recommend overlaying the Pan-Tilt ROS packages on your existing ROS installation using a catkin workspace (see [Catkin Tutorials](http://www.ros.org/wiki/catkin/Tutorials/)).

Create a directory for your catkin workspace (for example in your home directory)
``` bash
user@host$ mkdir -p ~/catkin_rnr/src
```

Initialize the catkin workspace
``` bash
user@host$ cd ~/catkin_rnr/src
user@host$ catkin_init_workspace
```

Clone the required ROS packages inside the catkin_rnr/src directory
``` bash
user@host$ git clone http://github.com/roadnarrows-robotics/pan_tilt
user@host$ git clone http://github.com/roadnarrows-robotics/peripherals
user@host$ git clone https://github.com/ros-industrial/industrial_core --branch groovy-devel
```

Build the Pan-Tilt ROS packages:
``` bash
user@host$ cd ~/catkin_rnr
user@host$ catkin_make
```

Source devel/setup.bash to add this workspace to your ROS search paths:
``` bash
user@host$ source ~/catkin_rnr/devel/setup.bash
```

**Recommended:** If you want the RoadNarrows setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
user@host$ echo "source ~/catkin_rnr/devel/setup.bash" >> ~/.bashrc
```

Or copy-paste the following shell snippet to the bottom of your .bashrc:
``` bash
# ROS environment
ros_base=/opt/ros/groovy
ros_ws=~/catkin_rnr
if [[ -f ${ros_ws}/devel/setup.bash ]]
then
  source ${ros_ws}/devel/setup.bash
elif [[ -f ${ros_base}/setup.bash ]]
then
  source ${ros_base}/setup.bash
fi
unset ros_base ros_ws
```

### &#9654; Step Five: Perform an Installation Sanity Check
At this point, the Pan-Tilt ROS packages should be installed, and your system should be configured. To verify, please run the pan_tilt_control sanity_check_installation script.

Start the ROS master in a separate window:
``` bash
user@host$ roscore
```

Now run the following script. A graphical interface should pop-up. It will not connect to the Pan-Tilt, so no state information is displayed.
```bash
user@host$ rosrun pan_tilt_control pan_tilt_panel
```

For any ROS node to run, the ROS master must be running.
The environmental variable ROS_MASTER_URI points to desired ROS master.
The default is your localhost.
``` bash
user@host$ export ROS_MASTER_URI="http://somehost:11311"
```
Now rerun the pan_tilt_panel and it should automatically connect to the Pan-Tilt and provide active state data and control operations.
```bash
user@host$ rosrun pan_tilt_control pan_tilt_panel
```
