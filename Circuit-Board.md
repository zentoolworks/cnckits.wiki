**Tutorial on Machining a Circuit Board Using a CNC Machine**

### Introduction:
* For this tutorial we are going to take a design that we made from EAGLE, use PCB-GCode and Autoleveler software to load it into our ZEN Toolworks Mach 3 machine.  
* What we can do is then create circuit boards using our own designs with our very eyes.

### Materials Needed:
* CADSoft's EAGLE software
* PCB-GCode
* Autoleveler
* ZEN Toolworks CNC machine with Mach 3 driver package.
* ZEN Toolworks V-Shaped cutting bit.
* Blank circuit boards.

### Note:
* This tutorial is going to presume that you have either already followed the tutorial on Designing an Arduino shield or already have a design made from EAGLE.
* While we are using the ZEN Toolworks CNC machine with the Mach 3 driver package the principals that we are using should translate to similar CNC machines.

### Step 1:
* You need to attain the above programs, EAGLE, PCB-GCode and Autoleveller.
* EAGLE can be attained at: http://www.cadsoftusa.com/download-eagle/libraries-dev/
  * EAGLE is a paid software but you can get a Freeware version that only allows up to 2 layers, which is enough to do most hobby circuit designs.
* PCB-GCode can be attained  at: http://pcbgcode.org/read.php?12,803
  * PCB-GCode is completely free
* Autoleveller can be attained at: http://www.autoleveller.co.uk/download/
  * Autoleveller is also free for the previous version which we are using in this tutorial.
* For this tutorial you will need to have EAGLE and Autoleveller installed and the folder for the PCB-GCode unzipped in a location that is easy to find.


### STEP 2 
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image00.png)
(Step 2-1.bmp)
STEP 2: 
* First we need to open up EAGLE.
* For this tutorial we are going to use the circuit that was designed in EAGLE from our previous tutorial on designing an Arduino Shield in EAGLE.
* We open up the desired circuit board to work with.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image02.png)
(Step 2-2.bmp)
* Navigate to the desired circuit board and click open.  In this case this would be my own Test1a board.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image05.png)
(Step 2-3.bmp)
* Now our desired circuit should appear on our workspace.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image09.png)
(Step 2-4,bmp)

### STEP 3 
* We are going to need to use EAGLE to enforce design limitations.
* We do this by pressing the DRC button on the side panel.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image08.png)
(Step 3-1.bmp)
* We first click on the clearance tab.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image03.png)
(Step 3-2.bmp)
* Next we need to change all of the options to 15mil as this setting seems to work well with the tip we are using for our CNC machine.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image04.png)
(Step 3-3.bmp)


* Next you click “Check” to see what parts of your board are too close together.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image01.png)
(Step 3-4.bmp)




* You may get a list of errors like this:
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image07.png)
(Step 3-5.bmp)




* In which case you just need to adjust your circuit or have all of the wiring taken off using the Ripup command, followed by the stoplight button.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image06.png)
(Step 3-5.bmp)





* Next you just use autorouter again to rewire your circuit with the bigger leads.
* Be sure to run the DRC and check for errors once that comes up clear we can move on to our next step.

### STEP 4 

* Now we have to run the ULP setup.  The way we do this is to first click on the Run ULP button on the toolbar above our circuit design.
![](https://github.com/zentoolworks/cnckits/blob/master/doc/images/image10.png)
(Step 4-1,bmp)
* We then navigate to our folder where we up the PCB-GCode files and look for the one called pcb-gcode-setup.ulp