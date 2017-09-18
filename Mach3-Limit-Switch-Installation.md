After installing your Mach3 controls and setting up your machine, you can also install limit switches to stop the machine from moving past its limits, and/or an emergency stop button to immediately shut off power to the machine.



## Table of Contents:
Installing the Limit Switches and E-stop Button
* Step 1: The Overall Setup
* Step 2: X-axis switches locations
* Step 3: Y-axis switches locations
* Step 4: Z-axis switches locations
* Step 5: Tripping the Z-axis switches
* Step 6: Connecting the homing switches to the breakout board
* Step 7: Connecting the limit switches and E-stop button to the breakout board
* Step 8: Wiring the switches
Step 1: The overall setup
Step 2: X-axis switches locations
Step 3: Y-axis switches locations
Step 4: Z-axis switches locations
Step 5: Tripping the Z-axis switches
Step 6: Connecting the homing switches to the breakout board
Step 7: Connecting the limit switches and E-stop button to the breakout board
Step 8: Wiring the switches
Note: Continuing after triggering a limit switch




**How to Install Limit Switches and E-stop Button**
## STEP Y-01 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Arduino_Limit_001.jpg)


STEP Y-01:
You will need to install 6 limit switches on your machine, 2 switches for each axis. These switches should be placed where the lever will be pressed once an axis limit has been exceeded. Using the standard 3D coordinate system FOR THE SPINDLE where positive X is to the right, positive Y is to the back, and positive Z is up, label your switches as X-home, X-limit, Y-home, Y-limit, Z-home, and Z-limit.





## STEP Y-02 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Arduino_Limit_002.jpg)


STEP Y-02:
The X-axis switches should be installed so that the bearing on the lever will contact the closest perpendicular surface. The red line denotes what the bearing should line up with.





## STEP Y-03 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Arduino_Limit_003_new.jpg)


STEP Y-03:
The same principle applies for the Y-axis switches, which should be installed so that the lever will contact the vertical surface, underneath the work platform...





## STEP Y-04 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Arduino_Limit_004.jpg)


STEP Y-04:
… and the Z-axis switches.





## STEP Y-05 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Arduino_Limit_005.jpg)


STEP Y-05:
For the Z-axis switches, you will have to add tabs to be able to press the switches. The tabs must be long enough to go past the line of action for the bearings, but also be rigid enough not to deflect when pressing the lever.





## STEP Y-06 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Mach3_Home_Switch_Wiring.jpg)


STEP Y-06:
Connect your three homing switches to their respective ports on the breakout board. The positive wires go into axis-specific ports while the negative wire goes into the common ground port.





## STEP Y-07 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Mach3_Limit_Switch_and_E-stop_Wiring.jpg)


STEP Y-07:
Connect all three limit switches to the two ports as in the photo, positive wires to the first port and negative wires to the sixth port.





## STEP Y-08
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Mach3_Limit_E-stop_008.jpg)


STEP Y-08:
Connect your wires to their respective switches. The positive wires go to the COM port, and the negative wires go the NC port. If the switches don't work, you can move the negative wires to the NO port. (Test them first, and when they all work, solder the wires onto the switches. Remember to consider your safety and those around you when you do so.)

Make sure that all your wires are not in the way of any moving parts on your machine.





## STEP Y-09 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Mach3_limit_triggered.jpg)


STEP Y-09:
NOTE: When a limit switch is pressed, the Mach3 program will go into Emergency Stop mode, and you'll need to press the Reset button to continue your project.