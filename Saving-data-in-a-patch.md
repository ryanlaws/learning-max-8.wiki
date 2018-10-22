`coll` is the obvious and most flexible way to save numbers. But if you just need to look up one number by another, `table` seems easier to work with. 

`table` also offers some interesting features that I don't think `coll` has like "load mode", where every incoming value is saved, and a `bits` message you can send to it that sends out the stored number as bits. The latter could be handy for step sequences. It knows a ton of messages, maybe more than `coll`. The only potential bummer about it is that it will send 0 even when it's empty.

Also if you are storing a really small set of numbers (say, 5 or less), and you don't care about saving them to disk, `pack` takes an `nth` message to spit out one number. It's 1-indexed.

The name of the object is global unless you do the so-called `#0` trick, where you prepend the object name with `#0`. 