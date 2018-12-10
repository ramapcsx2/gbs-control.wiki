Sync pulses for RGBS and Component Video sources are AC coupled to the TV5725 scaler IC.   
The GBS8200 board designs (all variants I know of) don't follow the TV5725 datasheet for these "SOG" coupling capacitors.   
The value for "C33" and "C35" should be 1nF (1000pF). Instead, the installed capacitors have a value of 100nF.   
   
Due to the high capacitance, the SOG extraction circuit in the 5725 sees too much of any eventual video content, instead of just the synchronization pulses.   
This leads to frequent short sync losses when the picture content changes rapidly, for example on a flashing screen.   

The issue can be resolved by replacing C33 and C35 with correct value parts.