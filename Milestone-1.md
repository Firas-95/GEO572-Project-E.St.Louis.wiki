# Aquifer Test
## Introduction
Aquifer test is used to determine hydraulic properties, including transmissivity (T) and storativity (S). Either Theis solution fitting method or Jacob Straight Line method can be applied to this analysis. However, after trying the Theis solution fitting method to fit the Theis solution directly to the data, it turns out that a proper fitting line can not be found. Only the Jacob Straight Line method is appropriate for this aquifer test.  
 
Use the Jacob straight-line method to determine the transmissivity (T) and storativity (S) from the aquifer test. The test well was pumped at a rate of 101.597 ft<sup>3</sup>/min (Q) and the drawdown was recorded in an observation well 250.0 feet (r) away from the test well. In the Jacob equations below, t<sub>0</sub> is the x-intercept of the best-fit straight line through the data and Delta(h_0-h) is the drawdown over one log cycle of time on the best-fit line (use Python to calculate both t<sub>0</sub> and Δ(h<sub>0</sub>-h).  
![Jacob](https://share.cocalc.com/share/84a5dae3-8e5c-4c85-bbd4-1d36447235d6/assignments/Prob%20Set%203/JacobStraightLine.PNG)
 
## Results
### Chemico Metals
The Jacob Straight Line Method indicates that:
* for Chemico Metals, pumpage is 760 gpm, distance from the pumped well is 250 ft, T is 48540.0 ft<sup>2</sup>/d and S is 0.0005.  
![](https://github.com/Firas-95/GEO572-Project-E.St.Louis/blob/class_example/yiquan/aqtest/plots/Chemico%20Metals.png?raw=true)
### Olin
The Jacob Straight Line Method indicates that:
* for Olin 3, pumpage is 602 gpm, distance from the pumped well is 330 ft, T is 38460.0 ft<sup>2</sup>/d and S is 0.00136.  
![](https://github.com/Firas-95/GEO572-Project-E.St.Louis/blob/class_example/yiquan/aqtest/plots/Olin%203.png?raw=true)
* for Olin 4, pumpage is 602 gpm, distance from the pumped well is 670 ft,, T is 47080.0 ft<sup>2</sup>/d and S is 0.00175.  
![](https://github.com/Firas-95/GEO572-Project-E.St.Louis/blob/class_example/yiquan/aqtest/plots/Olin%204.png?raw=true)
* for Olin 5, pumpage is 602 gpm, distance from the pumped well is 1010 ft,, T is 93160.0 ft<sup>2</sup>/d and S is 0.00174.  
![](https://github.com/Firas-95/GEO572-Project-E.St.Louis/blob/class_example/yiquan/aqtest/plots/Olin%205.png?raw=true)