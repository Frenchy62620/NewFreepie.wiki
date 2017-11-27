# **TO REWRITE because the new syntax is easier to understand....**

The new version of Freepie gives the possibility to write script in file and then execute it in mode differed.
Its very interesting, for example, to create statup sequence for any plane..., or init file to put some settings..

If more commands on a line, <**!**> is the separator (dont forget to use double quotes when space is necessary

general syntax:

commands:<br>
you have to use double quotes if needed<br>
<<say:>>, <<said:>> and <<reco:>> exclusively with plugin Speech<br> 
```<reco:> indicates the percentage of speech recognition asked, default value is 90```<br>
ope: is used to define an operand see below in text<br>
cmd: act: wat: exclusively with plugin dcs<br>
```<wat:> indicates the time to wait in ms before each new action see below DCS```<br>
lbl: could be used for each test, if test is true go to *label<br>

flags:<br>
+idle checks the speaker is not busy, +idle avoid to interrupt the speaker <br>
+down means push for all types of buttons (josytick, mouse..) or for key<br>
+up is the opposite to +down<br>
+press means pressed, in fact the first time the key or button is down<br>
+rel is the opposite to +press, the first time the key or button is up<br>
+act means the action to do, down or/and up for plugin Vjoy, Keyboard, mouse<br>
+clik1 and clik2 are used to indicate single or double click for button or key<br>
+on and +off are used eclusively with DCS plugin (on/off dcs commands)



**For speech plugin, the principal command is S:**

S said:"texttosay" [reco:% de reco asked] [lbl:*etiq]<br>
S say:"texttosay" [+idle] [+end]<br>

examples:  <br>    
* S say:hello       //say hello even already speaking
* S say:hello!S say:"your welcome" +idle       //say "your welcome" but wait end of speaking of previous word (+idle)
* S say:hello +end!S say:"your welcome"        //same thing than previous but with +end
* S say:hello!S say:"your welcome" +idle +end  //you could mix both
* S said:"hello Terry" lbl:*terry_yop          //wait said true and goes to label *terry_yop

**For beep plugin, the principal command is B (bip!)**

Bfrequency[.duration],   the default value for duration is 300ms

* B1000       //beep with a frequency 1000hz, duration 300ms
* B300.1000   //beep with a frequency 300hz, duration 1000ms or 1sec

**For Wait plugin, the principal command is T  (tempo)**
* T10000!B1000       //wait 10s before beep action (time in ms)

**For Mouse plugin, the principal command is M**

M but:numbutton0[, numbutton1,...] [+act] [+down] [+up] [+press] [+rel] [lbl:*etiq]

<but:> one or more buttons of mouse to test and wait the right position or to set down / up<br>
<+act> means action, the fact to down or up the key, no test<br>
<+down> wait or act the down action<br>
<+up> wait or act the up action<br>
<+press> wait the button pressed (only one button)  <lbl:> could be used else next action<br>
<+rel> wait the button released (only one button) <lbl:> could be used else next action<br>

M but:2 +act +down!B300!M but:2 +act +up   // set down button 2 (midle but) then bip and finally set up it
M but:0 +up!B300         // wait the button 0 down then bip
M but:2 +press lbl:*next   // wait the button 2 pressed and go to label *next
*next!B300

**For Joystick plugin, the principal command is Jx, where x is ID_SCRIPT of joystick**

Jx but:numbutton0[, numbutton1,...] [axe:0 or 1 ...] [ope:] [lbl:*etiq] [+down] [+up] [+press] [+rel] [clik1] [clik2]

<but:> one or more buttons of joystick to test and wait the right position<br>
<axe:> value of axis always used with [ope:], see below 
<+down> wait the down action<br>
<+up> wait the up action<br>
<+press> wait the button pressed (only one button)  <lbl:> could be used else next action<br>
<+rel> wait the button released (only one button) <lbl:> could be used else next action<br>

<but:> and <axe:> are mutually exclusive

* JPx //wait the button num 28 of joy1 is pressed to continue next action     JP1;28!B0;1000
* JRx //wait the button num 28 of joy1 is released to continue next action    JR1;28!B0;1000
* JXx //wait the value of {axis 1 of joy 1} >= 5000 and continue (beep)   JX1;1:>=:5000!B0;1000<br>
                      the formulation of command is: JX{ID_SCRIPT}:numAxis:operande:value<br>

**value of NumAxis:**_________________________________________**value of Operande:**
```
                0 X                                           == (equal)
                1 Y                                           <> (not equal)
                2 Z                                           >  (> 0)
                3 RotationX                                   >= (>= 0)
                4 RotationY                                   <  (< 0)
                5 RotationZ                                   <= (<= 0)
                6 Sliders[0]
                7 Sliders[1]
```
**For DCS plugin, the principal command is D**<br>
You have to be connected with DCS via DCS-BIOS 
* D cmd:"CDU_SYS 1"             // send only onecommand to DCS
* D cmd:"CDU_SYS 1,CDU_A 1"     // send more commands to DCS

Syntax:
```
DX;CDU_SYS 1
```
* DW             // send group of commands (same category) to DCS    
Syntax: 3 types 
```
D cmd:CDU act:"SYS 1,LSK_3R 1" wat:300 is equal to D cmd:"CDU_SYS 1"!T300!D cmd:"CDU_LSK_3R 1"!T300
D cmd:CDU_SYS wat:300 +on is equal to D cmd:"CDU_SYS 1"!T300
D cmd:CDU_SYS +off is equal to D cmd:"CDU_SYS 0"
D cmd:CDU_SYS wat:300 +on +off is equal to D cmd:"CDU_SYS 1"!T300!D cmd:"CDU_SYS 0"!T300

DW;CDU_SYS              equivalent to: (default waiting is 300ms)
      T0;300!DX;CDU_SYS 1!T0;300!DX;CDU_SYS 0
Dw;CDU_SYS:500          equivalent to: (change waiting to 500ms)
      T0;300!DX;CDU_SYS 1!T0;500!DX;CDU_SYS 0 
DW;CDU_:500:SYS:LSK_3R  equivalent to: (category CDU_ and waiting to 500ms)
      T0;300!DX;CDU_SYS 1!T0;500!DX;CDU_SYS 0!T0;500!CDU_LSK_3R 1!T0;500!CDU_LSK_3R 0
```
* DR             // play with rotator (2 types: DEC/INC move and direct move)
Syntax: 2 types
```
sample of batch (direct move):

# for DCS A-10C
# UHF [2,3,A][0-9][0-9].[0-9][0,25,50,75]  -> (3.3 or abc.def)
SW;set UHF frequency        
C0!KD;78:79!KK5!KH;100!KU;79:78	# wait Enter up LeftShift = 78 LeftWindowsKey = 79
DU;0:UHF_100MHZ_SEL:3.3:0.1:2,3,A          # a  = 2 or 3 or A
DU;0:UHF_10MHZ_SEL:3.3:1.1:0-9             # b  = 0 to 9        
DU;0:UHF_1MHZ_SEL:3.3:2.1:0-9              # c  = 0 to 9 
DU;0:UHF_POINT1MHZ_SEL:3.3:3.1:0-9         # d  = 0 to 9 
DU;0:UHF_POINT25_SEL:3.3:4.2:00,25,50,75   # ef = 00 or 25 or 50 or 75
SX;end

3.3 is the format of rotator
 a -> 0.1 is car at position 0, length = 1 car (2 or 3 or A) 
 b -> 1.1 is car at position 1, length = 1 car (0 to 9)
ef -> 4.2 is car at position 4, length = 2 car (00 or 25 or 50 or 75) 

sample of batch (DEC/INC move):

# for DCS A-10C
# VHF_AM [3-15][0-9].[0-9][0,25,50,75]  -> (3.3 or abc.def)
SW;set VHF_AM frequency        
C0!KD;78:79!KK1!KH;100!KU;79:78	# wait Enter up LeftShift = 78 LeftWindowsKey = 79
DR;4494,15,0:VHFAM_FREQ1:3.3:0.2:3-15               # ab = 0 to 15
DR;4494,240,4:VHFAM_FREQ2:3.3:2.1:0-9               # c  = 0 to 9
DR;4494,3840,8:VHFAM_FREQ3:3.3:3.1:0-9              # d  = 0 to 9
DR;4494,28672,12:VHFAM_FREQ4:3.3:4.2:0,25,50,75     # ef = 00 or 25 or 50 or 75
SX;end
```
* DF             // to do
* DO             // to do

***

***
