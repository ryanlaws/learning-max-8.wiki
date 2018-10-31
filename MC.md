# Overview
MC is really straightforward to work with. It's night and day compared to the polyphony of old. You just throw "mc." in front of the object name and then a `@chans X` attribute, where `X` is the number of channels you want. If you leave attribute that off it will automatically adjust to incoming signals, so you might only have to specify it once.

There's a limit of 1024 instances, which seems generous. Of course, 1024 kB of memory was generous in 1988.

Apparently this functionality is just a wrapper around a lot of the existing objects. This wrapper has a set of common messages that are handy for setting parameters of the aggregate objects. These do things like creating even intervals, harmonics, and diffusion. It's easy to imagine some strong use cases for these: 
- Additive synthesis
- Reverb
- Granular synthesis
- Wavetable synthesis

An existing MC instance receiving one of these messages will just take that shape, no other reconfiguration needed. That means you can easily switch between ways of arranging those instances. So you can have a Karpluss-Strong resonator that turns into a chorus, that turns into a reverb. Probably the best use I can make of this wiki page is to enumerate those messages. 

Some comments on YouTube indicated that not all objects have wrapped versions, but so far I've found one for every object I care about. 

**TODO**: _see if there are more of these - my Google-fu is coming up short finding a comprehensive list..._

# Attributes
## `@chans`
Number of instances (channels). If 0 or omitted, the wrapper will automatically allocate the same number of instances as that of connected objects.
## `@values`
Starting values of each instance. The number of values don't need to match the number of instances - if there's more values, the extras will be ignored, and if there's less, the other instances won't be affected.

# Aggregate control messages
These came from the MC Wrapper Features patcher, available from the "Extra Help" context menu on a lot of the MC objects. There might be others, and some of these I don't totally understand.
## `applyvalues x y z ...`
Sets instance 1 value to `x`, instance 2 value to `y`, instance 3 value to `z`...
## `applyvalues attribute-name x y z ...`
Sets `attribute-name` of instance 1 to `x`, instance 2 to `y`, instance 3 to `z`...
## `chans x`
Set number of instances to `x`
## `deviate y x`
Diffuses instance values in the range `y` around `x` (I don't like the ordering of this but that's OK). Equivalent JS: `x + Math.random() * y`
## `deviate y attribute-name x`
Diffuses instance `attribute-name` values in the range `y` around `x`
## `exponential y x`
Sets instance values to exponential range. For reasons I have yet to understand, negative `y` values yield larger numbers than positive `y` values, at least when `x` is 100.
## `harmonic y x`
Set instance values to overtones. Classic overtone series when `y` is 1. All frequencies equal when `y` is 0. Other values scale based on these (think FM sidebands based on modulator frequency, but just on one side)
## `increment y x`
Steps instance values from `x` in increments of `y`  
## `increment y attribute-name x`
Steps instance `attribute-name` values from `x` in increments of `y`
## `scaledexponential y x`
Sets instance values to exponential range but "scales the output by the channel index". For reasons I have yet to understand, negative `y` values yield larger numbers than positive `y` values, at least when `x` is 100.
## `spread x y`
Evenly spread distance from `x` to `y` across instances' values, including `x` but excluding `y`.
## `spreadexclusive x y`
Evenly spread distance from `x` to `y` across instances' values, not including `x` or `y`.
## `spreadincludefirst x y`
Evenly spread distance from `x` to `y` across instances' values, including `x` but excluding `y`. (Same as `spread`)
## `spreadincludesecond x y`
Evenly spread distance from `x` to `y` across instances' values, excluding `x` but including `y`.
## `spreadinclusive x y`
Evenly spread distance from `x` to `y` across instances' values, including `x` and `y`.
## `subharmonic y x`
Set instance values to undertones. Classic undertone series when `y` is 1. All frequencies equal when `y` is 0. Other values scale based on these but in ways I don't totally understand - integer values look reasonable, though.

# Controlling specific instances
## `setvalue n x`
Set value of instance `n` to `x`. If `n` is 0, set every instances' value to `x` - this has the same effect has sending `x` directly to the object.
## `setvalue n attribute-name x`  
Set value of attribute `attribute-name` of instance `n` to `x`. If `n` is 0, set every instances' value for `attribute-name` to `x`.

# Debugging and monitoring
`jit.cellblock` (the "spreadsheet") seems to be the way to go for monitoring smaller aggregate sets. You can plug an aggregate signal into it and it shows their values in a grid. It's probably less useful for bigger sets.