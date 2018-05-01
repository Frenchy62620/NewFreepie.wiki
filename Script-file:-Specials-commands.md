Some specials commands exist without needed to be linked to a plugin:

**T, G, C and L**
***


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

    #***** SAMPLE *******FILE  test.txt
    B 300,500
    #*******************START_SECTION BEGIN
    S SAY:"we are in section BEGIN" +IDLE +END
    B 300,300
    #*******************END_SECTION BEGIN
    #*******************START_SECTION OPEN_RADIOS
    S SAY:"communication. ready" +IDLE +END
    #*******************END_SECTION OPEN_RADIOS

    After the command L FILE:test.txt,BEGIN, the list of commands are:

    S SAY:"we are in section BEGIN" +IDLE +END
    B 300,300
    B 300,1000                    