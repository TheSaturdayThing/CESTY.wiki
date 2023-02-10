While software testing has been successfully done on a Linux VM server and on a Win10 laptop with WSL (Windows Subsystem for Linux), a more portable solution is needed.

The goal is to use a Raspberry Pi running Raspian OS.  
Hardware required:
* Raspberry Pi 4B with 4 GB of memory
* 64 GB micro SD card (type 10 speed)
* RPi-4 enclosure
* 15 Watt (3 amps @ 5 VDC) power supply (2.5 amps is adequate if USB devices consume less than 500mA)
* USB-C power cable
* micro HDMI to HDMI cable
* HDMI monitor
* USB keyboard
* USB mouse
* USB webcam

![RPi-4B](https://github.com/TheSaturdayThing/CESTY/blob/main/images/screenshots/raspberry-pi-4-labelled.png)


Future:
* Can a cheaper RPi-4 with less memory be used (1 GB or 2 GB)?
* Can a less expensive board be used (e.g. RPi-3A+)?
* What is the minimum SD card size required?
* What is required for headless setup and operation (no KVM: Keyboard/Video/Mouse)
* Can an RPi MIPI CSI camera port be used instead of a USB webcam?
* Would a RPi MIPI DSI display port module be useful?
* Does the RPi chipset require any additional cooling in order to meet performance requirements?

Once you have setup your RPi with power/monitor/keyboard/mouse, you can proceed to the next step.  

[Next: Setup Linux](https://github.com/TheSaturdayThing/CESTY/wiki/P2:-Set-up-Linux)