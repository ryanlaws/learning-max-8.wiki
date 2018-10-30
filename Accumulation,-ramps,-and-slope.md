For my first Max rodeo, I always did this type of thing with `line~` for one shots or `phasor~` for repeating values. 

This time around, I'm seeing more value in `+=~`, which you can just leave running and then intercept with "gate" signals. Also this lets you describe the ramp in terms of slope rather than frequency or time, collapsing it into one value. I'm not sure precisely what the slope represents, but it's got something to do with the sampling rate.

It's convenient to be able to collapse that slope into one number that you can easily pass around. You can pop it into a list, or any other construct that can store and recall numbers. And because it's just a number, you can put it into a signal easily and manipulate it at that level. 

You can also slew between slopes for "acceleration". You can also avoid at least the additional math often required with `phasor~`, depending on the use case. And you can reset the accumulator using a `click~` or the like.