Welcome to the NewFreepie wiki!

Informations:
# **1) Common functions**

Some functions are common to plugin (the most)

**getDown**, test if objet is pressed or pushed<br>
**getPressed**, test if state's objet changes (from False to True) so the result is true only one time<br>
**getReleased**, test if state's objet changes (from True to False) so the result is true only one time<br>
**getHeldDown**, test if objet when true, joins some values of time<br>
**getHeldDownStop**, following the programmation, you need to kill the HeldDown action<br>
**getRepeat**, send True every lapse of time defined (just inside var plugin)<br>

sample of python script
```
# beginning script
# syntax getHeldDown(objet, nbvalue, value1[, value2,..., value9])   
#                       nbvalue: min = 1, max = 9
# when objet is true the time is recorded
# when timelapse is between 0 and value1, the result is 10
# when timelapse is between value1 and value2, the result is 11
# ...
# when timelapse is greater then value9, the result is 19
# 
# if you test getHelDown and the state of objet goes to False, 
#          you have the same value minus 10
# you could choose either to test intermediary values ou final value, 
#          following your programmation
#
if starting:
	action = False
        menu = -1
        bip = -1
if action:
	if keyboard.getHeldDown(Key.E, 1, 4000) == 11:
		keyboard.setKey(Key.E, False)
		keyboard.getHeldDownStop(Key.E)
		action = False
else:
	if speech.said("other"):
		keyboard.setPressed(Key.E)
	if speech.said("action"):
		action = True
		keyboard.setKey(Key.E, True)

z = keyboard.getHeldDown(Key.C, 2, 2000)
if z > 10 and bip <> z:
	bip = z
	beep.play(300, 300)

if 0 <= z <= 2:
	menu = z
diagnostics.watch(menu)

#test repeat, when V is down, beep every sec
a = keyboard.getDown(Key.V)

if var.getRepeat(a, 1000):
	beep.play(300, 300)
# end script
```

<a name="joylog">
when you use joystick(s), a log file (joy.log) is written in folder files_freepie/joysticks

```xml
<?xml version="1.0" encoding="utf-8"?>
<Devices>
  <Joysticks_Connected NBR="4">
    <IDENT id="0" Name="vJoy Device" />
    <IDENT id="1" Name="Joystick - HOTAS Warthog" />
    <IDENT id="2" Name="Throttle - HOTAS Warthog" />
    <IDENT id="3" Name="USB  ADAPTOR" />
  </Joysticks_Connected>
  <Joystick_Name ID_SCRIPT="0">vJoy Device</Joystick_Name>
  <Joystick_Char Buttons="128" Axis="8" POV="4">
    <AXIS Id="2" MinVal="0" MaxVal="65535">Axe X</AXIS>
    <AXIS Id="258" MinVal="0" MaxVal="65535">Axe Y</AXIS>
    <AXIS Id="514" MinVal="0" MaxVal="65535">Axe Z</AXIS>
    <AXIS Id="770" MinVal="0" MaxVal="65535">Rotation X</AXIS>
    <AXIS Id="1026" MinVal="0" MaxVal="65535">Rotation Y</AXIS>
    <AXIS Id="1282" MinVal="0" MaxVal="65535">Rotation Z</AXIS>
    <AXIS Id="1538" MinVal="0" MaxVal="65535">Curseur</AXIS>
    <AXIS Id="1794" MinVal="0" MaxVal="65535">Cadran</AXIS>
  </Joystick_Char>
  <Joystick_Name ID_SCRIPT="1">Joystick - HOTAS Warthog</Joystick_Name>
  <Joystick_Char Buttons="19" Axis="2" POV="1">
    <AXIS Id="2" MinVal="0" MaxVal="65535">Axe X</AXIS>
    <AXIS Id="258" MinVal="0" MaxVal="65535">Axe Y</AXIS>
  </Joystick_Char>
  <Joystick_Name ID_SCRIPT="2">Throttle - HOTAS Warthog</Joystick_Name>
  <Joystick_Char Buttons="32" Axis="5" POV="1">
    <AXIS Id="2" MinVal="0" MaxVal="65535">Axe X</AXIS>
    <AXIS Id="258" MinVal="0" MaxVal="65535">Axe Y</AXIS>
    <AXIS Id="514" MinVal="0" MaxVal="65535">Curseur</AXIS>
    <AXIS Id="1282" MinVal="0" MaxVal="65535">Rotation Z</AXIS>
    <AXIS Id="1538" MinVal="0" MaxVal="65535">Axe Z</AXIS>
  </Joystick_Char>
</Devices>
```
so you could see name of joy, number of pov, number of buttons, 
number and name of Axis and for each Axis id, Min and Max value...

to identify a joystick in a python script, you have 3 solutions:
1) use the formulation joystick[id] -> you have to use the id from xml file joy.log<br>
      (see Joysticks_Connected)
2) use the formulation with the name of joy joystick["T.16000M"] or joystick["T.16000M", 0] and joystick["T.16000M", 1], if you have same name for more joysticks
3) inside batch file you could use the command 'Jx ...'
where x is the ID_SCRIPT from log file (there is no reason id = ID_SCRIPT, that depends how you write your python script and what formulation you are using)

So for each joystick, you have 2 identification numbers, one for python, directly inside script and another for batch file (see [Script file page](https://github.com/Frenchy62620/NewFreepie/wiki/Script-file:-Syntax#Top)) 

Inside the python Script, for me, the best formulation is the second:
```
# Sample script using the second formulation
if starting:
	system.setThreadTiming(TimingTypes.HighresSystemTimer)
	system.threadExecutionInterval = 30
	j = joystick["Joystick - HOTAS Warthog"]
	t = joystick["Throttle - HOTAS Warthog"]
	s = joystick["USB  ADAPTOR"]
```
Its easier to link variable with the Joystick...

then you have to deal with the plugin joystick to associate each axis with:
```
    int x
    int y
    int z
    int xRotation
    int yRotation
    int zRotation
    int[] sliders (sliders[0] and sliders[1])
```