**Linked to KeyboardAndMouse Plugin, command: I**
***

INPUTS: you could mix name of keys or button with integer value (see Keys page in Wiki)<br>
+DOWN pushed<br>
+UP   released<br>
XY: position of mouse pointer (X, Y)

    // **** TEST actions ****
    I TEST INPUTS:RightShift,Middle,59 +DOWN      test Rshift, F1(59), Middle but pushed
    I TEST INPUTS:RightShift,Middle,59 +UP        test released
    I TEST INPUTS:RightShift,Middle,59 +DOWN +UP  test pushed then released
    I TEST XY:0,100                               test 0 < Mouse X < 100
    I TEST XY:,,0,100                             test 0 < Mouse Y < 100
    I TEST XY:0,100,0,100                         test 0 < Mouse X < 100 and
                                                       0 < Mouse Y < 100
    If resolution of screen is x = 1920, y = 1080)
    Top Left of screen is (x = 0, y = 0)
    Top Right of screen is (x = 1920, y = 0)
    Bottom Left of screen is (x = 0, y = 1080)  
    Bottom Right of screen is (x = 1920, y = 1080)

    Sample code:
    I TEST XY:0,100,0,100 INPUTS:X1 +DOWN         Beep action will be performed when
    B 300,300                                     0 < Mouse X and Y < 100 and 
                                                  X1 button is pushed

    // **** SET actions ****
    I SET INPUTS:RightShift,A +DOWN               set Rshift and A down
    I SET INPUTS:RightShift,A +DOWN +UP           push and release the keys

    // **** GET or SGET actions (Keys to Buffer)****
    I GET INPUTS:RightShift +TOGGLE                   Use RightShift like a Toggle
    I GET INPUTS:RightShift
    I GET INPUTS:RightShift,A CHOICE:1,"text0,text1"  Use the result as a Menu Choice
          text0 is the text said when 0 is pressed
          text1 is the text said when 1 is pressed
          when numpadEnter is pressed, the program goes to *0 or *1
          syntax CHOICE:max value accepted,"text choice 0, and so on..."
          The Keys authorized are " ABCDEFGHIJKLMNOPQRSTUVWXYZ"
          from Numpad are "0123456789.-+"
          from Numpad "*" read the value of Buffer
          the Key "Home" clears the Buffer
          the Key "Insert" add a separator ";" to the Buffer (for multivalues)   
          the Key "Delete" erases the last character of Buffer  
    
    I GET INPUTS:RightShift +TOGGLE      is same action than:
    I SET INPUTS:RightShift +DOWN +UP
    I SGET                
    I SET INPUTS:RightShift +DOWN +UP

    I GET INPUTS:RightShift              is same action than:
    I SET INPUTS:RightShift +DOWN
    I SGET INPUTS:RightShift
    I SET INPUTS:RightShift +UP

    I GET INPUTS:RightShift CHOICE:2,"text0,text1,text2" is same action than:
    I SET INPUTS:RightShift +DOWN
    I SGET  INPUTS:RightShift CHOICE:2,"text0,text1,text2"
    I SET INPUTS:RightShift +UP
    G {0}