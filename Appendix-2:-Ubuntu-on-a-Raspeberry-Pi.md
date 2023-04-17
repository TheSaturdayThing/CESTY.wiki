There has been inconsistent behavior with getting the image recognition working with RPi4 running Raspian.
Since Ubuntu on WSL seems to work better, here are the installation steps to follow for the Pi.
(to keep things as lightweight as possible, we install the server version of Ubuntu and configure it with a minimal desktop):

* The RPi-4 needs to have at least 2 GB of memory
* From the Raspberry Pi Imager, choose
  * Other general-purpose OS
  * Ubuntu
  * Ubuntu Server 22.04.02 LTS (64-bit)
* Follow the usual steps for flashing/installing/booting/logging into the OS on the RPi-4
* From the console command line
  * $ sudo apt update
  * $ sudo apt upgrade
  * $ sudo apt install ubuntu-desktop-minimal
  * $ sudo apt install firefox
* Reboot the RPi-4 and then follow the steps for installing Python, etc.