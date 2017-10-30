void sayone(string text)  // just say the text one time (wait change)<br>
void say(string text)  // <br>
void say(int select, IList<string> text)  // <br>
void say(IList<bool> value, IList<string> text)  // <br>
bool speaking // is it speaking?  // <br>

bool said(string text)  // <br>
bool said(string text, float confidence)  // <br>
bool saidFromfile()  // <br>
string result  // <br>
void selectVoice(string name)  // <br>

        //************************* grammar files
void loadCFG(IList<string> cfgfiles, bool firsttime = true)  // <br>
void setCFG(IList<string> names, bool on)  // <br>
void compile(IList<string> xmlfiles)  // <br>
