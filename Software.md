# Files
## LEDReader
The Arduino program that controls the LEDs.  Receives serial input for which LEDs to update.

## SerialCom
A python program that uses pyserial to communicate to the Arduino.

## LEDController
Contains information about the color of each LED and sends info over to the Arduino using SerialCom.

## LEDPlayer
Stores additional information about each LED and how to update it.  Additional information includes update values for patterns such as glow or spiral.  The class can also play event files for a sequence of patterns and music.

## LEDInterface
A text based interface for controlling the LEDs.  Makes calls to LEDPlayer to open event files, set LEDs and apply patterns.