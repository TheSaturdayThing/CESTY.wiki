Tensorflow (TF) and Tensorflow-Addons (TFA) are used in the image recognition notebook,
but not all versions are available for the Raspberry Pi's ARM64 architecture.

Rather than build them from scratch, there are some pre-compiled wheels available for download and install:

TFA 0.14.0 (also 0.13.0):  
https://qengineering.eu/install-tensorflow-addons-on-raspberry-64-os.html

which is linked with

TF 2.5.0 (also 2.5.1 and 2.6.0):  
https://qengineering.eu/install-tensorflow-2.5-on-raspberry-64-os.html

However, the TF 2.5.0 release is for the older 64-bit Buster OS running Python 3.7:  
https://github.com/Qengineering/TensorFlow-Raspberry-Pi_64-bit

The older Buster image file can be found at:  
https://downloads.raspberrypi.org/raspios_armhf/images/raspios_armhf-2021-05-28/
