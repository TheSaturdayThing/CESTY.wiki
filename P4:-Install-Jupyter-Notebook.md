From the example Jupyter notebook, we see that a number of modules are required;  
from having run '**pip3 list**', we see that some are missing from our Virtual Environment:
```
import numpy as np                                      ## missing
import pandas as pd                                     ## missing
import tensorflow as tf                                 ## missing; async syntax error
from PIL import Image                                   ## will use Pillow module in matplotlib
from matplotlib import pyplot as plt                    ## missing
from tensorflow.python.util import compat
from tensorflow.core.protobuf import saved_model_pb2
from google.protobuf import text_format                 ## will use protobuf module in tensorflow
import pprint                                           ## included
import json                                             ## included
import os                                               ## included
```
Use 'apt-get' and 'pip3' to install them
```
$ sudo apt-get install libatlas-base-dev
$ pip3 install numpy
$ pip3 install pandas
$ pip3 install --upgrade https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.9.0-py3-none-any.whl

```
