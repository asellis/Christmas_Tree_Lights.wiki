## The event file
Event files let you play a sequence of patterns and can be paired with music.  Each line must have its fields separated by tabs and parameters by spaces.  Lines are set up in the form Time, Command, LEDs and Parameters.

The first line can denote a song file which will be played (see "We_Wish_you_A_Merry_Xmas.txt" for example).  The file must include the Time Command LEDs and Parameters header (this may change later).

### Time
Time is in seconds, however the decimal place can be used to denote times smaller than a second.  The frame rate is only about 20 seconds, so keep than in mind when scheduling events.

### Command
This field is for choosing a pattern, clearing the LEDs or stop playing.  Commands can be found in the [Patterns and Parrameters](https://github.com/asellis/Christmas_Tree_Lights/wiki/Patterns-and-Parameteters) page.

### LEDs
The LEDs column denotes the layer in which the command will take effect.  Every setup will have the all layer.  If layers are set, they start at 0 until the last specified layer.  In addition, when layers are specified their is a q1, q2, q3, q4 layer which tries to split the tree into quarters.

### Parameters
Specific to each command.  View [Patterns and Parrameters](https://github.com/asellis/Christmas_Tree_Lights/wiki/Patterns-and-Parameteters) for more info.