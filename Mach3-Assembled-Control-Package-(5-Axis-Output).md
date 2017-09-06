https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Assembled.jpg
### STEP 1 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Assembled.jpg)

STEP 1:
These are the parts to the Mach3 control pack. (2 white plastic spacers, 2 smaller bolts, and 1 smaller nut not shown).


This is the list of all the hardware that is used or installed into the CNC framework.

|     Item Number    | Item |     Quantity     |
| ----------------------- | --------------------- | ------------------| 
|![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/220px-1212_2010_P-01.JPG)|P-01, Nema 23 Stepper Motor|3|






Pre-Assembled Mach3 Breakout Control Instructions
Thank you for purchasing our Mach3 control pack (and hopefully one of our machines)! Congratulations! Now, we will guide you step-by-step from opening your new purchase to machining your first project. 

**NOTE: Typically steps 1-16 are performed by Zen Toolworks and the control pack is tested prior to shipment. If this is the case for you, please start at step 17.**
- 
Table of Contents:
About this Product:
Product features
Control pack contents
Other required parts
Mach3 sample configuration file
Stepper motor driver DIP settings
Breakout board pin key
The final assembly


**Assembling the Control Pack:**
Step 1: Stripping the drivers' power wires and color key
Step 2: Connecting the drivers' power wires to the drivers
Step 3: Color key for connecting the drivers-to-breakout-board wires to the drivers
Step 4: Color key for connecting the drivers to the breakout board
Step 5: Connecting the drivers to the breakout board
Step 6: Attaching the breakout board to the plastic base
Step 7: Positioning the drivers onto the plastic base
Step 8: Fastening the drivers onto the plastic base
Step 9: Fastening the power supply unit (PSU) to the plastic base
Step 10: Color key for connecting the drivers' power wires to the PSU
Step 11: The power supply cord with extra ports
Step 12: The power supply cord with extra ports removed and stripped
Step 13: Threading the power supply cord through the plastic cord
Step 14: Connecting the power supply cord to the PSU
Step 15: Attaching the E-stop button to the plastic cord
Step 16: The correct PSU voltage setting
**Connecting the Control Pack to the Machine:**
Step 17: The grouped 6-wires and the lengths of 4-wires
Step 18: Stripping the 6-wires and the 4-wires
Step 19: Color key for soldering the 6-wires to the 4-wires
Step 20: Covering the soldered joints
Step 21: Color key for connecting the 4-wires to the drivers
Step 22: Connecting the drivers to the motors
Step 23: Connecting the control pack to a computer
**Setting up the Mach3 Program:**
Step 24: Starting up Mach3
Step 25: Selecting or creating a profile
Step 26: The Mach3 main page
Step 27: Opening the Ports and Pins window
Step 28: The Motor Output settings
Step 29: The Input Signals settings
Step 30: The E-stop settings
Step 31: The Output Signals settings



**Product Features**
* Compatible with Mach3 and EMC2 control softwares
* Supports up to 5 axis stepper motor drivers
* Onboard spindle relay allows on/off spindle control through the Mach3 software
* 5 input signal pins for homing, probing and E-stop/limit switches
* Uses USB for signal processing 5V power supply
* Parallel port communication between the driver board and desktop computer

