Some Explanations
T = int or Key for plugin Keyboard

***
        //----------------------- special key -----------------------------------------------------------
        bool xShift
        bool xControl
        bool xAlt
        bool xWin
        //------------------------------------------------------------------------------------------------
        Key intTOkey(int key)

        // ****************** key single or double clicked ************************************
        bool getClicked(T key, bool dblclick = false)

        // ****************** button Helddown ************************************
        bool getHeldDown(T key, int duration)
        string getNamekey(int i)

        bool getDown(T key)
        bool getDown(IList<T> keys)
        bool getUp(Key key)

        bool getPressed(T key)

        bool getReleased(T key)


        void setKeyDown(Key key)

        //Multi keys to Keydown, return is list reversed
        List<Key> setKeyDown(IList<Key> keys)


        //direction to keys
        List<Key> setKeyDown(int direction, params IList<Key>[] keys)

        //direction to keys
        List<Key> setKeyDown(IList<bool> values, params IList<Key>[] keys)

        void setKeyUp(Key key)

        void setKeyUp(IList<Key> keys, bool reverse = false)

        void setKey(Key key, bool down)

        void setKey(IList<Key> keys, bool down, bool reverse = false)

        // One Key to press
        void setPressed(T key)
        void setPressed(IList<T> keys, bool state = true)
        void setPressed(T key, bool state)


        // list of Keys to press

        void setPressed(int[] directionXY, params IList<Key>[] keys)
        void setPressedBip(IList<Key> keys, int frequency, int duration = 300)

        bool isScrollLedOn()

        string getBuffer()
