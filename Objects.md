# `+=~`
Signal accumulator. Obviously, big values are going to blow it up in a hurry. This could be very handy for delay line or sample buffer scrubbing because it collapses the slope into one value.

# `change`
Can report the direction a float/int is changing and filter out repetitions. Has a few modes, set by arguments: 
* default (no arguments or `0`): filters out repetitions, sends a 1 out the middle outlet for zero-to-nonzero, and sends a 1 out the right outlet for nonzero-to-zero.
* `-`: Outputs a 1 out the left outlet when input decreases
* `+`: Outputs a 1 out the left outlet when input increases  

# `change~`
Reports signal direction: -1, 0, or 1. It's like the return value of a custom sorter, but it's comparing between the previous and last sample. I can't think of what I would use this for yet, but it seems useful. I have a feeling there will be a use case where this is exactly what I want.

# `click~`
Creates an impulse on bang. I'm not sure how long it is. This is great for resetting a `+=~` via its right inlet.  

# `delta~`
Provides a moving delta between subsequent samples. Handy for signal triggers and could be used for slope tricks (e.g. getting pitch values based on smooth changes to delay time). I have a feeling this could provide some fun tricks with `+=~`.

# `deltaclip~`
Clips the slope between a minimum and maximum, which are set via floats only. Kind of nuts because you can have a positive minimum or negative maximum which turns it into an accumulator.

# `edge~`
Bangs on zero to non-zero or vice versa. This seems less useful than some of the related objects like `clip~` because it outputs bangs instead of signals.

# `groove~`
Loop samples. I haven't actually used this but a bunch of handy stuff was added for Max 7. The interpolation options seem particularly interesting. 

# `line~`
Make line segments. I thought I understood this one but it does funny things with messages I don't understand. Also, I don't remember whether this is the curvy one or if there's a different object for that.

# `opendialog`
On bang, shows a file open dialog. When a file is selected, it sends the path out the left outlet. You can then prepend `import` to this on its way into a `buffer~` and it'll load that into the buffer. Saving this path off to, say, a `coll` could be a handy way to make playlists or sampler presets.

# `pipe`
Delays numbers, lists of numbers, or symbols. Its help patcher's "lists" tab has an interesting use of 2 `multislider`s. 

If you use it with a list, you have to specify each element's type (i.e. float or int) in the object attributes, which gets annoying for long lists. The "advanced" tab of the help patcher provides a "DelayAnythingWithAnyLength" subpatcher containing a workaround using `coll`. I don't totally understand this subpatcher, though - it has a hacky-looking usage of a `counter`.

Its right inlet accepts transport units (bars, beats, etc.) which seems particularly handy for quantizing.  

# `rampsmooth~`
Takes an input signal in the left inlet, an int for rise time in the middle inlet, and another int for fall time in the right outlet, and outputs a linearly slewed signal. A lot like `slide~` but linear. I'm not sure why this takes ints while `slide~` takes floats, but apparently the ints represent samples and that probably has something to do with it. 

# `sah~`
Sample and hold. Right side is trigger input.

# `slide~`
This is my kind of slew. Takes an input signal in the left inlet, a float for rise time in the middle inlet, and another float for fall time in the right outlet, and outputs a logarithmically slewed signal. Only bummer is you can't use signals for the times. 

# `speedlim`
Throttles messages to a fixed interval. Could be handy for simple quantizing. The `tapin~` help patcher's "avoiding-clicks" tab uses this to throttle delay time messages.

# `waveform~`
Graphical object that lets you view and edit a waveform in a `buffer~`. It could be a really useful way to select loops and slices. You can actually destructively edit. 

# `zigzag~`
Signal triggered `line~`. Docs say it's based on linked list instead of array like `line~`, which allows random access of individual points. In other words, you can set the individual points without having to re-declare the whole list. You can also delete nodes. 

It has a couple modes that allow you to either look up the line index from the signal or trigger the whole envelope (like a gate/trigger signal).

I found this thing via Help > Examples > sequencing-looping > audio-rate-sequencing-looping > 3-two-metronomes . There's some more good stuff in that folder related to conversion from signals to messages.