- 
**Control Pack Contents**
Your control pack should include the following parts:
* 1 x clear plastic base
* 1 x power supply unit (PSU)
* 1 x power supply cord
* 1 x emergency stop button
* 1 x Mach3 breakout board (brand: Songle)
* 3 x stepper motor drivers
* 3 x lengths of double wire (red and brown)
* 3 x sets of 4 separate wires (red, blue, green, black)
* 10 x larger white plastic bolts
* 10 x larger white plastic nuts
* 6 x white plastic spacers
* 2 x smaller white plastic bolts (or 2 3/32" metal hex bolts)
* 1 x smaller white plastic nut (or 1 metal nut) 
### Control Pack Contents 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Assembled.jpg)

Control Pack Contents:
These are the parts to the Mach3 control pack. (2 white plastic spacers, 2 smaller bolts, and 1 smaller nut not shown).



## Other Required Parts
* 1 printer parallel cable, male to female, 25 pins D-sub (DB-25)
    * This is for data transmission between your computer and control pack.
* 1 USB cable, 5V, male to male
    * This is for powering your breakout board, either from your computer or some external power source.


**Mach3 Sample Configuration File**
You can downloard this file and put it in your Mach3 installation folder. Launch the Mach3 Loader and select this profile to load the default settings for using the breakout board. This is just a sample configuration to get you started, and may be modified. Please refer to Mach3 online documentation to adjust the settings as needed. 

**Sample Configuration file for Mach3**[download]

### Stepper Motor Driver DIP Settings
|     **Decay Setting**   |  |          |
| ----------------------- | --------------------- | ------------------| 
|**SW1**|**SW2**||
|OFF|OFF|0% Decay Mode (Off)|
|OFF|ON|25% Decay Mode |
|ON|OFF|50% Decay Mode |
|ON|ON|75% Decay Mode |



|     **Micro step Settings**   |  |          |
| ----------------------- | --------------------- | ------------------| 
|**SW3**|**SW4**||
|OFF|OFF|1 Microstep setting, 200 x 1 = 200 steps per revolution |
|ON|OFF|2 Microstep setting, 200 x 2 = 400 steps per revolution |
|ON|ON|8 Microstep setting, 200 x 8 = 1600 steps per revolution (our default setting) |
|OFF|ON|16 Microstep setting, 200 x 16 = 3200 steps per revolution |
 
|     **Current Settings**   |  |          |
| ----------------------- | --------------------- | ------------------| 
|**SW5**|**SW6**||
|ON|ON| 0.6 A, not enough for our CNC kit |
|OFF|ON| 1.2 A, recommended for our 7x7 and 7x12 models, using NEMA 17 steppers |
|ON|OFF| 1.5 A, recommended for our 12x12 model, using NEMA 23 steppers |
|OFF|OFF|2.5 A, use this setting only if you need extra torque. In most cases, check your assembly to see whether any alignment problems are causing the extra friction that's requiring more torque from the motors.|

|     **Ext./Int. Pulse**   |  |          |
| ----------------------- | --------------------- | ------------------| 
|**SW7**|-||
|OFF|-| TO REMAIN "OFF" FOR OUR PURPOSES |

**Breakout Board Pin Key** 
|**Pin No.**|  |     |     
| ----------------------- | --------------------- | --------------------- |


|     **Pin No.**   |  |         
| ----------------------- | --------------------- |  
|1|Enable|
|2|Motor 1 STEP|
|3|Motor 1 DIR|
|4|Motor 2 STEP|
|5|Motor 2 DIR|
|6|Motor 3 STEP|
|7|Motor 3 DIR|
|8|Motor 4 STEP|
|9|Motor 4 DIR|
|10|INPUT, can be used for E-stop and limit switches|
|11|INPUT, can be used for X-axis homing|
|12|INPUT, can be used for Y-axis homing|
|13|INPUT, can be used for Z-axis homing|
|14|INPUT, can be used for spindle on/off control|
|15|INPUT, can be used for probing|
|16|Motor 5 STEP|
|17|Motor 5 DIR|


![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Assembled.jpg)

This is the assembled Mach3 control pack.


![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Connected.jpg)

This is an example of the Mach3 control pack connected to a CNC machine and a computer.











**How to Assemble the Mach3 Control Pack**
### STEP 1 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_001.jpg)

STEP 1:
Separate each end of the double wires and strip about 1 cm. from each wire. The wires are colored such that the red wire is positive and the brown or black wire is negative.





### STEP 2 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_002.jpg)

STEP 2:
Using a small flat-end screwdriver, connect a double wire to each of the three stepper motor drivers. The positive wire connects to the outer-most port, and the negative wire connects to the port next to it. When inserting stripped wires into their appropriate ports, insert them all the way so that there is no copper exposed.





### STEP 3 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_003.jpg)

STEP 3:
Strip 1 cm. of insulation from each of the 3 sets of 4 separate wires. Connect each set of 4 wires to a stepper motor driver. The wires should be connected to the set of 6 ports on the driver as follows: black to the port closest to the LED light (-Pull), red to the port next to that (+Pull), blue to the port three away from the red (-DIR), and green to the last port in the set (+DIR).





### STEP 4 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_004.jpg)

STEP 4:
Connect each set of 4 wires to the Mach3 breakout board. The set with shorter wire lengths should be connected to the ports on the breakout board labeled with a "C". This driver will now be responsible for moving the Z-axis motor. Wiring should be done as follows, from closest to the corner inward: blue to the second port, black to the third port, and both red and green in the last port.





### STEP 5 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_005.jpg)

STEP 5:
Connect the last two drivers to the breakout board in the same way. The driver connected to the ports labeled "B" will move the Y-axis motor, and the driver connected to the ports labeled "A" will move the X-axis motor.





### STEP 6 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_006.jpg)

STEP 6:
Attach the breakout board to the clear plastic base using 4 larger white plastic bolts, 4 white plastic spacers, and 4 larger white plastic nuts.





### STEP 7 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_007.jpg)

STEP 7:
Position each driver between each set of two holes and thread the double wires through the plastic base.





### STEP 8 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_008.jpg)

STEP 8:
Fasten the three drivers securely to the plastic base, using 2 larger white plastic bolts and 2 larger white plastic nuts for each driver.





### STEP 9 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_009.jpg)

STEP 9:
Fasten the PSU to the plastic base using 2 smaller white plastic bolts (or metal hex bolts), 2 white plastic spacers, and 1 smaller white plastic nut (or metal nut).





### STEP 10 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_010.jpg)

STEP 10:
Connect the red and brown double wires to the PSU. All the positive red wires go to the ports labeled +V, and the negative brown wires to the ports labeled -V. Which specific port (given four +V and four -V ports) that each driver's wires go into does not matter.





### STEP 11 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_011.jpg)

STEP 11:
The power cord will have a wall plug on one end and two extension ports on the other.





### STEP 12 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_012.jpg)

STEP 12:
Cut the two ports off, separate the two wires a few inches, and strip off about a centimeter of the insulation from each wire.





### STEP 13 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_013.jpg)

STEP 13:
Thread the stripped end of the power cord through the plastic base.





### STEP 14 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_014.jpg)

STEP 14:
Attach the two power cord wires to the two AC ports on the PSU, one wire for each port.





### STEP 15 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_015.jpg)

STEP 15:
Attach the red emergency stop button to the keyhole on the plastic base. The main button slides in from the top after positioning the key correctly, and then the square metal ring and collar thread on from the bottom.





### STEP 16 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_016.jpg)
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_017.jpg)

