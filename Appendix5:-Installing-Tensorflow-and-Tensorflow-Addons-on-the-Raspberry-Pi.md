Tensorflow (TF) and Tensorflow-Addons (TFA) are used in the image recognition notebook,
but not all versions are available for the Raspberry Pi's ARM64 architecture.

* Rather than build TF from scratch, there are some pre-compiled wheels available for download and install:  
https://github.com/Qengineering/TensorFlow-Raspberry-Pi_64-bit

* For example the latest on that site for 64-bit Debian Bullseye is TF 2.10.0;  
(you will need to use pip to install the 'wheel' package before following the steps to install TF):  
https://qengineering.eu/install-tensorflow-on-raspberry-64-os.html  
```
# Note that With the latest pip3 in your Python 3.9 virtual environment you can also do
$ cd ~
$ python3 -m venv python39-cesty
$ cd python39-cesty
$ source bin/activate
$ pip3  install --upgrade pip
$ pip3 install tensorflow_io_gcs_filesystem
$ pip3 install tensorflow==2.10.0
# However, you will have to still meet the dependencies for numpy and protobuf
```

* Unfortunately there is not a pre-compiled wheel for the matching Tensorflow-Addons:  
https://github.com/tensorflow/addons

You will need to compile the latest TFA 0.20.0 release (which is compatible with TF 2.10.0) using **bazel 5.3.0**:  
(TF 2.10.0 was compiled with **bazel 5.2.0**)  

* In order to improve compiler performance, follow these steps to increase swap size using **ZRAM**:  
(by default, a 2GB Rpi4 only has 99 MB of swap ('free -m'); you need to increase it to 3698 MB)  
(also having mulitple tabs in the Chromium browser open will use up a lot of memory)    
https://qengineering.eu/install-raspberry-64-os.html

* Steps for installing the **bazel** compiler are here and will take about 1 hour to complete:  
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


* Finally, build TFA r0.20 from scratch (takes about 10 minutes):  
```
$ cd python3.9-cesty
$ source bin/activate
$ mkdir tfa
$ cd tfa

$ git clone https://github.com/tensorflow/addons.git
$ cd addons

$ git fetch
$ git branch -r
$ git swich r0.20
$ git pull

$ python3 ./configure.py

Configuring TensorFlow Addons to be built from source...
> Building only CPU ops

Build configurations successfully written to .bazelrc :

build --action_env TF_HEADER_DIR="/home/pi/python3.9-cesty/lib/python3.9/site-packages/tensorflow/include"
build --action_env TF_SHARED_LIBRARY_DIR="/home/pi/python3.9-cesty/lib/python3.9/site-packages/tensorflow/python"
build --action_env TF_SHARED_LIBRARY_NAME="_pywrap_tensorflow_internal.so"
build --action_env TF_CXX11_ABI_FLAG="1"
build --action_env TF_CPLUSPLUS_VER="c++17"
build --spawn_strategy=standalone
build --strategy=Genrule=standalone
build  --experimental_repo_remote_exec
build -c opt
build --cxxopt="-D_GLIBCXX_USE_CXX11_ABI=1"
build --cxxopt=-std=c++17
build --host_cxxopt=-std=c++17

$ bazel build build_pip_pkg

Extracting Bazel installation...
Starting local Bazel server and connecting to it...
WARNING: Download from https://storage.googleapis.com/mirror.tensorflow.org/github.com/tensorflow/runtime/archive/91d765cad5599f9710973d3e34d4dc22583e2e79.tar.gz
failed: class java.io.FileNotFoundException GET returned 404 Not Found
WARNING: Download from https://storage.googleapis.com/mirror.tensorflow.org/github.com/llvm/llvm-project/archive/10939d1d580b9d3c9c2f3539c6bdb39f408179c0.tar.gz
failed: class java.io.FileNotFoundException GET returned 404 Not Found
WARNING: /home/pi/.cache/bazel/_bazel_pi/04526331951f7485761a3c99667fad5c/external/local_config_tf/BUILD:11775:8:
target '_pywrap_tensorflow_internal.so' is both a rule and a file; please choose another name for the rule
WARNING: Download from https://mirror.bazel.build/github.com/bazelbuild/rules_cc/archive/081771d4a0e9d7d3aa0eed2ef389fa4700dfb23e.tar.gz
failed: class java.io.FileNotFoundException GET returned 404 Not Found
INFO: Analyzed target //:build_pip_pkg (65 packages loaded, 655 targets configured).
INFO: Found 1 target..

$ bazel-bin/build_pip_pkg artifacts

$ pip install artifacts/tensorflow_addons-*.whl

$ bazel clean --expunge
```
* Now that you have installed Tensorflow (and numpy and protobuf) and Tensorflow-Addons, you can install other required packages
```
$ sudo apt install protobuf-compiler -y

$ pip3 install pandas
$ pip3 install Pillow
$ pip3 install matplotlib
$ pip3 install jupyter
```



