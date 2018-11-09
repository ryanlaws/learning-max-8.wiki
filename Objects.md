# `+=~`
Signal accumulator. Obviously, big values are going to blow it up in a hurry. This could be very handy for delay line or sample buffer scrubbing because it collapses the slope into one value.

# `%~`
Modulo a signal. Yes, it takes floats. Combined with `-~` this could be useful for creating quantizers. 

# `biquad~`
Swiss army knife filter. Pretty simple, really, not sure why it confused me before:
* a0: Coefficient for x[n]
* a1: Coefficient for x[n - 1]
* a2: Coefficient for x[n - 2]
* b1: Coefficient for y[n - 1]
* b2: Coefficient for y[n - 2]

I'm assuming x here is the input signal and y is the filter output. And the n is just a time index. And that "coefficient" just means what you multiply each of them by. But it might be a little fancier than that. Anyway you can do a lot with it. For most sane uses you probably want to use `filtergraph~` and/or `filtercoeff~`.

# `change`
Can report the direction a float/int is changing and filter out repetitions. Has a few modes, set by arguments: 
* default (no arguments or `0`): filters out repetitions, sends a 1 out the middle outlet for zero-to-nonzero, and sends a 1 out the right outlet for nonzero-to-zero.
* `-`: Outputs a 1 out the left outlet when input decreases
* `+`: Outputs a 1 out the left outlet when input increases  

# `change~`
Reports signal direction: -1, 0, or 1. It's like the return value of a custom sorter, but it's comparing between the previous and last sample. I can't think of what I would use this for yet, but it seems useful. I have a feeling there will be a use case where this is exactly what I want.

# `click~`
Creates an impulse on bang. I'm not sure how long it is. This is great for resetting a `+=~` via its right inlet.  

# `count~`
Count the number of samples elapsed. It can loop, and you can set minimum and maximum. Pretty handy - avoids some sample math you have to do with `+=~` and/or phasor. 

# `delta~`
Provides a moving delta between subsequent samples. Handy for signal triggers and could be used for slope tricks (e.g. getting pitch values based on smooth changes to delay time). I have a feeling this could provide some fun tricks with `+=~`.

# `deltaclip~`
Clips the slope between a minimum and maximum, which are set via floats only. Kind of nuts because you can have a positive minimum or negative maximum which turns it into an accumulator.

# `edge~`
Bangs on zero to non-zero or vice versa. This seems less useful than some of the related objects like `clip~` because it outputs bangs instead of signals.

# `filtercoeff~`
Does the same type of stuff as `filtergraph~` but without a GUI, and it can also take audio-rate signals. Sweet action!

# `filtergraph~`
Gives you a graph to draw filters on to create coefficients for `biquad~`. You select a filter type, and then you can set cutoff, gain, and Q via the inlets. Or you can just drag around the bars and stuff on the UI. It's a little awkward to set the values from the inlets but the UI is pretty quick and easy. 

For a lot of the filter types (especially with high gain/Q), I don't see a really clear relationship between the values going in and coming out. I seem to remember trying to morph between values and blowing up the filter all over the place. Maybe this could be interesting though? With that `filtercoeff~` object, though, that's kind of a silly thing to do - you select a mode, and it take care of the rest for you. Computational expense and/or patch bulk of the UI are non-issues.

# `groove~`
Loop samples. I haven't actually used this but a bunch of handy stuff was added for Max 7. The interpolation options seem particularly interesting. 

# `line~`
Make a line segment or a series of them. It holds the last value. It defaults to maxing out at 129 points, but apparently you can change it.

You have to tell it how long it's going to take every single time you send it a value, or it will be immediate, which confused me. That makes it kind of clunky because you either have to generate a list with `zl` et al, or use message boxes with compound lists.

I remembered liking this before and I'm not into it this time around. `zigzag~` seems better suited to my tastes. It might edge out for certain applications with lists and bangs but `zigzag~` might have that covered too.

# `mstosamps~`
Convert a signal millisecond value to samples.

# `opendialog`
On bang, shows a file open dialog. When a file is selected, it sends the path out the left outlet. You can then prepend `import` to this on its way into a `buffer~` and it'll load that into the buffer. Saving this path off to, say, a `coll` could be a handy way to make playlists or sampler presets.

# `pipe`
Delays numbers, lists of numbers, or symbols. Its help patcher's "lists" tab has an interesting use of 2 `multislider`s. 

If you use it with a list, you have to specify each element's type (i.e. float or int) in the object attributes, which gets annoying for long lists. The "advanced" tab of the help patcher provides a "DelayAnythingWithAnyLength" subpatcher containing a workaround using `coll`. I don't totally understand this subpatcher, though - it has a hacky-looking usage of a `counter`.

Its right inlet accepts transport units (bars, beats, etc.) which seems particularly handy for quantizing.

# `poke~`
Write samples to a `buffer~` by index. Left inlet is value, middle is index, right is channel. Pretty simple!

# `rampsmooth~`
Takes an input signal in the left inlet, an int for rise time in the middle inlet, and another int for fall time in the right outlet, and outputs a linearly slewed signal. A lot like `slide~` but linear. I'm not sure why this takes ints while `slide~` takes floats, but apparently the ints represent samples and that probably has something to do with it. 

# `sah~`
Sample and hold. Right side is trigger input.

# `sampstoms~`
Convert a signal sample value to milliseconds.

# `selector~`
Signal switcher! Just give it the number of inputs as the argument. First inlet selects which of the other inlets to use (by index), and yes you can use a signal there. Naturally it's a little clicky but it should be great for control signals, and maybe other things with a little smoothing. Also, yes, `mc.selector~` is a thing...

# `seq~`
This is interesting! You can record a bunch of events (lists) to arbitrary positions and play them back. The current position for playback and recording is controlled by a signal(!) and the positions are not indices, they are just wherever the signal is at the moment.

It also has a bunch of editing options for adding and deleting events. There is even some pattern matching but I don't totally understand it yet.

Because it's driven by a signal, it's really easy to change rate, reverse, modulate, etc. And of course you can do non-destructive slicing of sample lists which frankly is ridiculous.

I could definitely build my MPC thingy around this. It's really powerful.

And, yes, `mc.seq~` is a thing but how the hell would you use it...?

Make note of this one!

# `slide~`
This is my kind of slew. Takes an input signal in the left inlet, a float for rise time in the middle inlet, and another float for fall time in the right outlet, and outputs a logarithmically slewed signal. Only bummer is you can't use signals for the times. 

# `speedlim`
Throttles messages to a fixed interval. Could be handy for simple quantizing. The `tapin~` help patcher's "avoiding-clicks" tab uses this to throttle delay time messages.

# `vst~`
Use VST plugins. I was having a hard time using VCV with this but it might have been as much VCV's fault as Max's. I seem to remember it being pretty smooth with Microtonic. I'll have to try this again and report back here.

# `waveform~`
Graphical object that lets you view and edit a waveform in a `buffer~`. It could be a really useful way to select loops and slices. You can actually destructively edit. 

# `zigzag~`
Signal triggered `line~`. Docs say it's based on linked list instead of array like `line~`, which allows random access of individual points. In other words, you can set the individual points without having to re-declare the whole list. You can also delete nodes. 

It has a couple modes that allow you to either look up the line index from the signal or trigger the whole envelope (like a gate/trigger signal).

I found this thing via Help > Examples > sequencing-looping > audio-rate-sequencing-looping > 3-two-metronomes . There's some more good stuff in that folder related to conversion from signals to messages.