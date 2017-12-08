## GBS-control hardware guide (wip)

# SCART RGB to VGA adapter
(todo)
Meanwhile, you can get some good inspiration here: https://shmups.system11.org/viewtopic.php?f=6&t=35423

# Basic Arduino Install
The most basic installation requires an Arduino Uno (or similar), a bit of cabling and a jumper for disabling the onboard processor.
The Arduino has to be powered separately, usually by the development PC USB port.
This setup doesn't require soldering.

- Clone / download the software, load it in the Arduino IDE and program your Arduino.
- Use your jumper to connect the 2 pins below the first programming port.
- Connect Arduino ground to a convenient ground point on the GBS. Make sure the connection is solid.
- Connect Arduino pin A4 to the GBS SDA pin on the second programming port.
- Connect Arduino pin A5 to the GBS SCL pin on the second programming port.
![](https://i.imgur.com/RKoUvR3.jpg)

Power up the GBS alone. There will be no picture now, confirming that the onboard processor is disabled.
Power up your Arduino. You should get a picture after a few seconds. If you don't, head over to Troubleshooting.

# Connect VSYNC
To enable automatic image position and timing adjustment, the Arduino needs to know some timings.
At this time, only the VSYNC line is required. Choose one of the 3 alternatives and solder a wire to Arduino pin 10.
![](https://i.imgur.com/Jd7VGTo.jpg)

# Arduino pin assignment
Note that these assignments could change but I will try to avoid that.
(Update: The I2C library was changed, which required a pin change. SDA / SCL pins went from 4/5 to A4/A5.)
Power pins are excluded. Some pins aren't used at this time.
   
Pin A4: SDA  
Pin A5: SCL  
Pin 10: VSYNC  
Pin 11: HSYNC  
Pin A0: Red channel of VGA output  
   
# Troubleshooting
### No Picture
Are SDA / SCL reversed? It's safe to reverse them and try again.