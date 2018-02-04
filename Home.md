Welcome to the navi-v2 wiki!

In order to run the GPS test, do:
```bash
python2 examples/testGPS.py
```
In order to run the Compass test, do:
```bash
python2 examples/testCompass.py
```



Compass Library found here:  
https://github.com/helscream/HMC5883L_Header_Arduino_Auto_calibration  
  

Note when working with arduino: The thing is really finick so make sure all of the pins are set up correctly. The compass needs to be away from metal objects or else the magnetic field around it becomes affected. The gps only reads its location when the red light on top of it is blinking
  
/////////////////////////////////////////////////////////////////////////  
Flashing TX2 on Orbitty Carrier:  
  
Install JetPack L4T on Host computer  
    -Install all recommended packages  
Once installed, download this support package for the orbitty:  
     http://www.connecttech.com/ftp/Drivers/CTI-L4T-V105.tgz  
Follow the readme in order to properly install the support packages  
  
Once installed, flash the orbitty  

After this, Install a fix in order to have the tx2 work with arduino. Follow this guide:
https://devtalk.nvidia.com/default/topic/1001789/jetson-tx2/do-i-need-to-install-ftdi-kernel-module-for-tx2-and-teensy-3-2-arduino-/

  
Once flashed, install the rest of these required libraries:  
    numpy -- 'sudo apt-get install python-numpy'  
    scipy -- 'sudo apt-get install python-scipy'  
    cmake  
        Download: https://cmake.org/download/  
        Install: https://cmake.org/install/  
    Zed  
        Download: https://www.stereolabs.com/developers/downloads/ZED_SDK_Linux_JTX2_v2.1.2.run  


**NOTE: Redid installation for tx2 and did not have to reinstall opencv, so maybe it was fixed in a new jetpack version


After installing everything, we want to use the python wrapper for zed, to do so uninstall the current opencv by following this guide:
        https://jkjung-avt.github.io/opencv3-on-tx2/