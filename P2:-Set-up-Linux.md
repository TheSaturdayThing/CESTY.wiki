The default OS for the Raspberry Pi is '**Raspbian**' (based on Debian Linux).  
While the RPi-4 is a 64-bit architecture, the default OS is still 32-bit.  
This can still make use of system memory greater than 4 GB, though individual applications are limited to a 3 GB footprint.  
A 64-bit version of Raspbian is available as of 2022, but is missing some features of the 32-bit OS.  
However, the Python TensorFlow module is 64-bit only, so we need to install the **64-bit OS**.   

[**UPDATE**: For the project we need to use a **SPECFIC** version of the Raspbian OS with kernel 5.15.61 from 2022-09-22.  
Also to help reduce memory footprint, we will use the 'Lite' version and then install the GUI and apps we need.

This can be downloaded from 
https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2022-09-26 :  
**2022-09-22-raspios-bullseye-arm64-lite.img.xz** ]

The turnkey solution for writing the OS image to the microSD card uses the '**Raspberry Pi Imager**' app.  
* Download, install, and run the [Raspberry Pi Imager](http://rptl.io/imager) (available for Windows/macOS/Unbuntu) on your computer.  
  * Insert a blank SD card
  * Choose OS and **Use custom** and select the img.xz file that you downloaded from the archives.
  * Preconfigure the OS
    * Set Hostname (choose a name that will be easily recognized on the network, e.g. 'rpi-cesty')
    * Enable SSH
    * Set username and password
    * Configure WiFi SSID, password, country 
    * Set locale settings for timezone and keyboard layout
  * Choose SD card
  * Write and verify SD card
  * Eject SD card from your computer and install it into the unpowered Raspberry Pi
  * Power on the RPi
    
Once the system has powered up to the desktop screen and is on the WiFi network, open a command line terminal
* Update the OS
```
$ sudo apt update -y
$ sudo apt full-upgrade -y
$ sudo reboot
```
* After reboot, clean up downloaded files and unused packages
```
$ sudo apt autoremove -y
$ sudo apt clean
```
* Confirm OS version and architecture
```
$ sudo cat /etc/os-release
PRETTY_NAME="Raspbian GNU/Linux 11 (bullseye)"
NAME="Raspbian GNU/Linux"
VERSION_ID="11"
VERSION="11 (bullseye)"
VERSION_CODENAME=bullseye
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"  

$ uname -a
Linux rpi-cesty 5.15.84-v8+ #1613 SMP PREEMPT Thu Jan 5 12:03:08 GMT 2023 aarch64 GNU/Linux
```
* Install the desktop GUI
```
$ sudo apt install xserver-xorg raspberrypi-ui-mods
```
* Enable the desktop
```
$ sudo raspi-config  

Select System Options
Choose Boot/Auto Login
Select Desktop or Desktop Autologin depending on preference
Select Finish, then Reboot when prompted
```
* Install the apps we will need
```
$ sudo apt install firefox-esr -y
$ sudo apt install git -y
```
* Enable python-3 virtual environments and pip  
[**DO NOT upgrade pip as this will cause problems building object_detection**]
```
$ sudo apt install python3-venv
$ sudo apt install python3-pip
```

* Install TrueType fonts used by other applications.
```
$ sudo apt install fonts-dejavu -y
$ sudo chmod 777 /usr/share/fonts/truetype/dejavu
```

Futures:
* Enable VNC for headless access
* Alternative installation method that does not use the RPi imager
* Use another OS variant (e.g. Ubuntu, server without desktop)
* Document install headless process to follow if no KVM is available
* Document how to image a used SD card  
* Update RPi eprom bootloader if necessary

[Next: Configure Python](https://github.com/TheSaturdayThing/CESTY/wiki/P3:-Configure-Python)