STEP 16:
Check that your PSU is set to 115 V. (Use a small screwdriver to poke through the grate and flip the switch.) If set to 230 V, all green LEDs in the assembly will flicker when powered, and your setup will not function properly.



## How to Connect the Mach3 Control Pack to the CNC Machine
### STEP 17 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_017.jpg)

STEP 17:
Three grouped sets of 6-wires (left) and three long lengths of 4-wires (right) will be necessary to connect the Mach3 control pack to the three motors on the CNC machine. (You may cut this long length to fit your needs.)





### STEP 18 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_018.jpg)

STEP 18:
Strip each end of the 4-wires, and also remove a few inches of the outer white insulation so that you can maneuver each wire separately. Also, strip the ends of the red, yellow, brown, and pink wires in the groups of 6-wires.





### STEP 19 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_019.jpg)

STEP 19:
Now, you will need to do some slightly more dangerous work. Solder the set of 6-wires to the 4-wires. Remember to wear safety glasses and to clear your work area of possibly flammable materials.


Here are the following connections you’ll need to make. We will not be using the black and white wires on the 6-wire (motor) side.

|     **6-Wires**   |**4-Wires**  |  **Stepper Motor Ports**        |
| ----------------------- | --------------------- | ------------------| 
|Red|Red|A+|
|Brown|Black|B+|
|Yellow|Green|A-|
|Pink|White|B-|





### STEP 20 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_020.jpg)

STEP 20:
Cover the soldered joints with insulation. Here, we have added heat wrap to protect the joints.





### STEP 21 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_023.jpg)

STEP 21:
Attach the other end of the 4-wires to the drivers. In this configuration, the green wire is attached to the B- port, red to B+, white to A-, and black to A+.





### STEP 22 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_023.jpg)

STEP 22:
Connect the plug holding the 6-wires together into the port on the appropriate motor on the CNC machine.





### STEP 23 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_024.jpg)

STEP 23:
To connect the control pack to a computer, you will need a 25 pin D-sub (DB-25) parallel cable and a double USB cord. Both the DB-25 cable and USB cord must be connected BEFORE plugging in the PSU cord to a power outlet. 

**IMPORTANT: To prevent damage to your control pack, the power must be OFF before connecting/disconnecting the breakout board to the computer.**




**How to Set Up the Mach3 Program**
### STEP 24 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_025.jpg)

STEP 24:
Start up Mach3.




### STEP 25 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_026.jpg)

STEP 25:
If you have a profile already, you can select it here. Otherwise, you can create a new profile (with the settings in the following steps).





### STEP 26 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_027.jpg)

STEP 26:
This is the main Mach3 page.





### STEP 27 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_028.jpg)

STEP 27:
In the upper left hand corner, click the Config tab, and select Ports and Pins.





### STEP 28 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_029.jpg)

STEP 28:
Select the Motor Outputs tab, and copy the above settings. Later on, if your motors move in the opposite direction, you can return to this page and click on the Dir LowActive check mark or x for the axis that is moving in the wrong direction.





### STEP 29 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_030.jpg)

STEP 29:
Now select the Input Signals tab and verify that your settings match the ones in screenshot.





### STEP 30 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_031.jpg)

STEP 30:
Scroll down until you see the E-stop signal and copy the above settings for it.





### STEP 31 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/Preassembled_Mach3_Setup_032.jpg)

STEP 31:
Finally, select the Output Signals tab and copy the above settings. Then you can click Apply and OK. Now you should have the proper settings for running Mach3. 



**About EStop (Mushroom button) Installation**
We leave the E-Stop button not wired. You will have a few options to use E-Stop in your particular case.

Option One: Use EStop to cut off the main 12V DC power to all stepper driver board. In this case, you will need to add the E-Stop as a switch between the power supply unit 12V positive terminal and all stepper driver power input positive terminals. You will need some extra wires to make the connection easier.

Option Two: You can also use EStop as a button to give breakout board a EStop signal. For example, you have pin 10 on the breakout board defined as EStop in Mach3 config. You can put EStop switch between breakout ground pin and Pin 10.
We will suggest using EStop switch to cut off the 12V DC power to drivers, so that it will for sure to stop any motor movement instantly.