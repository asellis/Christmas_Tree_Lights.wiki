# Overview
This page lists all the patterns and parameters.  For an event file, the command would go under the command column and parameters under the parameters column.  Separate parameters by a single space in the events file.  If a parameter listing has an "=", then the "=" is also required to be in the event file without any spaces, however different parameters are still separated by spaces.  You do not have to include all the parameters in the event file, only include the ones you choose to use.

A note on LED colors: Values range from 0 to 255 for each of Red, Green and Blue.

## Note on Layers
The LEDs column in the events file specifies a layer.  Layers can be added to the LEDPlayer, most easily by setting up in the loadInfo.txt file in the root directory of the repository.  Layer "all" will always be defined and apply the command to the entire tree.  layers are split into numbers from 0 to whatever the highest level you have.  You can add multiple layers together with the "+", just make sure there are no spaces.

If layers are specified layers q1, q2, q3, q4 will be defined as the 4 quarters of the tree.  This only works well if the layers are well placed.

## Set Pattern
#### Description:
Sets a pattern of LED colors.  i.e. if (100,0,0) (0,100,0) will do Red then Green then Red again etc. Can have any length of pattern.
#### Command:
setPattern
#### Parameters:
(R,G,B) (R,G,B) ...

## Glow
#### Description:
Makes the selected LEDs glow.  The LEDs become bright and then fade.
#### Command:
glow
### Parameters:
amount=# -The value amount to change the LED each cycle.  Don't use if setting cycleDuration

minValue=# - The minimum value the max LED color can be

maxValue=# - The max value the max LED color can be

stopAt=# - Stop after # cycles

cycleDuration=# - The duration for each cycle (don't set amount)

valueStart=-1,0,1 - The value to start the glow at.  -1 is current value and default, 0 is min, 1 is max (max does not currently work properly)

## Spiral
#### Description:
Spirals a color up or down the tree.
#### Command:
spiral
#### Parameters:
pattern=[(R,G,B),(R,G,B)...] - Will spiral the tree the first color, then the second and so on.

duration=# - Cycle duration for each spiral

stopAt=# - Spirals for # complete cycles

fill=True/False - Sets whether all the LEDs between jumps will change color.  Default is True.  If you only want the top LED to show then set this to False

reverse=False/True - Sets whether to spiral up or down the tree.  Default is False.  Spirals down the tree when set to True.

## Fade
#### Description:
Fades the selected LEDs to off.
#### Command:
fade
#### Parameters:
duration=# - Fades over # seconds.  Default is 1.

## Twinkle
#### Description:
Makes the LEDs twinkle.  Randomly selects LEDs to change.
#### Command:
twinkle
#### Parameters:
color=(R,G,B) - Sets the color of the twinkle (don't set amount)

amount=# - The percentage to change the LED color by i.e. 2 will double the LED value and make it appear brighter.

number=# - The number of LEDs to twinkle

twinkleDuration=# - How long between change in twinkle LEDs.  Default is 0.5 seconds.

## Other Commands
These commands you don't list any LED layer or parameters.

clear - Clears all LED commands and colors

reset - Stops playing and clears LEDs

stop - Stops playing