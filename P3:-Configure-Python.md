The Jupyter Notebook that will be described later in this wiki was developed using Python-3.7.  
Raspbian comes with Python-2 and Python-3 pre-installed, however, Python-3 is at a newer revision level.  
This should not be an issue, but it is a best practice to set up a Python Virtual Environment so  
that we can isolate the system from changes we make for an application.

To symplify installation of Python-3 package modules, we can use '**pip3**';  
this will have already been upgraded to the latest version when we updated the OS earlier in this Wiki.  
```
$ sudo python3 --version
Python 3.9.2
$ sudo pip3 --version
pip 20.3.4 from /usr/lib/python3/dist-packages/pip (python 3.9)
```
We can list what modules are installed with the command
```
$ sudo pip3 list
Package           Version
----------------- ---------
arandr            0.1.10
astroid           2.5.1
asttokens         2.0.4
automationhat     0.2.0
beautifulsoup4    4.9.3
...

urllib3           1.26.5
v4l2-python3      0.3.1
webencodings      0.5.1
Werkzeug          1.0.1
wheel             0.34.2
wrapt             1.12.1

``` 
From the list, we see we are missing the module '**virtualenv**' which we need for setting up a Python Virtual Environment.
We can use pip3 to install it.
```
$ sudo pip3 install virtualenv
```
And then create an app specific version of Python-3 in our home dir
(since this a user-specific version, we do not need to use 'sudo'
```
$ cd
$ python3 -m venv python-cesty
$ cd python-cesty
$ source bin/activate
(python-cesty) pi@rpi-cesty:~/python-cesty $
```

Futures:
* Upgrade pip3 and Python Virtual Environment to latest version

[Next: Install Jupyter Notebook](https://github.com/TheSaturdayThing/CESTY/wiki/P4:-Install-Jupyter-Notebook)