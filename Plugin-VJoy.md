        List<int> MinMaxAxis

        int continuousPovMax

        bool modeDiffered

        int x
        int y
        int z
        int rx
        int ry
        int rz
        int slider
        int dial

        void setAxis(int? x = null, int? y = null, int? z = null,
                               int? rx = null, int? ry = null, int? rz = null,
                               int? slider = null, int? dial = null)

        bool IsAxisExist(uint axis)

        // ************************ setButton ***************************************************
        void setButton(int button, bool pressed)

        // n bool to n vjoybuttons
        void setButton(IList<int> buttons, IList<bool> values)

        // 1 bool to n vjoybuttons
        void setButton(IList<int> buttons, bool value)

        // pov value to 4 vjoybuttons
        void setButton(IList<int> buttons, int pov)

        // Axis value to 4 vjoybuttons
        void setButton(IList<int> buttons, float limit, float x, float y)

        void setButtonBip(int button, bool pressed, IList<int> bip1 = null, IList<int> bip2 = null)

        // ************************ setdigitalPov **********************************************
        // pov value to direction -1, 0 to 3 (neutral, up, left, down and right)
        void setDigitalPov(int numpov, int pov)

        // Axis value to direction -1, 0 to 3 (neutral, up, left, down and right)
        void setDigitalPov(int numpov, float limit, float x, float y)

        // 4 buttons to direction -1, 0 to 3 (neutral, up, left, down and right)
        void setDigitalPov(int numpov, IList<bool> buttons)

        // ************************ setAnalogPov ***********************************************
        void setAnalogPov(int numpov, int value)

        // Update data in mode DIFFERED **********************************************************
        void _updateVJD()

        // DIVERS **********************

        // Press and Release Button
        void setPressed(int button)

        public VjoyVersionGlobal version => holder.Version;