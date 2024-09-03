## Available AnimationBarks
As mentioned in the character barks overview, there are a number of AnimationBarks that are not used by the vanilla PC soundsets. The ones most likely to be of interest/use to most people are those related to spell casting. Specifically:
```
Cast
CastDirect
CastLong
CastShort
CastTouch
CastYourself
Omnicast
Precast
```
There are two animation components when casting a normal spell. The first occurs during the "wind-up", where the character will perform some wavy hand movements, typically with some VFX attached. This is the `Precast`. The length of this animation is variable depending on the nature of the spell being cast. The second occurs when the spell itself actually fires. This will be whatever particular category that spell belongs to. `CastLong`, `CastTouch`, etc. 

Note that anything that removes the casting animation, like Quickened metamagic, will naturally also remove the AnimationBark/s.

## Adding AnimationBarks
In the case of casting chants, the template's Asks blueprint in Main.cs already has placeholder AnimationBarks. However, they have empty `Entries` fields, so they don't do anything by default. In order to add custom chants, we need to do two things. The first is to populate the Entries lists of those AnimationBarks we want to fire, and the second is to prevent vanilla generic chants from playing when the user of our soundbanks casts. You will have noticed that all player/mercenary characters use shared chanting audio for spell casting.