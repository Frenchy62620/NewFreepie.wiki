       // *************** Pressed **************************************************************
        bool getPressedBip(bool value, int frequency, int duration, string indexer)
        bool getPressedSound(bool value, int id)
        bool getPressedSound(bool value, string audio)
        bool getPressed(bool value)

        // *************** Released **************************************************************
        bool getReleasedBip(bool value, int frequency, int duration)
        bool getReleasedSound(bool value, int id)
        bool getReleased(bool value)
        List<bool> getStates(bool value, int state /* 1 down 2 Pressed, 4 Released */, string indexer)

        // *************** sglClicked **************************************************************
        bool sglClicked(bool value)
        bool sglClickedBip(bool value, int frequency, int duration)

        // *************** dblClicked **************************************************************        
        bool dblClickedBip(bool value, int frequency, int duration)
        bool dblClicked(bool value)
        bool getClicked(bool value, bool doubleclick)

        // *************** heldDown **************************************************************
        bool heldDown(bool value, int lapse)

        // *************** repeat **************************************************************
        bool repeat(bool value, int lapse, string indexer)

        void wait(int time)

        // *************** change value duration sglClick ****************************************
        int lapseSingleClick

        // *************** call command file ****************************************
        void sendCommand(string command, string section = "", int priority = 0)

        // *************** send command to python script ********************************
        bool existCommand()
        string Cmd

