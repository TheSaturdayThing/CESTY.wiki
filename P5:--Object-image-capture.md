Here is an example from GitHub that uses the RPi camera module rather than a webcam to detect motion and capture an image:

https://github.com/pageauc/pi-motion-lite

```
# This script implements a motion capture surveillance cam for raspery pi using picam.  
# It uses the motion vectors magnitude of the h264 hw-encoder to detect motion activity.   
# At the time of motion detection a jpg snapshot is saved together with a h264 video stream   
# some seconds before, during and after motion activity to the 'filepath' directory.   
# Originally posted by killagreg on Raspberry Pi Forum at
# http://www.raspberrypi.org/forums/viewtopic.php?p=656881#p656881  
# can be downloaded to RPI per following  
# wget https://raw.github.com/pageauc/pi-motion-lite/master/pi-motion-lite_2.py
```

Futures:
* Look for other ways to implement this.
* Change type of camera used
* Resolve problems with motion blur/lighting/etc.
* Collect multiple images of one object to insure that at least one is recognized as correct trash type.