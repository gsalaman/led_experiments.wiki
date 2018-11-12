# Glenn's Random Notes:
I'm starting without palletes.  
###
FastLED.delay is still blocking, but it calls any internal dither functions.  
###
fill_solid() is useful for hitting a whole block in your LED array.  
###
Most of the work is done by manipulating your led array.  Then call FastLED.show.
###
Set specific colors using CRGB::[color] type.  Could use palletes here if you want a pretty blend.
List:  [color enum](http://fastled.io/docs/3.1/group___pixeltypes.html)
###
Jeff's expriementation array orientation:
16 LEDs in the inner ring.  Indexing goes counter-clockwise.
24 LEDs in the outer ring.  Indexing goes clockwise.
led[0] in inner is aligned with led[16] on outer.
