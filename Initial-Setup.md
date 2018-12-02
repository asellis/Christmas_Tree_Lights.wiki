## Overview
This page is about setting up the project for use.
## Hardware
Please refer to the [hardware page](https://github.com/asellis/Christmas_Tree_Lights/wiki/Hardware).
## Software
### Prerequisites and Libraries required
* Python 3
  * VLC Python Library for playing songs (python-vlc)
  * pyserial for sending data to Arduino (pyserial)
* Arduino IDE
  * [FastLED](https://github.com/FastLED/FastLED) library (included in repository)

The python libraries can be installed using pip on the arguments in the parenthesis.
In the Arduino IDE select the FastLED library zip file to include.

### Setting up Arduino (Will change in an update)
The Arduino file is called LEDReader (found in its own folder).  Right now it is setup for 3 strands of 100 lights.  There are 3 places to check and make edits for your setup.  The first is at the top where Strand1, 2, 3 are defined.  You can add, remove, or change the number of LEDs in the strand here.  You will also need to change NUM_LEDS defined right above the strands if using something other than 300 LEDs.

The second place to check is in the setup function a little bellow the top.  LEDs are added to the FastLED library by selecting the type of LED (replace WS2811) and the pin (currently set to 11,12,13).  The pin needs to have pwm and you need the FastLED.addLeds command for each pin used.  The parameters are the Strands defined earlier and the number of LEDs in them.

The last place to check is in the setLED function.  This function puts the data received from the python code into each strand and may need editing based on the strands you have used.  This will likely be modified in an update.

One last note: while in the Arduino IDE check under tools->port.  The python code requires the port for connecting to.

### Python Program
The file you will mostly run is LEDInterface.py.  It first reads from loadInfo.txt for the setup where you can specify the Arduino port and layers on the tree.  Commands can be added to this file including play which loads an event file from the main directory or demo which loads an event file from PremadeEvents folder.  The interface is still under development and features may change.

Tree layers are made by inputting the beginning of each layer on the tree.  A layer is a complete wrapping around the tree.  Using layers is explained further in the Check out [Making Events](https://github.com/asellis/Christmas_Tree_Lights/wiki/Making-Events) page.

Check out [Making Events](https://github.com/asellis/Christmas_Tree_Lights/wiki/Making-Events) and [Patterns and Parrameters](https://github.com/asellis/Christmas_Tree_Lights/wiki/Patterns-and-Parameteters) for making event files.