The new version of Freepie gives the possibility to write script in file and then execute it in mode differed.
Its very interesting, for example, to create statup sequence for any plane..., or init file to put some settings..

The syntax is  command;param, param,..., if more commands on a line, ! is the separator

### For speech plugin, the principal command is S
* SY       //Say hello -> SY;hello
* SW       //wait speaking off before speech.say  SY;hello!SW;hello again
* SE       //wait speaking false         SY;hello!SE!SY;hello again
* SX       // SX;text   => equal to SW;text!SE
* SS       //wait said(text)

For beep plugin, the principal command is B
B0       //beep with a frequency 4000hz  -> B0;4000   (duration is always 300ms)

For Wait plugin, the principal command is T  (tempo) 
T0       //wait 10s before beep action -> T0;10000!B0;1000