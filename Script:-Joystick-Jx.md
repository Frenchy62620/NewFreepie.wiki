**Linked to Joystick Plugin, command: J**
***

BUTTONS: List of buttons with ',' as separator<br>
+DOWN test if buttons are down<br>
+UP   test if buttons are up<br>
TEST: condition to test Axe of stick<br>
AXE:  the id of Axe to test (see: [Joy.log file](https://github.com/Frenchy62620/NewFreepie/wiki#joylog))

    // **** TEST actions ****
    I TEST INPUTS:RightShift,Middle,59 +DOWN      test Rshift, F1(59), Middle but pushed
    I TEST INPUTS:RightShift,Middle,59 +UP        test released
    I TEST INPUTS:RightShift,Middle,59 +DOWN +UP  test pushed then released
    I TEST XY:0,100                               test 0 < Mouse X < 100
    I TEST XY:,,0,100                             test 0 < Mouse Y < 100
    I TEST XY:0,100,0,100                         test 0 < Mouse X < 100 and
                                                       0 < Mouse Y < 100

