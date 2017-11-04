The new version of Freepie gives the possibility to write script in file and then execute it in mode differed.
Its very interesting, for example, to create statup sequence for any plane..., or init file to put some settings..

The syntax is  command;param, param,..., if more commands on a line, ! is the separator

**For speech plugin, the principal command is S, secondary Y, W, E, X, S**
* SY       //Say hello -> SY;hello
* SW       //wait speaking off before speech.say  SY;hello!SW;hello again
* SE       //wait speaking false         SY;hello!SE!SY;hello again
* SX       // SX;text   => equal to SW;text!SE
* SS       //wait said(text)

**For beep plugin, the principal command is B**
* B0       //beep with a frequency 4000hz  -> B0;4000   (duration is always 300ms)

**For Wait plugin, the principal command is T  (tempo)**
* T0       //wait 10s before beep action -> T0;10000!B0;1000

**For Mouse plugin, the principal command is M, secondary P, R**
* MP //wait the button num 0 is pressed to continue next action (beep)     MP;0!B0;1000
* MR //wait the button num 0 is released to continue next action (beep)    MR;0!B0;1000

**For Joystick plugin, the principal command is J, secondary P, R, E, X**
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
**For DCS plugin, the principal command is D, secondary X, W, F, R, O**
* DX             // send only onecommand to DCS  
Syntax:
```
DX;CDU_SYS 1
```
* DW             // send group of commands (same category) to DCS    
Syntax: 3 types 
```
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
sample of batch:

# UHF [2,3,A][0-9][0-9].[0-9][0,25,50,75] 225.000 to 399.975 -> (3.3)
SW;set UHF frequency        
C0!KD;78:79!KK5!KH;100!KU;79:78	# wait Enter up LeftShift = 78 LeftWindowsKey = 79
DU;0:UHF_100MHZ_SEL:3.3:0.1:2,3,A
DU;0:UHF_10MHZ_SEL:3.3:1.1:0-9
DU;0:UHF_1MHZ_SEL:3.3:2.1:0-9
DU;0:UHF_POINT1MHZ_SEL:3.3:3.1:0-9
DU;0:UHF_POINT25_SEL:3.3:4.2:00,25,50,75	
SX;end


Dw;CDU_SYS:500          equivalent to: (change waiting to 500ms)
      T0;300!DX;CDU_SYS 1!T0;500!DX;CDU_SYS 0 
DW;CDU_:500:SYS:LSK_3R  equivalent to: (category CDU_ and waiting to 500ms)
      T0;300!DX;CDU_SYS 1!T0;500!DX;CDU_SYS 0!T0;500!CDU_LSK_3R 1!T0;500!CDU_LSK_3R 0
```
* SX       // SX;text   => equal to SW;text!SE
* SS       //wait said(text)
