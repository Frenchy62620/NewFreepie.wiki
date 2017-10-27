Welcome to the NewFreepie wiki!

Informations:

when you use joystick(s), a log file (joy.log)is written in folder files_freepie/joysticks

```xml
<?xml version="1.0" encoding="utf-8"?>
<Devices>
  <Joystick_Name ID="1">Joystick - HOTAS Warthog</Joystick_Name>
  <Joystick_Char Buttons="19" Axis="2" POV="1">
    <AXIS Id="2" MinVal="0" MaxVal="65535">Axe X</AXIS>
    <AXIS Id="258" MinVal="0" MaxVal="65535">Axe Y</AXIS>
  </Joystick_Char>
  <Joystick_Name ID="4">Throttle - HOTAS Warthog</Joystick_Name>
  <Joystick_Char Buttons="32" Axis="5" POV="1">
    <AXIS Id="2" MinVal="0" MaxVal="65535">Axe X</AXIS>
    <AXIS Id="258" MinVal="0" MaxVal="65535">Axe Y</AXIS>
    <AXIS Id="514" MinVal="0" MaxVal="65535">Curseur</AXIS>
    <AXIS Id="1282" MinVal="0" MaxVal="65535">Rotation Z</AXIS>
    <AXIS Id="1538" MinVal="0" MaxVal="65535">Axe Z</AXIS>
  </Joystick_Char>
  <Joystick_Name ID="3">USB  ADAPTOR</Joystick_Name>
  <Joystick_Char Buttons="8" Axis="4" POV="1">
    <AXIS Id="2" MinVal="0" MaxVal="65535">Axe X</AXIS>
    <AXIS Id="258" MinVal="0" MaxVal="65535">Axe Y</AXIS>
    <AXIS Id="514" MinVal="0" MaxVal="65535">Curseur</AXIS>
    <AXIS Id="1282" MinVal="0" MaxVal="65535">Rotation Z</AXIS>
  </Joystick_Char>
</Devices>
```
so you could see name of joy, number of pov, number of buttons, 
number and name of Axis and for each Axis id, Min and Max value...

after you have to deal with the plugin joystick to associate each axis with
State.X, State.Y, State.ZState.RotationX;
                    break;
                case 4:
                    valueAxis = plugin.devices[Gx.subcmd2].State.RotationY;
                    break;
                case 5:
                    valueAxis = plugin.devices[Gx.subcmd2].State.RotationZ;
                    break;
                case 6:
                    valueAxis = plugin.devices[Gx.subcmd2].State.Sliders[0];
                    break;
                case 7:
                    valueAxis = plugin.devices[Gx.subcmd2].State.Sliders[1];