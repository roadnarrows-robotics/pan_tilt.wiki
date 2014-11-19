# Cheat Sheet

## The Basics
### Connections
* Connect the power supply to Pan-Tilt and a power source.
* Connect the USB cable to the Pan-Tilt and into one of your host USB port.

### roscore
Start **_roscore_** in a terminal window.

The prerequisite **_roscore_** - includes the ROS Master which provides registrations services for all ROS nodes and the Parameter Server, and the ROS node **_rosout_** that provides system-wide logging services.
```bash
$ roscore
```

### pan_tilt_control
Start **_pan_tilt_control_** in a terminal window.

The **_pan_tilt_control_** is the  central ROS node that provides the real-time control of the Pan-Tilt.
```bash
$ rosrun pan_tilt_control pan_tilt_control [--device=<nam>] [--baudrate=<rate] [--log=<level>] [--logfile=<file>]
```

For full list of options:
```bash
$ rosrun pan_tilt_control pan_tilt_control --help
```

### pan_tilt_panel
Start **_pan_tilt_panel_** in a terminal window.

The **_pan_tilt_panel_** presents a Graphical User Interface to access the basic
functions of the Pan-Tilt.

### Calibrate
Using the **_pan_tilt_panel_**, calibrate the Pan-Tilt

## XBox360 Teleoperation

### Connections
* Connect an Xbox360 game controller into one of your host USB port.

### xbox_360
Start **_xbox_360_** in a terminal window.

The **_xbox_360_** provides ROS interfaces to the Xbox360 game controller.
```bash
$ rosrun hid xbox_360 [--daemon] [--log=<level>] [--logfile=<file>]
```

### pan_tilt_teleop
Start **_pan_tilt_teleop_** in a terminal window.

The **_pan_tilt_teleop_** ROS node provides teleoperation of the Pan-Tilt.
The node sits between the Human Interface Device (HID) node and the
**_pan_tilt_control_** node. It translates HID actions into Pan-Tilt movements
and operations.
```bash
$ rosrun pan_tilt_control pan_tilt_teleop [--log=<level>] [--logfile=<file>]
```
