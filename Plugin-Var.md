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


        public void wait(int time)
        {
            Thread.Sleep(time);
        }

        // *************** change value duration sglClick ****************************************
        int lapseSingleClick

        // *************** call command file ****************************************
        public void sendCommand(string command, string section = "", int priority = 0)
        {
            plugin.SendCommand(command, section, priority);
        }
        // *************** send command to python script ********************************
        public bool existCommand()
        {
            if (Gx.subcmd1 != 'L' || Gx.cmd != 'K') return false;
            return true;
        }
        public string Cmd
        {
            get
            {
                var cmd = Gx.wd[1];
                Gx.NextAction();
                return cmd;
            }
}