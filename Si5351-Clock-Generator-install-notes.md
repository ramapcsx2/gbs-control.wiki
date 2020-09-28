The Si5351 Clock Generator board is controlled by I2C to output precise frequencies from <8KHz up to 150+ MHz.  Input VCC is 3-5v and output is 3vpp.  The GBS-Control firmware automatically supports this board when installed as follows:

Solder a wire from the centre pad of CLK0 to TrueView pin 40 (PCLKIN).  Check for continuity and resistance.  Remember only the centre pad for CLK0 is for signal.  In my board I have used prepared AWG32 enamelled copper wire.

With the scaler board oriented with text facing you, the left side of either C47 or C48 can be used for ground when soldered to the first or third pad of CLK2.  I used AWG30 Kynar with the smallest amount of exposed wire, flux and a small amount solder.  

For powering the clock gen, solder a wire from the positive side of either C47 or C48 to the unlabelled capacitor shown on the clock gen board.  It is most likely a filtering capacitor for the clock’s LDO 3.3v output.  Again I have used AWG30 Kynar wire and clear varnish for fixation to the PCB. 

The Myson Controller (MTV230) is connected via 
- Pin 25 (P1.0) to Si5351 SCL 
- Pin 26 (P1.1) to Si5351 SDA

This can be achieved by soldering directly to each controller IC leg as shown.  
Alternatively one use the output side (right) of **R10 for SCL** and **R37 for SDA**.  Add strain relief or fixation. 

You can solder these wires directly to the same SDA/SCL lines on the ESP8266 too.

To test the clock generator is working, open the GBS Control web gui.  Go to Preferences and scroll down to Activate FrameTime lock.  Press on the FrameTime Lock button and the console will read “Active FrameTime Lock not necessary with external clock gen installed”.  Video output should be pristine and free of horizontal tearing when high output resolution presets are used.  

![Closeup of installed clock gen to GBS8200](https://i.imgur.com/bAtlD6Ah.jpg)