        // ****************** button getDown ****************************************
       bool getDown(int button, bool value = true)
       List<bool> getDown(IList<int> buttons, bool value = true)

        // ****************** button getPressed *************************************
        bool getPressed(int button, bool value = true)
        bool getPressedBip(int button, int frequency, int duration = 300) 

        // ****************** button getReleased ************************************
        bool getReleased(int button)
        bool getReleasedBip(int button, int frequency, int duration = 300)

        // ****************** button getClicked ************************************
        bool getClicked(int button, bool dblclick = false)
        bool getClickedBip(int button, bool dblclick = false, int frequency = 300, int duration = 300)


        bool getHeldDown(int button, int duration)
        bool getHeldDown(int button, IList<int> duration)

        // ****************** button getXstates in list, down, pressed and released **
        List<bool> getStates(int button, int state = 3 /* 1 down 2 Pressed, 4 Released */)
        {
            List<bool> b = new List<bool>();
            if ((state & 0x01) != 0) b.Add(device.IsDown(button));
            if ((state & 0x02) != 0) b.Add(device.IsPressed(button));
            if ((state & 0x04) != 0) b.Add(device.IsReleased(button));
            return b;
        }

        // *************** getPovDirection *************************************************************

        // joypov is down to this direction?
        // direction = -1 (neutral), 0 (up), 1 (right), 2 (down) or 3 (right)
        bool getPovDown(int numpov, int direction)

        // joypov is pressed/released to/from this direction?
        bool getPovPressed(int numpov, int direction)
        bool getPovReleased(int numpov, int direction)
 
        // set the value min/max of Axis      
        void setRange(int minvalue, int maxvalue, int idAxis = -1)
        void setRange(int minvalue, int maxvalue, IList<int> idAxis)

        // get the value of specific Axis
        int x
        int y
        int z
        int xRotation
        int yRotation
        int zRotation
        int[] sliders
        int[] pov
