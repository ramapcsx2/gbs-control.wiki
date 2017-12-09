## I2C currents (SDA, SCL)
The GBS board has I2C pull up resistors to 3.3V installed. 
To drive the bus, the Arduino has to pull them down.  
It has to sink this much current:  
measured: 0.41mA typical, 0.71mA maximum  
allowed (ATmega328p): up to 40mA  
Verdict: Safe!  

## Arduino power draw (GBS 3.3V into Arduino "5V" pin)
### Arduino Uno clone
measured: 11.8mA typical, 12.6mA maximum  
This is expected for a 16Mhz full Arduino Uno.  
Verdict: Safe!  

## Non powered Arduino SCL / SDA pins to (GBS, Arduino shared) ground resistance
measured: ~40MOhm  
There won't be any current flowing through these pins.  
Verdict: Safe!

## General
All Arduino > GBS connections must never drive an output pin high.   
It is allowed to pull an output low though. (That is how the I2C bus works.)   
If this rule is followed, a 5V Arduino may be used on the GBS.  
Pins set to Input are always safe. The ATmega328 on Arduinos works with VIH = 0.6 * VCC = 3.0V
