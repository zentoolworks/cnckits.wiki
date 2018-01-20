
#Mach3 CNC Setup For ZenToolworks
## Steps
* [Load Predefined Configuration File](#Load-Predefined-Configuration-File)
## Load Predefined Configuration File

|Step Number|Image|Description|
|:---:|:---:|---|
|1-1|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_rnylmUQ5.jpg "Logo Title Text 1")|After install, you <br>should see Mach3 <br>Shortcuts created on <br>your desktop. We are <br>going to use Mach3Load <br>to start the program. |
|1-2|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_LkS9nFct.jpg "Logo Title Text 1")|By default, Mach3 <br>program will be <br>installed under c:\mach3 <br>folder. After you <br>download the <br>configration file from <br>our website, put that <br>file (such as <br>ztwbreakout.xml) under <br>this folder. Mach3 will <br>look into this folder <br>for preconfigured <br>profiles during startup. |
|1-3|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_Mwyuls2y.jpg "Logo Title Text 1")|Mach3 will start with a <br>profile select dialog <br>box. Search for the <br>profile you are looking <br>for here. |
|1-4|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_oQ7BfHAC.jpg "Logo Title Text 1")|We will choose the <br>proper profile, in this <br>case ztwbreakout1. |
|1-5|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_wNnhqY7E.jpg "Logo Title Text 1")|If you have USB <br>converter and its <br>associated library <br>installed, Mach3 will <br>ask you to choose <br>communication method. If <br>you are using normal <br>printer parallel port, <br>just select "Normal <br>Printer Port Operation" |
|1-6|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_bWpeQwmF.jpg "Logo Title Text 1")|This is the Mach3 user <br>interface will look like <br>after start. |
|1-7|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_hw1LgULK.jpg "Logo Title Text 1")|Select "Config" from the <br>top main menu to verify <br>the configuration. |
|1-8|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_gzgJ8MWa.jpg "Logo Title Text 1")|The configuration dialog <br>box will show up. |
|1-9|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_DIIRraap.jpg "Logo Title Text 1")|Select Motor Outputs Tab <br>to verify the pins and <br>ports for sending out <br>stepper motor signals. |
|1-10|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_nXClhgka.jpg "Logo Title Text 1")|Select "Input Signals" <br>to verify all inputs <br>pins and ports. Those <br>are used for receiving <br>switch signals such as <br>limit, home and <br>emergency stop. |
|1-11|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_GbqsVBEx.jpg "Logo Title Text 1")|Scroll down you will see <br>input pin and port <br>configuration for <br>"Probe" and "EStop". <br>Here as shown in the <br>picture, we are using <br>pin 10 for EStop input. |
|1-12|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_7RBten5z.jpg "Logo Title Text 1")|Under "Output Signals", <br>we define the output pin <br>and port. Output signals <br>used to control <br>something like spindle. <br>In the picture, we are <br>showing that we use pin <br>16 and port1 as an <br>output signal. We will <br>configure our spindle <br>control using output #1 <br>later. |
|1-13|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_emzDCzCD.jpg "Logo Title Text 1")|Under spinde setup tab, <br>we see that output #1 is <br>used to control the <br>spindle. |
|1-14|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_NDM8AlhO.jpg "Logo Title Text 1")|Now, when we have the <br>breakout board connected <br>to the computer, we can <br>test those signals to <br>make sure the <br>configurations are all <br>correct. |
|1-15|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_NIxFmHNv.jpg "Logo Title Text 1")|Click on Spindle Toggle <br>button, you should be <br>able to hear the click <br>sound from the Spindle <br>Relay on the breakout <br>board. This is the first <br>signal that indicates <br>the wiring between the <br>breakout board and <br>computer is correct and <br>the communication <br>channel has been <br>established. |
|1-16|![alt text](http://archive.zencnc.com/images/3LYaVOdE/WOeR4Lit_gttZoTue.jpg "Logo Title Text 1")|If you connect terminal <br>GND and Pin 10, you will <br>see that the emergency <br>stop signal gets <br>triggered. |