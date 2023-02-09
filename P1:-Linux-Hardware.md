While software testing has been successfully done on a Linux VM server and on a Win10 laptop with WSL (Windows Subsystem for Linux), a more portable solution is needed.

The goal is to use a Raspberry Pi running Raspian OS.  
Hardware required:
* Raspberry Pi 4 B+ with 4 GB of memory
* 64GB micro SD card (type 10 speed)
* 15 Watt (3 amps @ 5 VDC) power supply
* USB-C power cable
* micro HDMI to HDMI cable
* HDMI monitor
* USB keyboard
* USB mouse
* USB webcam
* RPi-4 case

Things to consider for the future:
* Can a RPi-4 with less memory be used (1 GB or 2 GB)?
* Can a less expensive board be used (e.g. RPi-3A+)?
* What is the minimum SD card size required?
* What is required for headless setup and operation (no KVM: Keyboard/Video/Mouse)
* Can an RPi camera be used instead of a USB webcam
* Would a RPi display module be useful?
* Does the RPi chipset require any additional cooling in order to meet performance requirements?

[Next: Setup Linux](https://github.com/TheSaturdayThing/CESTY/wiki/P2:-Set-up-Linux)