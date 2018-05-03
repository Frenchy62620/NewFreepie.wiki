### Some Explanations
_**T = int or Key for plugin Keyboard**_

***
        //----------------------- special key -----------------------------------------------------------
        bool xShift               "True if LeftShift or RightShift are down
        bool xControl             "True if LeftControl or RightControl are down
        bool xAlt                 "True if LeftAlt or RightAlt are down
        bool xWin                 "True if LeftWin or RightWin are down

        // -----------------------  key single or double clicked -----------------------------------------
        bool getClicked(T key, bool dblclick = false)    "if dblclick is True, test double clicked else single clicked

        // -----------------------  key Helddown -----------------------------------------
        int getHeldDown(T key, int nbvalue, int duration)
        void getHeldDownStop(T key)

        string getNamekey(int i)

        bool getDown(T key)                                    "test if key is down
        bool getDown(IList<T> keys)                            "test if [key1, Key2, Key3, ...] are down
        bool getUp(T key)                                      "test if key is up

        bool getPressed(T key)                                 "test if key change its state from up to down
        bool getReleased(T key)                                "test if key change its state from down to up

        // ****************** set state of key ************************************
        void setKeyDown(Key key)                               "set down the key
        List<Key> setKeyDown(IList<Key> keys)                  "set down list of keys and return the list reversed

        void setKeyUp(Key key)                                 "set up the key
        void setKeyUp(IList<Key> keys, bool reverse = false)   "set up the list of keys
        void setKey(Key key, bool down)                        "set down the key if down is True else set up the key

        //direction to keys
        List<Key> getKeyFromPov(int direction, params IList<Key>[] keys)


        void setKey(IList<Key> keys, bool down, bool reverse = false)

        // One Key to press
        void setPressed(T key)

        // One Key to press just one time when state = True
        void setPressed(IList<T> keys, bool state)
        void setPressed(T key, bool state)


        // list of Keys to press
        void setPressed(int[] directionXY, params IList<Key>[] keys)
        void setPressedBip(IList<Key> keys, int frequency, int duration = 300)

        // -----------------------  special fucntions -----------------------------------------
        bool isScrollLedOn()        "True if led Scroll is light on
        Key intTOkey(int key)       "return the Key from code integer see list in appendix
        string getBuffer()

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
	# in this example, 
	# 3 values are tested 1500, 3000 and 4500 and you hear one bip when each value is joined,
	# following the time when the key is released, the value of interval will be given: 0, 1, 2 or 3 
	interval = keyboard.getHeldDown(Key.C, 3, 1500)
	if interval > 9:
		beep.play( 300, 300)
	if -1 < interval < 10:
		lastmsg = "interval selected (released): " + str(interval) + " FYI value appears just one time)"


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

