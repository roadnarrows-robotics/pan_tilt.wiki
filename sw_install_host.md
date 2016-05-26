# Host Software Installation
&#8962; [**Home**](https://github.com/roadnarrows-robotics/pan_tilt/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/pan_tilt/wiki/Installation)<br>

**Target: Pan-Tilt Networked Host**

**&#8658; Note:** Per each Pan-Tilt host target, the following (subset)
of installation instructions must be performed once.</b>

The Pan-Tilt ROS packages have been tested and are supported under the following
host architectures:

**Architecture** | **Processor** | **OS** | **Description**
  ------------   |   ---------   |  ----  |   -----------
amd64 | x86_64 | 64-bit Ubuntu 14.04 Trusty | Intel/AMD compatible 64-bit processors
armhf | armv7 | 32-bit Ubuntu 14.04 Trusty | 32-bit Cortex A15/A7 compatible processors

Effective use of the Pan-Tilt software requires a working knowledge of Linux
and the BASH command line. If you're new to Linux, git/github, or the
BASH command line, visit these pages first to get your bearings: 

* [Setup Git](https://help.github.com/articles/set-up-git)
* [linuxcommand.org](http://www.linuxcommand.org/)

## &#9654; 1. Install Ubuntu
The latest Ubuntu LTS release can be found here:
  * [Ubuntu Latest](http://www.ubuntu.com/download/desktop) - (be sure to install the 64-bit version!)

Old Ubuntu LTS releases can be found here:
  * [Old Ubuntu Releases](http://old-releases.ubuntu.com/releases)

## &#9654; 2. Install ROS
**Instructions for installing ROS on you new Ubuntu System can be found here:**
  * [ROS-Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)

Some additional ROS packages:
* _MoveIt!_ - the ROS [_MoveIt!_](http://moveit.ros.org) motion planning framework
``` bash 
sudo apt-get install ros-indigo-moveit-full
```
* ROS control-msgs package
``` bash 
sudo apt-get install ros-indigo-control-msgs
```
* Don't forget to run rosdep...
```bash
sudo rosdep init
rosdep update
```
* Finally, source the ROS configuration files...
``` bash 
source /opt/ros/indigo/setup.bash
```
**Recommended**: If you want the ROS setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
```
**Before moving on, please follow some of the [ROS Tutorials](http://www.ros.org/wiki/ROS/Tutorials).**

### &#9654; 3. Install RoadNarrows SDK Dependencies
RoadNarrows maintains a debian package repository for our core software
libraries. 

RoadNarrows maintains a debian package repository for their core software
libraries. 

Setup keys.
```bash
wget -O - http://distro.roadnarrows.com/distro.roadnarrows.key | sudo apt-key add -
```

Add the RoadNarrows repository to your list of apt-get sources

##### &#10143; 3.1 Stable

``` bash
sudo sh -c "echo 'deb [arch=amd64] http://distro.roadnarrows.com/repo-stable trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

##### &#10143; 3.2 Unstable

``` bash
sudo sh -c "echo 'deb [arch=amd64] http://distro.roadnarrows.com/repo trusty unstable' > /etc/apt/sources.list.d/rnr.sources.list" 
```
#### Apt Update and Install

Update the apt cache
``` bash
sudo apt-get update
```

Install the required RoadNarrows packages
``` bash
sudo apt-get install rnr-pantilt-dev rnr-peripherals-dev
```

Also install the python-imaging libraries for GUI support.
```bash
sudo apt-get install python-imaging python-imaging-tk
```

Finally - You are ready to install the Pan-Tilt ROS packages!!!

### &#9654; 4. Installing the Pan-Tilt ROS packages
We recommend overlaying the Pan-Tilt ROS packages on your existing ROS installation using a catkin workspace (see [Catkin Tutorials](http://www.ros.org/wiki/catkin/Tutorials/)).

Create a directory for your catkin workspace (for example in your home directory)
``` bash
mkdir -p ~/catkin_rnr/indigo/src
```

Initialize the catkin workspace
``` bash
cd ~/catkin_rnr/indigo/src
catkin_init_workspace
```

Clone the required ROS packages inside the catkin_rnr/indigo/src directory
``` bash
cd ~/catkin_rnr/indigo/src
git clone http://github.com/roadnarrows-robotics/pan_tilt
git clone http://github.com/roadnarrows-robotics/peripherals
git clone https://github.com/ros-industrial/industrial_core --branch indigo-devel
```

Build the Pan-Tilt ROS packages:
``` bash
cd ~/catkin_rnr/indigo
catkin_make
```

Source devel/setup.bash to add this workspace to your ROS search paths:
``` bash
source ~/catkin_rnr/indigo/devel/setup.bash
```

**Recommended:** If you want the RoadNarrows setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
echo "source ~/catkin_rnr/indigo/devel/setup.bash" >> ~/.bashrc
```

Or copy-paste the following shell snippet to the bottom of your .bashrc:
``` bash
# ROS environment
ros_base=/opt/ros/indigo
ros_ws=~/catkin_rnr/indigo
if [[ -f ${ros_ws}/devel/setup.bash ]]
then
  source ${ros_ws}/devel/setup.bash
elif [[ -f ${ros_base}/setup.bash ]]
then
  source ${ros_base}/setup.bash
fi
unset ros_base ros_ws
```

### &#9654; 5. Optional Packages
#### GStreamer
Pan-Tilt tool zero attachment point can be adfixed with a camera.
GStreamer may be used to streaming across a network.
(See [GStreamer](http://gstreamer.freedesktop.org/).)
Install the GStreamer requisites:
```bash
sudo apt-get install gstreamer1.0
```

### &#9654; 6. Perform an Installation Sanity Check
At this point, the Pan-Tilt ROS packages should be installed, and your system should be configured. To verify, please run the pan_tilt_control sanity_check_installation script.

Start the ROS master in a separate window:
``` bash
roscore
```

Now run the following script. A graphical interface should pop-up. It will not connect to the Pan-Tilt, so no state information is displayed.
```bash
rosrun pan_tilt_control pan_tilt_control
```
For any ROS node to run, the ROS master must be running.
The environmental variable ROS_MASTER_URI points to desired ROS master.
The default is your localhost.
``` bash
export ROS_MASTER_URI="http://somehost:11311"
```
Now rerun the pan_tilt_panel and it should automatically connect to the
Pan-Tilt and provide active state data and control operations.
```bash
rosrun pan_tilt_control pan_tilt_panel
```
