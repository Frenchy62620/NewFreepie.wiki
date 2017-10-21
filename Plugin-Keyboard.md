        //----------------------- special key -----------------------------------------------------------
        bool xShift
        bool xControl
        bool xAlt
        bool xWin
        //------------------------------------------------------------------------------------------------
        Key intTOkey(int key)

        // ****************** key single or double clicked ************************************
        bool getClicked<T>(T key, bool dblclick = false)

        // ****************** button Helddown ************************************
        bool getHeldDown<T>(T key, int duration)
        string getNamekey(int i)

        bool getDown<T>(T key)
        bool getDown<T>(IList<T> keys)
        bool getUp(Key key)

        bool getPressed<T>(T key)

        public bool getReleased<T>(T key)
        {
            return plugin.IsReleased(Convert.ToInt32(key));
        }

        public void setKeyDown(Key key)
        {
            plugin.KeyDown((int)key);
        }
        //Multi keys to Keydown, return is list reversed
        public List<Key> setKeyDown(IList<Key> keys)
        {
            List<Key> k = new List<Key>();
            for (int i = keys.Count - 1; i >= 0; i--)
                k.Add(keys[i]);

            setKey(keys, true);
            return k;
        }

        //direction to keys
        public List<Key> setKeyDown(int direction, params IList<Key>[] keys)
        {
            if (direction < 0) return null;
            int d1 = direction, d2 = -1;

            if (d1 > 3)
            {
                d1 = direction - 4;
                d2 = (direction - 3) % 4;
            }
            List<Key> keycursor = new List<Key>();

            switch (keys.Length)
            {
                case 1:
                    keycursor.Add(keys[0][d1]);
                    if (d2 >= 0) keycursor.Add(keys[0][d2]);
                    break;
                case 4:
                    foreach (var ky in keys[d1])
                        keycursor.Add(ky);
                    if (d2 >= 0)
                    {
                        foreach (var ky in keys[d2])
                            keycursor.Add(ky);
                    }
                    break;
                default:
                    throw new Exception($"Number of list: {keys.Length}. Just only 1 or 4 lists of Keys.");
            }
            setKey(keycursor, true);
            keycursor.Reverse();
            return keycursor;
        }
        //direction to keys
        public List<Key> setKeyDown(IList<bool> values, params IList<Key>[] keys)
        {
            int [] d = { values[0] ? 0 : values[2] ? 2 : -1, values[1] ? 1 : values[3] ? 3 : -1};
            if (d[0] < 0 && d[1] < 0) return null;
            List<Key> keycursor = new List<Key>();

            switch (keys.Length)
            {
                case 1:
                    for (int i = 0; i < 2; i++ )
                        if (d[i] >= 0) keycursor.Add(keys[0][d[i]]);
                    break;
                case 4:
                    for (int i = 0; i < 2; i++)
                        if (d[i] >= 0)
                            foreach (var k in keys[d[i]]) 
                                keycursor.Add(k);
                    break;
                default:
                    throw new Exception($"Number of list: {keys.Length}. Just only 1 or 4 lists of Keys.");
            }
            setKey(keycursor, true);
            keycursor.Reverse();
            return keycursor;
        }
        public void setKeyUp(Key key)
        {
            plugin.KeyUp((int)key);
        }
        public void setKeyUp(IList<Key> keys, bool reverse = false)
        {
            setKey(keys, false, reverse);
        }
        public void setKey(Key key, bool down)
        {
            if (down)
                plugin.KeyDown((int) key);
            else
                plugin.KeyUp((int) key);
        }
        public void setKey(IList<Key> keys, bool down, bool reverse = false)
        {
            if (reverse)
                foreach (var k in keys.Reverse())
                    setKey(k, down);
            else
                foreach (var k in keys)
                    setKey(k, down);
        }
        // One Key to press
        public void setPressed<T>(T key) where T : struct
        {
            plugin.PressAndRelease(Convert.ToInt32(key));
        }
        public void setPressed<T>(IList<T> keys, bool state = true)
        {
            if (keys == null || !state) return;
            foreach (var k in keys)
                plugin.PressAndRelease(Convert.ToInt32(k), state);
        }
        public void setPressed<T>(T key, bool state) where T : struct
        {
            plugin.PressAndRelease((Convert.ToInt32(key)), state);
        }

        // list of Keys to press

        public void setPressed(int[] directionXY, params IList<Key>[] keys)
        {
            if (keys.Length < 4) return;
            for (int i = 0; i < 4; i++)
                if (i == directionXY[0] || i == directionXY[1]) setPressed(keys[i], true);
        }
        //public void setPressedNow(IList<Key> keys, int time = 20, bool sw = true)
        //{
        //    if (keys == null || !sw) return;
        //    var b = setKeyDown(keys);
        //    Thread.Sleep(time);
        //    setKeyUp(b);
        //}
        public void setPressedBip(IList<Key> keys, int frequency, int duration = 300)
        {
            foreach (var k in keys)
                plugin.PressAndRelease((int)k);
            true.PlaySound(frequency, duration);
        }

        public bool isScrollLedOn()
        {
            return plugin.isLedScrollLockOn();
        }

        public string getBuffer()
        {
            return Gx.keystyped;
}