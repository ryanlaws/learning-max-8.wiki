# Overview
MC is really straightforward to work with. It's night and day compared to the polyphony of old. You just throw "mc." in front of the object name and then a `@chans X` attribute, where `X` is the number of channels you want. If you leave attribute that off it will automatically adjust to incoming signals, so you might only have to specify it once.

Apparently this functionality is just a wrapper around a lot of the existing objects. This wrapper has a set of common messages that are handy for setting parameters of the aggregate objects. These do things like creating even intervals, harmonics, and diffusion. It's easy to imagine some strong use cases for these: 
- Additive synthesis
- Reverb
- Granular synthesis
- Wavetable synthesis

An existing MC instance receiving one of these messages will just take that shape, no other reconfiguration needed. That means you can easily switch between ways of arranging those instances. So you can have a Karpluss-Strong resonator that turns into a chorus, that turns into a reverb. Probably the best use I can make of this wiki page is to enumerate those messages (**TODO**). 

Some comments on YouTube indicated that not all objects have wrapped versions, but so far I've found one for every object I care about. 

# Aggregate control messages
**TODO**
# Controlling specific instances
**TODO**
# Debugging and monitoring
`jit.cellblock` (the "spreadsheet") seems to be the way to go for monitoring smaller aggregate sets. You can plug an aggregate signal into it and it shows their values in a grid. It's probably less useful for bigger sets.