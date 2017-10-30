    // ****************** scale changes ****************************************
    double mapRange(x, xMin, xMax, yMin, yMax)        // Translate the value x from range [xMin, xMax] to [yMin, yMax]
    double ensureMapRange(x, xMin, xMax, yMin, yMax)  // same than mapRange but more secure 

    // ****************** curves ****************************************
    double CurveL(x, xMax, deadzoneX, deadzoneC, alpha = 1) 

to do

![Curve 1](https://github.com/Frenchy62620/FreePie_001/blob/master/filters1.png)

to do

![Curve 2](https://github.com/Frenchy62620/FreePie_001/blob/master/filters2.png)

to do

![Curve 3](https://github.com/Frenchy62620/FreePie_001/blob/master/filters3.png)

to do

![Curve 4](https://github.com/Frenchy62620/FreePie_001/blob/master/filters4.png)

Example: y = filters.CustomCurveL(x , [0,0,  5,0,  65,70,  75,70,  90,100,   100,100])       x € [0, 100]

![Curve 5](https://github.com/Frenchy62620/FreePie_001/blob/master/filters5.png)

to do

