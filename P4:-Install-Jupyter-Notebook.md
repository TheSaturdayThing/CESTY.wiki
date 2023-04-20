From the example Jupyter notebook, we see that a number of modules are required;  
by running '**pip3 list**', we see that some are missing from our Virtual Environment:
```
import numpy as np                                      ## missing
import pandas as pd                                     ## missing
import tensorflow as tf                                 ## missing; this is a 64-bit module
from PIL import Image                                   ## missing; needs Pillow
from matplotlib import pyplot as plt                    ## missing
from tensorflow.python.util import compat
from tensorflow.core.protobuf import saved_model_pb2
from google.protobuf import text_format                 ## will use protobuf module in tensorflow
import pprint                                           ## included
import json                                             ## included
import os                                               ## included
```
Use 'apt' and 'pip3' to install them  
(if you run out of memory when running 'pip3', i,e. it gets 'Killed',  
or have conflicts with previous downloads, add the switch --no-cache-dir)  

Install the libs and compiler we will need to build object_detection.
```
$ sudo apt install libatlas-base-dev -y
$ sudo apt install protobuf-compiler -y
```
Update the local pip3 and install python packages we will need to build object_detection.  
(the build process will read in the numpy and tensorflow-io version as required)
```
$ python3 -m pip install --upgrade pip
$ pip3 install pandas
$ pip3 install tensorflow
$ pip3 install Pillow
$ pip3 install matplotlib
```
We are now able to install the Jupyter notebook
```
$ pip3 install jupyter
```
Start iPython which will automatically open the notebook in the desktop browser
```
$ jupyter-notebook
[I 16:41:23.780 NotebookApp] Writing notebook server cookie secret to /home/pi/.local/share/jupyter/runtime/notebook_cookie_secret
[I 16:41:24.526 NotebookApp] Serving notebooks from local directory: /home/pi/python-cesty
[I 16:41:24.526 NotebookApp] Jupyter Notebook 6.5.2 is running at:
[I 16:41:24.527 NotebookApp] http://localhost:8888/?token=3541b78cd96c63395dedb2a8f8ffc5b0252580d7dba5865c
[I 16:41:24.527 NotebookApp]  or http://127.0.0.1:8888/?token=3541b78cd96c63395dedb2a8f8ffc5b0252580d7dba5865c
[I 16:41:24.527 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 16:41:24.701 NotebookApp] 
    
    To access the notebook, open this file in a browser:
        file:///home/pi/.local/share/jupyter/runtime/nbserver-1970-open.html
    Or copy and paste one of these URLs:
        http://localhost:8888/?token=3541b78cd96c63395dedb2a8f8ffc5b0252580d7dba5865c
     or http://127.0.0.1:8888/?token=3541b78cd96c63395dedb2a8f8ffc5b0252580d7dba5865c
```
[Next: Testing](https://github.com/TheSaturdayThing/CESTY/wiki/P5:-Testing-with-sample-images)