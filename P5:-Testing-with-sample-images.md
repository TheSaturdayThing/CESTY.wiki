* Download the example notebook from https://www.kaggle.com/code/bouweceunen/garbage-detection-with-tensorflow
* Install "**garbage-detection-with-tensorflow.ipynb**" into /home/pi/python-cesty/notebook
* Open the notebook from the browser session

TO DO
* Resolve runtime errors with file permissions on truetype font dir and path to "models"
```
# install object_detection library
! cd ./models/research \
    && protoc object_detection/protos/*.proto --python_out=. \
    && cp object_detection/packages/tf2/setup.py . && \
    python3 -m pip install --use-feature=2020-resolver .
```
**/bin/bash: line 1: protoc: command not found**

* VNC window runs very slowly and times out 
* Try setting a lighter weight browser as default (Epiphany instead of Chromium)
```    
$ sudo apt-get install epiphany-browser
$ sudo update-alternatives --config x-www-browser
```
* Pre-trained examples
* New examples from users