***
void sayone(string text)  // just say the text one time (wait change)<br>
void say(string text)  //<br>
void say(int select, IList<string> text)  // 
void say(IList<bool> value, IList<string> text)  // 
bool speaking // is it speaking?  // 

bool said(string text)  //
bool said(string text, float confidence)  // 
bool saidFromfile()  // 
string result  // 
void selectVoice(string name)  // 

        //************************* grammar files
void loadCFG(IList<string> cfgfiles, bool firsttime = true)  // 
void setCFG(IList<string> names, bool on)  //
void compile(IList<string> xmlfiles)  // 
***
