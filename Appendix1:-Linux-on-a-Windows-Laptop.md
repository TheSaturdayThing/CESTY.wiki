Windows 10 and Windows 11 support "**WSL**" (Windows Subsystem for Linux).  
This allows Linux to be run within a VM in parallel with the Windows OS.

To install WSL, administrator access to the Windows PowerShell is required.

Note that the WSL and the Windows files system cross-mount each other for accessing data,  
however [Do NOT access your Linux files via the Windows AppData folder](https://blogs.msdn.microsoft.com/commandline/2016/11/17/do-not-change-linux-files-using-windows-apps-and-tools/) as file corruption can occur.

TO DO
* Ubuntu 22 needed a different method to install python virtual environment support than with Raspbian?
```
$ sudo apt install python3-venv
```
* Resolve tensorflow error: "UserWarning: unable to load libtensorflow_io_plugins.so"
    * possibly missing video driver for Ubuntu
