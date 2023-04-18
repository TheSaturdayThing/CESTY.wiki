For remote GUI access on Ubuntu with Gnome Desktop,
we can enable VNC Serve  
(though without an SSH layer, this is an insecure method):
* Refresh repository 
  * $ sudo apt update
* Install vnc server components
  * $ sudo apt install tigervnc-standalone-server tigervnc-xorg-extension 
  * $ sudo apt install xserver-xorg-core
  * $ sudo systemctl start gdm  
* Set an 8 character password
  * $ vncpasswd  
* Test the server  
  * $ vncserver  
* Stop the server  
  * $ vncserver -kill :*   
* Edit vnc startup   
  * $ mv ~/.vnc/xstartup ~/.vnc/xstartup.bak
  * $ vi ~/.vnc/xstartup
    *   #!/bin/sh 
    * [ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
    * [ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
    * vncconfig -iconic &
    * dbus-launch --exit-with-session gnome-session &   
* Change file permissions   
  * $ sudo chmod +x ~/.vnc/xstartup