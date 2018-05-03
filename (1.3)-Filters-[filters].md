    // ****************** scale changes ****************************************

    // Translate the value x from range [xMin, xMax] to [yMin, yMax]
    double mapRange(x, xMin, xMax, yMin, yMax)

    // same than mapRange but more secure      
    double ensureMapRange(x, xMin, xMax, yMin, yMax)  

    // ****************** curves linear ****************************************
    double CurveL(x, xMax, deadzoneX, deadzoneC, alpha = 1) 

    x belongs (€) [-xMax, xMax] and only for curves which have symetric coordinates –x, x
    deadzoneX = deadzone at ends of the race of the joystick
                € [0, 1], beginning and ending.
    deadzoneC = deadzone at middle of race of the joystick € [0, 1]
    alpha     = the attenuation coefficient of the respons 
                € [0, 1]  (optional value)

    Gives the respons of the joystick following the possibility
       to apply some settings to the respons. The respons is linear (L).
    Dont use this function with x not in range [-xMax, xMax] 
                     ([-100, 100], [-16383, 16383]…).
Example 1 : 	y = filters.CurveL(x , 100, 0, 0) 			x € [-100, 100]<br>
No deadzone and no attenuation, attenuation coefficient = 1.

![Curve 1](https://github.com/Frenchy62620/FreePie_001/blob/master/filters1.png)

Example 2 : 	y = filters.CurveL(x , 100, 0, 0.1) 		x € [-100, 100]<br>
DeadzoneC = 10%, no attenuation.

![Curve 2](https://github.com/Frenchy62620/FreePie_001/blob/master/filters2.png)

Example 3 : 	y = filters.CurveL(x , 100, 0.1, 0.1) 		x € [-100, 100]<br>
DeadzoneC = 10%, DeadzoneX = 10%, no attenuation.

![Curve 3](https://github.com/Frenchy62620/FreePie_001/blob/master/filters3.png)

Example 4 : 	y = filters.CurveL(x , 100, 0.1, 0.1, 0.7) 		x € [-100, 100]<br>
Deadzone centre 10%, Deadzone extremity 10%, 30% of attenuation, attenuation coefficient = 0.7.

![Curve 4](https://github.com/Frenchy62620/FreePie_001/blob/master/filters4.png)

Example: y = filters.CustomCurveL(x , [0,0,  5,0,  65,70,  75,70,  90,100,   100,100])       x € [0, 100]<br>
In this example, we consider x is in range [0, 100] (no xMin and xMax values defined).<br>
first point (0, 0), second point (5, 0), so for x varying from 0 to 5, y keeps value 0<br>
third point (65, 70, so for x varying from 5 to 65, y is varying from 0 to 70 and so on…<br>

![Curve 5](https://github.com/Frenchy62620/FreePie_001/blob/master/filters5.png)

    // ****************** curves personal ****************************************
    void compileFunction(string curvefile)    // compile the personal function
    double MyFunction(double x, double param) // execute the function Myfunction
      param could be used as parameters for the function

**Example1: file curve1.txt in folder FreePie/files_freepie/curves**
```
using System;
namespace UserFunction    //always keep this name, dont change...
{                
   public class BinaryFunction
   {                
      public static double MyFunction(double x, double param)
      {
         // y = (1 - param) * x + param * (x ^ 3)   param € [0, 1] and x € [-1, 1]
	 return (1 - param) * x + param * (Math.Pow(x, 3));
      }
   }
};
// end of file
```
**Script python:**
```
if starting:
	filters.compileFunction("curve1.txt")

diagnostics.watch(filters.MyFunction(0.4, 0.3)):
```  

**Example2: file curve2.txt in folder FreePie/files_freepie/curves**
```
using System;
namespace UserFunction    //always keep this name, dont change...
{                
   public class BinaryFunction
   {                
      public static double MyFunction(double x, double param)
      {
         // param is used as function indice
	 return param == 0 ?  MyFunction0(x) : MyFunction1(x));
      }
      private static double MyFunction0(double x)
      {
	 return x * 2;
      }
      private static double MyFunction1(double x)
      {
	 return x * 2 + 4;
      }
   }
};
// end of file
```
**Script python:**
```
if starting:
	filters.compileFunction("curve2.txt")

diagnostics.watch(filters.MyFunction(1, 0))
diagnostics.watch(filters.MyFunction(1, 1))
```
**Be careful**<br>
The dll CurveAssembly.dll is created, during the compilation (in folder curves)<br>
Only one compilation is authorized, if you want to launch another compilation, you have to quit and relaunch FreePie