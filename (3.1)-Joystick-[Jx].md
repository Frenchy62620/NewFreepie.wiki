**Linked to Joystick Plugin, command: J**
***

BUTTONS: List of buttons with ',' as separator<br>
+DOWN test if buttons are down<br>
+UP   test if buttons are up<br>
TEST: condition to test Axe of stick<br>
AXE:  the id of Axe to test (see: [Joy.log file](https://github.com/Frenchy62620/NewFreepie/wiki#joylog))

    // **** TEST actions ****
    J1 BUTTONS:0,1 +DOWN          test if buttons 0 and 1 are down
    J1 BUTTONS:0,1 +UP            test if buttons 0 and 1 are up
    J1 BUTTONS:0,1 +UP +DOWN +UP  test buttons 0 and 1 are down then up
    J1 AXE:0 TEST:<,500           test if value of Axe with id 0 is < 500


