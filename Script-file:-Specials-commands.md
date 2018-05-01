Somme specials commands exist without linked to a plugin:

T, G, C and L<br><br>

    // **** T <time in ms> ****
    T 200!B 300,300                wait 200ms before to execute Beep action

    // **** G <*etiq> ****
    G *1!B 300,300                Goto *1 dont execute the B 300,300,
    *1!B 300,1000                 but execute the B 300,1000

    // **** C [+BUFFER] [LBL:etiqdeb,etiqend] [TXT:"txt1,text2,.."] ****
    C +BUFFER                            Clear Buffer
    C LBL:*deb,*end                      Remove all commands from *deb to *end
    C TXT:"text1,text2"                  Put text1;text2 in Buffer       
    C LBL:*deb,*end TXT:"text1,text2"    You could mix more actions

    // **** L FILE:nameofCommandFile[, nameofSection] ****
    L FILE:test.txt,BEGIN         Insert commands from File test.txt
    B 300,1000                    only inside Section BEGIN


    #*******************START_SECTION OPEN_RADIOS
    L FILE:A-10C_radio.txt,OPEN_VHF_AM
    S SAY:"communication. ready" +IDLE +END
    #*******************END_SECTION OPEN_RADIOS

    #*******************FILE  test.txt
    #*******************START_SECTION OPEN_VHF_AM
    S SAY:"we are in section OPEN_VHF_AM" +IDLE +END
    #*******************END_SECTION OPEN_VHF_AM