Windows 10 and Windows 11 support "**WSL** (Windows Subsystem for Linux).  
This allows Linux to be run within a VM in parallel with the Windows OS.

To install WSL, administrtor access to Windows Powershell is required.

Note that WSL has a mount to the Windows files system for accessing data,  
however Windows should **NOT** be used to make changes to files in the WSL system,
as [corruption](https://devblogs.microsoft.com/commandline/do-not-change-linux-files-using-windows-apps-and-tools/) can occur.

