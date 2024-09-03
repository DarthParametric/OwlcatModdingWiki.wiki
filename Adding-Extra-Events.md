## Available AnimationBarks
As mentioned in the character barks overview, there are a number of AnimationBarks that are not used by the vanilla PC soundsets. The ones most likely to be of interest/use to most people are those related to spell casting. Specifically:
* Cast
* CastDirect
* CastLong
* CastShort
* CastTouch
* CastYourself
* Omnicast
* Precast

There are two animation components when casting a normal spell. The first occurs during the "wind-up", where the character will perform some wavy hand movements, typically with some VFX attached. This is the `Precast`. The length of this animation is variable depending on the nature of the spell being cast. The second occurs when the spell itself actually fires. This will be whatever particular category that spell belongs to. `CastLong`, `CastTouch`, etc. 

Note that anything that removes the casting animation, like Quickened metamagic, will naturally also remove the AnimationBark/s.

### Adding AnimationBarks
In the case of casting chants, the template's Asks blueprint in Main.cs already has placeholder AnimationBarks. However, they have empty `Entries` fields, so they don't do anything by default. In order to add custom chants, we need to do two things. The first is to populate the Entries lists of those AnimationBarks we want to fire, and the second is to prevent vanilla generic chants from playing when the user of our soundbanks casts. You will have noticed that all player/mercenary characters use shared chanting audio for spell casting, and that these are not specified in the vanilla blueprints. They are controlled separately.

## Disable Vanilla Chanting
There's a series of checks that the engine does to determine whether or not a chant should play, and what chant sound to use. For our purposes the only relevant part is that one of the checks run is `SilentCaster`. This determines whether or not the unit in question can vocalise, which is either flagged in their unit blueprint or inflicted by a status condition like polymorph. We can use this to our advantage by patching this check and forcing it to return true when it is run on a unit with our soundbank, thereby preventing the vanilla chants from playing. To do that we'll need to make some code additions.

### Adding a Dummy Blueprint Component
Open the project solution in Visual Studio. Open Main.cs and near the to find the following section:
```csharp
    [HarmonyPatch]
    public static class Soundbanks
```

Right above that, add a new blank line and then paste in the following:
```csharp
    public class NoCastChants : BlueprintComponent { }
```

Now scroll down to until you find `static void AddAsksListBlueprint()` and select the following section:
```csharp
            blueprint.ComponentsArray =
            [
                new UnitAsksComponent()
            {
                OwnerBlueprint = blueprint,
```

Replace it with the following:
```csharp
            blueprint.ComponentsArray =
            [
                new NoCastChants() { },

                new UnitAsksComponent()
            {
                OwnerBlueprint = blueprint,
```

What we're doing is creating a custom, empty component in this blueprint called `NoChantCasts`. This will be unique to units that are using our soundset. Now we have a way to identify said units when the `SilentCaster` check is run.

### Patching SilentCaster
Scroll right down to the bottom of the file, and select this section:
```csharp
                    .Append(blueprint.ToReference<BlueprintUnitAsksListReference>())
                    .ToArray();
        }
    }
```

Replace it with this:
```csharp
                    .Append(blueprint.ToReference<BlueprintUnitAsksListReference>())
                    .ToArray();
        }

        [HarmonyPatch(typeof(UnitEntityData), nameof(UnitEntityData.SilentCaster), MethodType.Getter)]
        [HarmonyPostfix]
        static void Patch(ref bool __result, UnitEntityData __instance)
        {
            if (__instance.Descriptor.Asks.GetComponent<NoCastChants>() is not null)
            {
                __result = true;
            }
        }
    }
```

This patches the `SilentCaster` check to make it look for the presence of the `NoCastChants` component on the unit being passed to it. If the component is present, then `SilentCaster` will return true (i.e. that the unit does not vocalise) regardless of any regular circumstances, thereby disabling the vanilla chants.

At this point you can save Main.cs and Build your project to test the patch is working. Load up a save that has a unit with your soundset and have it cast some spells. Remember these need to be regular spells, not Quickened ones. If all went to plan then you should be getting the regular casting animations but no chanting sounds.

## Add Chant Entry Data
Now that 