# short term

## remove the need for a separate vsync-in pin
The debug pin can be configured to output either the incoming or the outgoing vsync pulses.
We can save one GPIO here and potentially make the system even more robust, because then both measurements will be electrically similar, since they'll be from the same source.

## switch older code over to using the templated register operations
That will improve readability, reduce code size and prevent bugs.

# long term

## more robust web server, possibly delivering a nicer control site
The web server should be asynchronous, as not to tie up time needed for regular operation.