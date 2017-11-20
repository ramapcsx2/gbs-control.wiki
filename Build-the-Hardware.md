## GBS-control hardware guide (wip)

# Build a SCART RGB to VGA adapter
(todo)

# Basic Arduino Install
The most basic installation requires an Arduino Uno (or similar), a bit of cabling and a jumper for disabling the onboard processor.
The Arduino has to be powered separately, usually by the development PC USB port.
This setup doesn't require soldering.

- Clone / download the software, load it in the Arduino IDE and program your Arduino.
- Use your jumper to connect the 2 pins below the first programming port.
- Connect Arduino ground to a convenient ground point on the GBS. Make sure the connection is solid.
- Connect Arduino pin 4 to the GBS SCL pin on the second programming port.
- Connect Arduino pin 5 to the GBS SDA pin on the second programming port.
![](https://i.imgur.com/w3b7PH8.jpg)

Power up the GBS. There should be no picture now, confirming that the onboard processor is disabled.
Power up your Arduino. You should get a picture after a few seconds.
That's all! The Arduino will manage the scaler by itself now.

# Troubleshooting
(todo)