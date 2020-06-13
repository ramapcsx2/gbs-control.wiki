The Is Si5351 Clock Generator board is controlled by I2C to output precise frequencies from <8KHz up to 150+ MHz.  Input VCC is 3-5v and output is 3vpp.  The GBS-Control firmware automatically supports this board when installed as follows:

Solder a wire from the centre pad of CLK0 to TrueView lifted pin 40.  Check continuity and resistance, if acceptable then add strain relief to the lifted pin.  This is important as the board may move slightly as you add other wires and pull up on the lifted pin.  Remember only the centre pad for CLK0 is for signal.  In my board I have used prepared AWG38 enamelled copper wire as directed by Rama and I like using it. 

With the board oriented with text facing you, the left side of either C47 or C48 can be used for ground when soldered to the first or third pad of CLK2.  I used AWG30 wire with the smallest amount of exposed wire, flux and a small amount solder.  

For powering the clock gen, solder a wire from the positive side of either C47 or C48 to the unlabelled capacitor shown on the clock gen board.  It is most likely a filtering capacitor for the board’s LDO 3.3v output.  Again I have used AWG30 wire.  I have used clear varnish over my wires to the scaler PCB for fixation. 

The Myson Controller (MTV230) is connected via 
- Pin 15 (P3.0/Rxd/HSCL) to Si5351 SCL 
- Pin 16 (P3.1/Txd/HSDA) to Si5351 SDA 
This can be achieved by soldering directly to each controller IC leg (no lift) as I have done.  
Alternatively one use the output side (right) of R10 for SCL and R37 for SDA.  Add strain relief. 

To test the clock generator is working, open the GBS Control web gui.  Go to Preferences and scroll down to Activate FrameTime lock.  Press on the FrameTime Lock button and the console will read “Active FrameTime Lock not necessary with external clock gen installed”.  Video output should be pristine as always.  

![Closeup of installed clock gen to GBS8200](https://i.imgur.com/bAtlD6Ah.jpg)