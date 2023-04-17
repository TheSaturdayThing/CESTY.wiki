There has been inconsistent behavior with getting the image recognition working on the RPi-4 running Raspian.  
Since Ubuntu on WSL seems to work better, here are the installation steps to follow for the Pi.  
We will also use python 3.8 to match what was used on the WSL install.  
(to keep things as lightweight as possible, we will install the server version of Ubuntu and configure it with a minimal desktop):  
* The RPi-4 needs to have at least 2 GB of memory
* From the Raspberry Pi Imager, choose
  * Other general-purpose OS
  * Ubuntu
  * Ubuntu Server 22.04.02 LTS (64-bit)
* Follow the usual steps for flashing/installing/booting/logging into the OS on the RPi-4
* From the console command line
  * $ sudo add-apt-repository universe
  * $ sudo apt update -y
  * $ sudo apt full-upgrade -y
* Install the desktop and browser   
  * $ sudo apt install ubuntu-desktop-minimal
  * $ sudo apt install firefox
* Install python **DEV** tools in order to compile psutil
  * $ sudo add-apt-repository ppa:deadsnakes/ppa
  * $ sudo apt update
  * $ sudo apt install python3.8-dev
  * $ sudo apt install python3.8-venv
* Install TrueType fonts used by other applications.
  * $ sudo apt install fonts-dejavu
* Install packages that we will need for compiling tensorflow
  * $ sudo apt install libatlas-base-dev -y
  * $ sudo apt install protobuf-compiler -y
* Reboot the RPi-4, clean up downloaded files and unused packages, and then continue with steps to update python
  * $ sudo apt autoremove -y
  * $ sudo apt clean
* Create an app specific version of Python-3 in our home dir (since this a user-specific version, we do not need to use 'sudo'
  * $ cd ~
  * $ python3.8 -m venv python38-cesty
  * $ cd python37-cesty
  * $ source bin/activate
  * (python37-cesty) pi@rpi-cesty:~/python37-cesty $
    * $ pip3 install --upgrade pip
    * $ pip3 install numpy
    * $ pip3 install pandas
    * $ pip3 install tensorflow-io[tensorflow]
    * $ pip3 install Pillow
    * $ pip3 install matplotlib
* We are now able to install the Jupyter notebook
  * $ pip3 install jupyter
* Start iPython which will automatically open the notebook in the desktop browser
  * $ jupyter-notebook