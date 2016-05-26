# Pan-Tile Software Installation Guide
&#8962; [**Home**](https://github.com/roadnarrows-robotics/pan_tilt/wiki)<br>
&#9112; [**Host Software Installation**](https://github.com/roadnarrows-robotics/pan_tilt/wiki/sw_install_host)<br>
&#9112; [**Host Software Update**](https://github.com/roadnarrows-robotics/pan_tilt/wiki/sw_update_host)<br>

Pan-Tilt software installation and update guides.

## &#9762; Repository Purgatory
**For Pan-Tilts shipped between prior to June 2016 the RoadNarrows SDK
repositories have moved and, therefore, re-installation is
required. Please execute the one-time steps at:**
[**re-install**](https://github.com/roadnarrows-robotics/pan_tilt/wiki/sw_reinstall).

## Background
There are two sets of software specifically developed by RoadNarrows Robotics
for Pan-Tilt. Both must be kept in sync.

#### RoadNarrows System SDK Packages
The RoadNarrows System Software Development Kits are devel packages comprising
of binaries, headers, and configuration files. For the Pan-Tilt, the SDKs
provided the real-time robotic framework.
For designers developing
applications, the interfaces are open and are documented on-line at
**TBD**. Depending on the SDK,
the source may or may not be open. The SDKs are updated via the
<em>'apt-get'</em> Linux mechanism.

#### RoadNarrows ROS Packages
The RoadNarrows Robot Operating System packages are open-source software
specifically designed to make the Pan-Tilt ROS compliant. These packages are
updated via the <em>'git pull'</em> and <em>'catkin_make'</em> mechanisms.
