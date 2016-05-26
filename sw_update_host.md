# Host Software Updates
&#8962; [**Home**](https://github.com/roadnarrows-robotics/pan_tilt/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/pan_tilt/wiki/Installation)<br>

**Target: Pan-Tilt Networked Host**

## Prerequisites
* Software upgrade requires Pan-Tilt to have network connectivity and
DNS services.

### &#9654; 1. Update RoadNarrows SDK Dependencies
RoadNarrows maintains a debian package repository for their core software
applications, libraries, and interface files.
Depending on you Ubuntu configuration, the RoadNarrows SDKs
may be semi-automatically upgraded.
``` bash
sudo apt-get update
```

Update the required RoadNarrows packages
``` bash
sudo apt-get upgrade rnr-pantilt-dev rnr-peripherals-dev
```

### &#9654; 2. Update Pan-Tilt ROS
Update to latest sources.
``` bash
cd ~/catkin_rnr/indigo/src/peripherals
git pull
cd ~/catkin_rnr/indigo/src/pan_tilt
git pull
```

#### &#10143; 2.1 Build
Build the Pan-Tilt ROS packages:
``` bash
cd ~/catkin_rnr/indigo
rm -fr build/ devel/  # optionally clean any state
catkin_make
