# `+=~`
Signal accumulator. Obviously, big values are going to blow it up in a hurry. This could be very handy for delay line or sample buffer scrubbing because it collapses the slope into one value.

# `delta~`
Provides a moving delta between subsequent samples. Handy for signal triggers and could be used for slope tricks (e.g. getting pitch values based on smooth changes to delay time). I have a feeling this could provide some fun tricks with `+=~`.

# `deltaclip~`
Clips the slope between a minimum and maximum, which are set via floats only. Kind of nuts because you can have a positive minimum or negative maximum which turns it into an accumulator.

# `line~`
Make line segments. I thought I understood this one but it does funny things with messages I don't understand. Also, I don't remember whether this is the curvy one or if there's a different object for that.

# `pipe`
Delays numbers, lists of numbers, or symbols. Its help patcher's "lists" tab has an interesting use of 2 `multislider`s. 

If you use it with a list, you have to specify each element's type (i.e. float or int) in the object attributes, which gets annoying for long lists. The "advanced" tab of the help patcher provides a "DelayAnythingWithAnyLength" subpatcher containing a workaround using `coll`. I don't totally understand this subpatcher, though - it has a hacky-looking usage of a `counter`.

Its right inlet accepts transport units (bars, beats, etc.) which seems particularly handy for quantizing.  

# `sah~`
Sample and hold. Right side is trigger input.

# `speedlim`
Throttles messages to a fixed interval. Could be handy for simple quantizing. The `tapin~` help patcher's "avoiding-clicks" tab uses this to throttle delay time messages.

# `zigzag~`
Signal triggered `line~`. Docs say it's based on linked list instead of array like `line~`, which allows random access of individual points. In other words, you can set the individual points without having to re-declare the whole list. You can also delete nodes. 

It has a couple modes that allow you to either look up the line index from the signal or trigger the whole envelope (like a gate/trigger signal).

I found this thing via Help > Examples > sequencing-looping > audio-rate-sequencing-looping > 3-two-metronomes . There's some more good stuff in that folder related to conversion from signals to messages.