## Wiring together the Components
### Electronic Components
In order to set up this system to allow the RC car to move autonomously, the following electronics are used:

-Pixhawk Flight Controller<br />
-915MHz Transceiver<br />
-Safety Switch<br />
-Buzzer<br />
-NEO GPS/Compass<br /> 
-TGY-IA6B Reciever<br />
The diagram for connecting all the components is below:
[[https://github.com/nkhachan/MAE198/blob/master/System2:%20Pixhawk%20and%20GPS/System%202%20Wiring%20Diagram-1.jpg|alt=System 2 Wiring Diagram]]

## Download Software
Download [Mission Planner](http://firmware.ardupilot.org/Tools/MissionPlanner/) for Windows. Choose the latest Mission Planner (.msi file). There is also a software called APM planner that is compatible with Mac, Windows and Linux, however we used Mission Planner and so this documentation is for that software. 

After installing Mission Planner, launch the application. 
## Install Firmware

## Configure Car

## Troubleshooting
### When car is put into AUTO it goes full throttle backwards
1.) Change the state to MANUAL and push the throttle forwards. It is possible that if it was set to full throttle backwards the last time it was in MANUAL, it will move that way in AUTO. 