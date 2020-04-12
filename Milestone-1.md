# Geologic Material Cross-Sections
Part of preparing the data for the numeric model will include geologic material cross-section. Therefore, cross sections were obtained by taking 6 transects, 3 transects run north-south and 3 transects run west-east. However, well locations and geological features were obtained from ILWATER, with geologic material classified into 3 main categories including:
1. Fine-grained upper layer,
2. coarse-grained middle layer, 
3. and very coarse-grained lower layer.  

As a result, a map was created to show the transects locations and the coordinates of each well used in the transect. In addition, the geologic material cross section at each transect was plotted using Python as follow: 

![trnsct](https://user-images.githubusercontent.com/60366745/79062354-66673a80-7c5f-11ea-9d88-ee8b38d24703.jpg)

![image](https://user-images.githubusercontent.com/60366745/79062397-a9c1a900-7c5f-11ea-9ead-4c9f738f50ea.png)

![image](https://user-images.githubusercontent.com/60366745/79062403-b34b1100-7c5f-11ea-858c-58bb70dadbea.png)

![image](https://user-images.githubusercontent.com/60366745/79062404-b7772e80-7c5f-11ea-83b3-993ceb2a9759.png)

![image](https://user-images.githubusercontent.com/60366745/79062407-bc3be280-7c5f-11ea-825b-ba94701b3311.png)

![image](https://user-images.githubusercontent.com/60366745/79062412-c362f080-7c5f-11ea-9971-8d78d1a4d41f.png)

![image](https://user-images.githubusercontent.com/60366745/79062417-c6f67780-7c5f-11ea-94e1-32a600469af2.png)

# Aquifer Test
## Introduction
Aquifer test is used to determine hydraulic properties, including transmissivity (T) and storativity (S). Either Theis solution fitting method or Jacob Straight Line method can be applied to this analysis. However, after trying the Theis solution fitting method to fit the Theis solution directly to the data, it turns out that a proper fitting line can not be found. Only the Jacob Straight Line method is appropriate for this aquifer test.  
 
Use the Jacob straight-line method to determine the transmissivity (T) and storativity (S) from the aquifer test. In the Jacob equations below, t<sub>0</sub> is the x-intercept of the best-fit straight line through the data and Delta(h_0-h) is the drawdown over one log cycle of time on the best-fit line (use Python to calculate both t<sub>0</sub> and Δ(h<sub>0</sub>-h).  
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
  

# Well pumpage data pretreatment
Pumpage data on 544 wells from 1981 to 2019 in the East St. Louis area was provided. Before building a groundwater model, it is essential to clean and preparing data. The following things are done to the raw data:
* Zeros in the raw data were replaced with Null. After that, 207 wells reporting no data were dropped. 
* Linear value interpolation and extrapolation. To understand this method better, "0" refers to a null cell, while "1" refers to a non-null cell. 4 cases are considered here:
 1. "101": number-nan-number
 2. "1001": number-nan-nan-number
 3. "10001": number-nan-nan-nan-number
 4. "110": number-number-nan  
There are 679 new records added to the pumpage data.
* Remove extreme outliers: no extreme outliers were found in our data.
* Plot the original data against the "model ready" data. 3 wells are picked up, and the plots are shown below.
* Select two years that we plan to build a model. We counted the number of records available for each year from 1981 to 2019. The result shows that the year 1986 and 2013 are the best choices for the model.   
  
![](https://github.com/Firas-95/GEO572-Project-E.St.Louis/blob/class_example/yiquan/pumping/plots/well1.png?raw=true)  
![](https://github.com/Firas-95/GEO572-Project-E.St.Louis/blob/class_example/yiquan/pumping/plots/well2.png?raw=true)  
![](https://github.com/Firas-95/GEO572-Project-E.St.Louis/blob/class_example/yiquan/pumping/plots/well3.png?raw=true)