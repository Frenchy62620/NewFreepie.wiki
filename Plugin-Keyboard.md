### Some Explanations
T = int or Key for plugin Keyboard

***
        //----------------------- special key -----------------------------------------------------------
        bool xShift               "True if LeftShift and RightShift are down
        bool xControl             "True if LeftControl and RightControl are down
        bool xAlt                 "True if LeftAlt and RightAlt are down
        bool xWin                 "True if LeftWin and RightWin are down

        // -----------------------  key single or double clicked -----------------------------------------
        bool getClicked(T key, bool dblclick = false)    "if dblclick is True, test double clicked else single clicked

        // -----------------------  key Helddown -----------------------------------------
        bool getHeldDown(T key, int duration)  "test if key is helDown at least time duration (in ms)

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
        List<Key> setKeyDown(int direction, params IList<Key>[] keys)

        //direction to keys
        List<Key> setKeyDown(IList<bool> values, params IList<Key>[] keys)

        void setKey(IList<Key> keys, bool down, bool reverse = false)

        // One Key to press
        void setPressed(T key)
        void setPressed(IList<T> keys, bool state = true)
        void setPressed(T key, bool state)


        // list of Keys to press
        void setPressed(int[] directionXY, params IList<Key>[] keys)
        void setPressedBip(IList<Key> keys, int frequency, int duration = 300)

        // -----------------------  special fucntions -----------------------------------------
        bool isScrollLedOn()        "True if led Scroll is light on
        Key intTOkey(int key)       "return the Key from code integer see list in appendix
        string getBuffer()
