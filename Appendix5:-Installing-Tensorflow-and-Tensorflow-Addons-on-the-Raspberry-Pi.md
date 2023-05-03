Tensorflow (TF) and Tensorflow-Addons (TFA) are used in the image recognition notebook,
but not all versions are available for the Raspberry Pi's ARM64 architecture.

Rather than build TF from scratch, there are some pre-compiled wheels available for download and install:  
https://github.com/Qengineering/TensorFlow-Raspberry-Pi_64-bit

For example the latest on that site for 64-bit Debian Bullseye is TF 2.10.0;  
(you will need to use pip to install the 'wheel' package before following the steps to install TF):  
https://qengineering.eu/install-tensorflow-on-raspberry-64-os.html  

Unfortunately there is not a pre-compiled wheel for the matching Tensorflow-Addons:  
https://github.com/tensorflow/addons

Compile the latest TFA 0.20.0 release (which is compatible with TF 2.10.0) using **bazel 5.3.0**:  
(TF 2.10.0 was compiled with **bazel 5.2.0**)  

In order to improve compiler performance, follow these steps to increase swap size using ZRAM:  
(by default, a 2GB Rpi4 only has 99 MB of swap ('free -m'); we want to increase it to 3698 MB)  
(also having the Chromium browser open uses over half of the free memory on the RPi)    
https://qengineering.eu/install-raspberry-64-os.html

Steps for installing the **bazel** compiler are here and will take about an hour to complete:  
(use 'wget https://github.com/bazelbuild/bazel/releases/download/5.3.0/bazel-5.3.0-dist.zip')  
(also note that the new arg added in compile.sh has no spaces in it: **" -J-Xmx800M "** )   
https://qengineering.eu/install-tensorflow-2.4.0-on-raspberry-64-os.html#bazel  
```
$ env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
Wed  3 May 17:05:12 EDT 2023
🍃  Building Bazel from scratch......
🍃  Building Bazel with Bazel.
.WARNING: Option 'host_javabase' is deprecated
INFO: Analyzed target //src:bazel_nojdk (368 packages loaded, 10303 targets configured).
INFO: Found 1 target...
[1 / 11] [Prepa] Writing file external/com_google_protobuf/protoc-2.params
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by com.google.devtools.build.lib.unsafe.StringUnsafe
(file:/tmp/bazel_wvFlq2ab/archive/libblaze.jar) to constructor java.lang.String(byte[],byte)
WARNING: Please consider reporting this to the maintainers of com.google.devtools.build.lib.unsafe.StringUnsafe
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
```


Finally, build TFA from scratch:  
https://qengineering.eu/install-tensorflow-addons-on-raspberry-64-os.html

