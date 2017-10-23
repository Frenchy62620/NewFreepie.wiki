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

        // *************** single or double Clicked **************************************************        
        bool getClicked(bool value, bool doubleclick)
        bool getClickedBip(bool value, bool doubleclick, int frequency, int duration)

        // *************** heldDown **************************************************************
        bool getHeldDown(bool value, int lapse)
        bool getHeldDown(bool value, int[] lapse)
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

***

### Example of Python script with variables

***

	if starting:
		lastmsg = ""

	# Test pressed and released S,
	s = keyboard.getDown(Key.S)
	if var.getPressed(Key.S):
		lastmsg = "S is Pressed"
	if var.getReleased(s):
		lastmsg = "S is Released"

	# -------------------- funny Test
	if var.getPressed(keyboard.getHeldDown(Key.K, 1000)):
		lastmsg = "is True after key down during 1000 ms, one time.."

	# Give the interval when C is released, -1 else, you could see intermediary interval (just one time)
	# an example of use is to have a value following the time the key is down
	interval = keyboard.getHeldDown(Key.C, [1000, 2000, 3000])
	if var.getPressed(interval == 2):
		lastmsg = "interval 2 selected!!)

		
	# display the message
	if lastmsg <> "":
		diagnostics.watch(lastmsg)
