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

### Example of Python script

***

	if starting:
		lastmsg = ""

	# Test special Keys
	if keyboard.xAlt:
		lastmsg = "Left Alt or Right Alt are down"
	if keyboard.xWin:
		lastmsg = "Left Window or Right Window are down"
	if keyboard.xShift:
		lastmsg = "Left Shift or Right Shift are down"
	if keyboard.xControl:
		lastmsg = "Left Control or Right Control are down"

	# Test pressed and released S,
	if keyboard.getPressed(Key.S):
		lastmsg = "S is Pressed"
	if keyboard.getReleased(Key.S):
		lastmsg = "S is Released"
	# Test pressed and released T via int (29),	
	if keyboard.getReleased(29):
		lastmsg = "T (29) is Released"
	if keyboard.getPressed(29):
		lastmsg = "T (29) is Pressed"
	# Test pressed and released U via variable x
	x = keyboard.getDown(Key.U)
	if var.getPressed(x):
		lastmsg = "U (var x) is Pressed"	
	if var.getReleased(x):
		lastmsg = "U (var x) is Released"
	# Test if A (on azerty Keyboard) is pressed
	if keyboard.getPressed(Key.aA):
		lastmsg = "A on azerty keyboard is Pressed"
	# Test if A is pressed on qwerty keyboard, Q on azerty keyboard
	if keyboard.getPressed(Key.A):
		lastmsg = keyboard.getNamekey(int(Key.A)) + " is Pressed"

	# -------------------- Test getHeldDown function
	# Test if K is down at least 1 seconde
	if keyboard.getHeldDown(Key.K, 1000):
		lastmsg = "K is Helddown at least 1000 ms"

	# Give the interval when C is released, -1 else, you could see intermediary interval (just one time)
	# an example of use is to have a value following the time the key is down
	interval = keyboard.getHeldDown(Key.C, [1000, 2000, 3000])
	if interval > 9:
		lastmsg = "interval (not released): " + str(interval) + " FYI value appears just one time)
	if -1 < interval < 10:
		lastmsg = "interval selected (released): " + str(interval) + " FYI value appears just one time)


	# -------------------- Test getKeyFromPov function
	# Get key(s) from direction of Pov (-1, 0 to 3)
	# 2 ways to write:
	# 1 list if only one key is needed
	# 4 lists if more than one key is needed
	up = keyboard.getDown(Key.UpArrow)
	right = keyboard.getDown(Key.RightArrow)
	down = keyboard.getDown(Key.DownArrow)
	left = keyboard.getDown(Key.LeftArrow)

	direction = - 1
	if up or right or left or down:
		if up:
			direction = 0
		elif right:
			direction = 1
		elif down:
			direction = 2
		else:
			direction = 3
	if direction <> -1:
		list1 = keyboard.getKeyFromPov(direction, [ Key.U, Key.R, Key.D, Key.L ])
		list4 = keyboard.getKeyFromPov(direction, [Key.LCtrl, Key.LAlt, Key.U], [Key.LCtrl, Key.R], [Key.LCtrl, Key.D], [Key.LCtrl, Key.L])
		lastmsg = "dir = " + str(direction) + " ->  list1 = [ "
		for k in range(0, len(list1)):
			lastmsg = lastmsg + keyboard.getNamekey(int(list1[k])) + (", " if k <> len(list1) - 1 else " ]  ")
		lastmsg = lastmsg + "list4 = [ "
		for k in range(0, len(list4)):
			lastmsg = lastmsg + keyboard.getNamekey(int(list4[k])) + (", " if k <> len(list4) - 1 else " ]")		

	# -------------------- Test setKey function
	# When B is pressed, X is down during 1500ms
	if keyboard.getPressed(Key.B):
		keyboard.setKey(Key.X, True)
		
	if keyboard.getHeldDown(Key.X, 1500):
		keyboard.setKey(Key.X, False)

		
	# display the message
	if lastmsg <> "":
		diagnostics.watch(lastmsg)
