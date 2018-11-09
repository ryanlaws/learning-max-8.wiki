# Overview
I love samplers. Working with samples is fun. But all samplers I've worked with have limitations that annoy me. Boring sequencers, narrow pitch parameters, frustrating slicing, poor loop control, not enough modulation, awkward voice structures. So I want to make a sampler that doesn't have those annoying limitations.

# What I want to do with it
I want to load samples (old jams, mostly) and mine them for sweet loops, one shots, and phrases. Then I want to play back layers of these immediately, without any switch in context, preferably controlled by drum pads or the like. 

Then I want to record those pad hits to sequences to start forming the basis of tracks. Then I want to be able to edit those sequences (in some simple, intuitive, non-nerdy way) and play them back in novel ways - different speeds, different pitches, maybe with some looping options. 

Then I want to record the playbacks of those sequences, layer them, mute and mix. Have some kind of larger construct that maybe isn't exactly a pattern but is a collection of tracks/sequences and some parameters associate with them, and create some nice way to transition between them.

At that point I should have some tracks!

# How I want to do it
I'm asking a lot of this thing so I'm going to have to develop it iteratively. Figuring out how to load old jams, slice them up in a very basic MPC-like way, and bash pads sounds like a great start. As I work with that I should get more ideas about how I want this to work. 

I think this is a good fit for a "project", which I haven't worked with before. I think this will help manage encapsulation and all the various patches and sub-patches and reusable components I'm going to need.

# Ingredients
- [ ] Load samples
- [ ] Get pad information from MIDI
- [ ] Create slices
- [ ] Play back slices
- [ ] Associate slice data with a pad
- [ ] Record sequences
- [ ] Play back sequences
- [ ] Trim/edit sequences (keep it simple!)
- [ ] Save all data to disk
- [ ] Load all data from disk

# Extra credit
- Modulate loop points (++ with crossfading)
- Map CCs to parameters
- Phase modulation (i.e. Yamaha FM with arbitrary samples)
- Delay lines - echo, chorus, reverb, physical modeling, looping
- Record to buffer
- Resample into buffer
- Use buffer as a delay line
- Create new buffer from slices
- Cross-modulate (e.g. ring) of slices
- Sequence external MIDI
- Record arbitrary event types (e.g. sample parameters, transport, tempo, looping, pad assignment)
- Granular synthesis
- Filters