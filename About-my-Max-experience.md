# History (brief, uninteresting)
I bought Max 6 in 2014. I had some fun with it, learned some basics, and made some neat (if simple and/or messy) noisemakers. However, didn't make anything substantial with it. 

Probably the most interesting and complex thing I made was using Max's Javascript implementation to create a sprite editor for the Novation Launchpad. I don't plan to share that but it was kind of cool. More significantly, this set me on a long tangent trying to figure out how to do interesting MIDI stuff with Javascript, outside of Max, which led to me more or less abandoning Max.

# Why I'm back
I spent quite a while being preoccupied with figuring out how to control MIDI hardware using Javascript. I got bored with this, but didn't admit it to myself until very recently. At this point it's more interesting to me to create tools that really inspire me, instead of doing stupid MIDI tricks with old hardware or chasing the GAS dragon. Therefore, I upgraded to Max 8 and based on the short amount of time I've spent with it, it feels like the right path for my sound exploration.

I might return to the Javascript (or Clojure or whatever) MIDI thing, but for now I'm more interested in figuring out what I really enjoy, without wrestling with hardware constraints. If and when I do go back to the MIDI thing, having some Max proficiency under my belt can only help with prototyping. Max 8's Node integration should make it easier than before to create modules that work both inside and outside the boundaries of the Max environment.

Basically, I would like to focus on interesting problems and possibilities in sound, rather than dealing with existing accidental complexity in MIDI land.

# Things I had fun with in Max before
## `phasor~`
This was, and probably still is, my favorite object in Max. There's so much you can do with ramps that go from 0 to 1 forever:
- Looping sample playback
- FM synthesis
- Pulsewidth modulation
- Metronomes
- Waveshaping
- Phasing tricks

Of course almost all of these require other objects to be interesting but `phasor~` is the backbone.

## `buffer~`
I have a long time obsession with getting the most out of a sample, so naturally I love this object. Being able to plug a `phasor~` and some math objects into this thing and just play arbitrary sections of a sample is inspiring, and it's easy to imagine how this could scale up into some very cool stuff.

## `tapin~` and `tapout~`
## `preset`

# Things that confused me in Max that I would like to learn better
## `pattr` and fam
## `biquad~`
## `preset`
## `zl`

# Things I'm excited about in Max 8
## `mc`
This is a pretty big deal. I never completely got my head around polyphony in Max 6, and I never got to build that sequence-able mixer. This should open that all up.
## Node integration
This will make it way less awkward for those times when some code is way more elegant than a spaghetti patch.