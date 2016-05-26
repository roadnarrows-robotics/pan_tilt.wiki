# Software Re-Installation
&#8962; [**Home**](https://github.com/roadnarrows-robotics/laelaps/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/laelaps/wiki/Installation)<br>
&#167; [**Official ROS**](https://github.com/roadnarrows-robotics/laelaps/wiki/sw_reinstall#ros-official-repository)<br>
&#167; [**RoadNarrows SDKs**](https://github.com/roadnarrows-robotics/laelaps/wiki/sw_reinstall#roadnarrows-sdk-repository)<br>

### Prerequisites
* All commands below execute on target via a direct connection (HDMI monitor,
USB keyboard, and USB mouse) or via an ssh window.
* Software installation requires Laelaps to have network connectivity and DNS
services.

## ROS Official Repository
**Targets**: Laelaps Embedded Robot only

The Ubuntu ARM ROS repository was sited as `namniart.com`, but is now located
under the ROS organization web site.

### &#9654; 0. Verify official ROS installation repository sources
Test if ROS needs to be re-installed.
```bash
cat /etc/apt/sources.list.d/ros-latest.list
```
If the contents point to repositories at
`http://packages.ros.org/ros/ubuntu trusty main`
then no ROS re-installation is required.

If the contents of the file point to repositories at namniart.com, 
such as the output `http://packages.namniart.com/repos/ros trusty main`,
then an uninstall and install of the official ROS packages are required. 

### &#9654; 1. Remove the old installed ROS
```bash
sudo apt-get remove ros-indigo-*
sudo apt-get remove python-ros*
sudo apt-get autoremove
```

### &#9654; 2. Install the new official ROS
Follow instuction on official web site
[instructions](http://wiki.ros.org/indigo/Installation/UbuntuARM).

Required extra packages:
```bash
sudo apt-get install ros-indigo-control-msgs
sudo apt-get install ros-indigo-camera-info-manager
```

## RoadNarrows SDK Repository
**Targets**: Laelaps Embedded Robot and Laelaps Networked Host

### &#9654; 0. Verify RoadNarrows SDK repository sources
Test if SDKs need to be re-installed.
```bash
cat /etc/apt/sources.list.d/rnr.sources.list
```
If the contents point to repositories at `http://distro.roadnarrows.com`
then no SDK re-installation is required.

If the contents of the file point to repositories at
`http://roadnarrows.com/distro/...`
then an uninstall and install of the RoadNarrows SDK packages are required. 

If there is no file, skip step 1.

### &#9654; 1. Remove the old installed RNR SDKs
```bash
sudo apt-get remove rnr-*-dev
sudo apt-get autoremove
```

### &#9654; 2. Setup your keys
```bash
wget -O - http://distro.roadnarrows.com/distro.roadnarrows.key | sudo apt-key add -
```

### &#9654; 3. Setup your sources.list

#### &#10143; 3.1 Stable repository

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo-stable trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

#### &#10143; 3.2 Unstable repository (not recommended)

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo trusty unstable' > /etc/apt/sources.list.d/rnr.sources.list" 
```

### &#9654; 4. Resynchronize package index files
Update apt cache.
``` bash
sudo apt-get update
```

### &#9654; 5. Install RNR SDKs
Install the required RoadNarrows packages.
``` bash
sudo apt-get install rnr-laelaps-dev rnr-peripherals-dev
```
