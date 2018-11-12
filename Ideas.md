# Sampling
Import or record samples and play them back in interesting ways
## Chopping (a la MPC)
Select arbitrary start/stop/loop points and play them back in style
## Crossfading start and end points
Avoid/correct the buzzing/clicking artifacts in loop point modulation
## Aliasing
Create and exploit aliasing artifacts (downsampling/quantization). Tune the aliasing to create phasing, etc.
## Envelope automation
Make new sounds by modulating all available parameters. Bring in friends (amp, pan, filter, delay) and modulate them with the same system to make things more interesting.
## Resampling/live sampling
Print interesting configurations to concrete recordings. Blur the line between sampling and delay.
## Easy wavetables/transwaves
Divide samples into single-cycle loops and transition between them

# Phrase sequencing
Sequence with phrases instead of longer patterns
## Arbitrary events
Work with named parameters instead of numbers
## Record events into phrases
Jam and store notes and tweaks with natural, arbitrary timing instead of forcing into a grid
## Phrase manipulation
Change speed, duration, pitch, feel, & c. locally instead of globally
## Extract & use timing from samples
Steal the groove (skeleton), replace the sounds (meat)
## MPC 
Play back phrases in a pad-bashing trance. Extract timing from good parts. Create more phrases. Rinse repeat.
## Husbandry
Morph phrases to create new ones
## Editing (simple)
Extract pithy bits of longer phrases to make shorter, tighter, more generally useful phrases.

# CV Sequencing
## Clock dividing
Clock dividers are great for polyrhythms. I think they're pretty easy to do with `counter`. There's probably some equivalent signal-rate object. If not I could roll one. 
## Binary counters
Good enough for the Bitranger. Should be fun with samplers. Make a covox for the individual bits and then modulate it, make it sequence-able and provide a preset system. 

# Recording
Use Max like a 4-track (or 999-track)
## Random access
Loop and sequence parts of recorded material
## Varispeed
Record to and play from disk at arbitrary speeds like the best, funnest 4-tracks

# Filters
## Biquad
Master it. Morph for days.
## Parametric EQ
Cut or boost surgically precise notches or wide bands. Morph between them. Use in delay lines for dub action.
## Crossover
Mix the lows from this with the highs from that

# Delays
## Reverb
Create parametric, morphable spaces 
## Sequenced delays
Sequence delay time slopes to create melodies
## Table-based
Use tables for lo-fi delays and more read/write options (overdub, different read/write speeds, etc.) Might need to use oversampling for sample writes faster than 1:1. 

# FM Synthesis
## Dynamic envelopes
Set envelope segments/nodes (amplitudes, times, ramps, etc.)
## Dynamic routing
Dynamically route between operators, including feedback
## Operator groups
Treat multiple operators as one (frequency ratios/offsets, envelope times), make sub-patching and reuse easier
### Additive operators
Create 
## Frequency offset sequencing
Rhythmic beating
## Wavetable
Easily use non-sine waves, transition smoothly (crossfade) between waveforms while phase modulating
## Phase offsets
Create unison effects and expand stereo width using multiple instances of an oscillator with the same parameters besides phase

# LFSRs
I just love LFSRs. By which I don't necessarily mean a pure implementation. I'm cool with looped white noise too. I love the raspy flanging effects you get out of it and the nasty textures. 

I think it would be cool to have a couple of these going on the same table of values, maybe with slightly different pitches, loop times. Maybe invert one of them. Maybe do some funky mixing of them, like multiplication or XOR. Could also modulate them as a pair for more interesting effects. Do things like bit depth or sample rate reduction.

Could get some filters going and then you can get all your percussion and melodics from the same source. These things are great for hi hats and I think they're pretty OK for snares. And there's usually a lot of high frequency content so it'll sound great with low-pass filtering or EQ, maybe with a little dollop of resonance.