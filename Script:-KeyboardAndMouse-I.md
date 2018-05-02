**Linked to KeyboardAndMouse Plugin**
***

INPUTS: you could mix name of keys or button with integer value (see Keys page in Wiki)
+DOWN pushed
+UP   released

    // **** TEST actions ****
    I TEST INPUTS:RightShift,Middle,59 +DOWN      wait Rshift, F1(59), Middle but pushed
    I TEST INPUTS:RightShift,Middle,59 +UP        wait released
    I TEST INPUTS:RightShift,Middle,59 +DOWN +UP  wait pushed then released
    I TEST XY:0 COND:  wait pushed then released
    // **** G <*etiq> ****
    G *1!B 300,300                Goto *1 dont execute the B 300,300,
    *1!B 300,1000                 but execute the B 300,1000
