        // ****************** say function ****************************************
        void selectVoice(string name)  // select the voice
        void sayone(string text)       // just say the text one time (wait change)
        void say(string text)
        void say(int select, IList<string> text)
        void say(IList<bool> value, IList<string> text)
        bool speaking // is it speaking?
        // ****************** said function **************************************** 
        bool said(string text)
        bool said(string text, float confidence)
        bool saidFromfile()
        string result

        // ****************** grammar file *************************************

        void loadCFG(IList<string> cfgfiles, bool firsttime = true) 
        void setCFG(IList<string> names, bool on)
        void compile(IList<string> xmlfiles)

