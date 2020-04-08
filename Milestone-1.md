# Aquifer Test
Aquifer test is used to determine hydraulic properties, including transmissivity (T) and storativity (S). Either Theis solution fitting method or Jacob Straight Line method can be applied to this analysis. 
  
**<font size = 4>Theis equation**

Non-equilibrium radial flow in a confined aquifer:

<font size = 5>$s=\frac{Q}{4\pi T}W(u)$

<font size = 5>$u=\frac{r^2S}{4Tt}$

where:

$T$ = Transmissivity ($L^2/T$)

$S$ = Storativity (unitless)

$s$ = drawdown =$h_0 – h$ ($L$)

$Q$ = Pumping rate ($L^3/T$)

$r$ = radial distance of observation well ($L$)

$t$ = elapsed time since pumping began or ended ($T$)

$W(u)$ = well function

However, after trying the Theis solution fitting method to fit the Theis solution directly to the data, it turns out that a proper fitting line can not be found. Only the Jacob Straight Line method is appropriate for this aquifer test.  
 
Use the Jacob straight-line method to determine the transmissivity (T) and storativity (S) from the aquifer test. The test well was pumped at a rate of 101.597 $ft^3/min$ (Q) and the drawdown was recorded in an observation well 250.0 feet (r) away from the test well. In the Jacob equations below, $t_0$ is the x-intercept of the best-fit straight line through the data and $\Delta(h_0-h)$ is the drawdown over one log cycle of time on the best-fit line (use Python to calculate both $t_0$ and $\Delta(h_0-h)$).  
![Jacob](https://share.cocalc.com/share/84a5dae3-8e5c-4c85-bbd4-1d36447235d6/assignments/Prob%20Set%203/JacobStraightLine.PNG)
