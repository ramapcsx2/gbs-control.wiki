# Yellow Button "V5.0" or "2017"
Those newer GBS-8200 boards have an LDO oscillation problem.   
It will still work but there will be a lot of noise in the picture.   
The fix is to remove one SMD capacitor, circled in red here:   
![](https://i.imgur.com/XWDD0Ss.jpg ) 
[Background](http://www.ti.com/product/LM1117/datasheet/application_and_implementation#snos4127440)   
The chosen SMD capacitor on these boards has far too little capacitance (120nF measured) AND has very little ESR. It causes the LDO to permanently oscillate at around 20Mhz. There is an electrolytic capacitor further down the line that is sufficient for stable operation of the LDO.