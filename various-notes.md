# short term

## ~~remove the need for a separate vsync-in pin~~ done.
The debug pin can be configured to output either the incoming or the outgoing vsync pulses.
We can save one GPIO here and potentially make the system even more robust, because then both measurements will be electrically similar, since they'll be from the same source.

## switch older code over to using the templated register operations
That will improve readability, reduce code size and prevent bugs.

# long term

## ~~more robust web server, possibly delivering a nicer control site~~ done.
The web server should be asynchronous, as not to tie up time needed for regular operation.

# odds and ends

Wow, the ESP8266 WiFi connection issues are weird.
Stabilizing the power supply, using short wires, fiddling with delay() and yield(), nothing brought better signal stability.

But while doing some testing, I switched my source from NTSC to PAL.   
That instantly brought the signal back and pings came through regularly.

Very long story short:
The 5725 internal PLL can hover at just around a frequency that just so happens to disturb the WiFi signal!
It's such a small range though, changing the PLL divider just a little fixes it.
I wonder what the chances were to hit that exact frequency, but here we are.

Quick Fixes: 
* Change the PLL divider a little
* Change the router WiFi channel (switching to channel 6 or 11 helps in my case)   

Better Fix:
* Solder a short wire to the PCB antenna, wrap it around the scaler heatsink