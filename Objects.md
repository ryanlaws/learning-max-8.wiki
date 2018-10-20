# `pipe`
Delays numbers, lists of numbers, or symbols. Its help patcher's "lists" tab has an interesting use of 2 `multislider`s. 

If you use it with a list, you have to specify each element's type (i.e. float or int) in the object attributes, which gets annoying for long lists. The "advanced" tab of the help patcher provides a "DelayAnythingWithAnyLength" subpatcher containing a workaround using `coll`. I don't totally understand this subpatcher, though - it has a hacky-looking usage of a `counter`.

Its right inlet accepts transport units (bars, beats, etc.) which seems particularly handy for quantizing.  

# `speedlim`
Throttles messages to a fixed interval. Could be handy for simple quantizing. The `tapin~` help patcher's "avoiding-clicks" tab uses this to throttle delay time messages.