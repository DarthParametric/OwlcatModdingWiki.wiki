This page provides a basic guide for creating a new, standalone soundbank for PCs or mercenaries in Wrath of the Righteous. The soundbank will be appended to the list of available choices in the Voice list of the character creator. It won't replace any of the default vanilla soundbanks. The soundbank itself needs to be created in Wwise. A Unity Mod Manager C# mod is required to generate a new barks blueprint and have the game load the soundbank.

## Overview of Character Barks
Before beginning, it is instructive to examine the existing vanilla player soundsets to understand how they work. [BubblePrints](https://github.com/factubsio/BubblePrints) is recommended, although you can also look at the appropriate JSON blueprint (`.jbp`) found in blueprints.zip in the game's install folder using Notepad++ or other text editor if you prefer.

Start by searching for `PC_Female_Cunning_Barks` in BubblePrints (alternatively, `PC_Female_Cunning_Barks.jbp`). This has the most barks of all the vanilla player soundsets, so it's a useful template for custom soundsets. The first thing to note is that the type is a `UnitAsksList` blueprint. This is where we'll need UMM to inject our custom blueprint. In the Component list we can see a couple of items of note up the top, like the `PreviewSound` (what you hear when you click on the name in the Voices list in the character creator), which we'll circle back to later.

The meat of the blueprint is the actual Barks themselves, starting with `Aggro`. Each of these have one or more `AkEvent` entries, which are the in-game triggers that fire a given audio file. This is part of the "AkSoundEngine", i.e. the game engine side of Wwise. The Asks blueprint links a particular AkEvent to a particular Bark. In Wwise you link your audio to Events which match the AkEvent names in your soundbank. The Barks also have a set of variables that control things like whether a sound will interrupt an already playing sound, the cooldown before one of the Bark's AkEvents can trigger again, the random chance of an AkEvent actually triggering a sound, etc.

Note that there are a couple of Barks that have no AkEvents defined: `RefuseUnequip` (presumably for curses), `StormRain`, and `StormSnow`. The last Bark is `AnimationBarks`. This is a particular sub-class of Barks that, as the name suggests, are linked to specific animations. Thus they have an `AnimationEvent` as well as an AkEvent. The vanilla player soundsets only have two defined, `AttackShort` and `CoupDeGrace`, but there are number of others available.

On a final note, this is the full array of available root Barks, as defined in `Kingmaker.Visual.Sound.UnitAsksComponent.Bark`. However, as noted above there are a number of additional AnimationEvents that can potentially be added to a soundset. These are defined in `Kingmaker.Visual.Sound.MappedAnimationEventType`. Of primary interest for player/merc soundsets are the spell casting AnimationEvents, which will be covered later.

## Initial C# Project Creation
In order to create the mod, we'll make use of an Owlcat NuGet template which will automate most of the tedious grunt work. Go to the [OwlcatNuGetTemplates](https://github.com/xADDBx/OwlcatNuGetTemplates) repository and follow the instructions in the readme to install the `wrathsoundvoicemod` template. If you already have Visual Studio installed then you can skip to the last three steps covering adding NuGet as a source, installation of the `Owlcat.Templates` package, and the creation of your project using the `wrathsoundvoicemod` template. The template not only creates the C# project, it also creates a Wwise project as well in the same folder.

**N.B.:** If you plan on uploading your mod to Github, once your project setup has been finalised open the `.gitignore` in the project's root folder in a text editor like Notepad++, scroll to the bottom, and add a new line `WrathWwiseTemplate/` (note the trailing slash). This will prevent your entire Wwise project from also being uploaded to the repository, only uploading the source code.

Open `Main.cs` in Visual Studio. Scroll right down to the bottom and find the line:

`BlueprintRoot.Instance.CharGen.m_MaleVoices = BlueprintRoot.Instance.CharGen.m_MaleVoices`

If you plan on creating a soundset for male characters then you don't need to change anything. However, if you want to create a soundset for female characters then you need to change this line to:

`BlueprintRoot.Instance.CharGen.m_FemaleVoices = BlueprintRoot.Instance.CharGen.m_FemaleVoices`

Save `Main.cs`.

For a generic soundset, you shouldn't need to do anything more at this point than an initial Build and Clean in Visual Studio to make sure the Assembly Publicize step takes place and everything is working correctly without any errors. If you wish to add additional AnimationEvents then that will require editing the blueprint in `Main.cs`, which will be covered later.

## Creating the Soundbank in Wwise
If you are completely unfamiliar with Wwise, it is strongly advised that you make use of the official tutorials which cover the basics of the program's layout, conventions, and workflow. Have a look at the "Wwise-101" introductory tutorial series page on their [website](https://www.audiokinetic.com/en/courses/wwise101/) or its [playlist](https://www.youtube.com/playlist?list=PLXMeprTk4ORPxeFVB6o5t1_IHyHkf4BgOc) on their Youtube channel.

A Wwise version that is compatible with the game is required. As of Wrath v2.3.3, Wwise 2019.2.15 is suitable. Download the Audiokinetic launcher (requires creation of an account) and install Wwise. It's recommended to create and archive an offline installer (~500mb) for potential later use.

Open the `WrathTemplate.wproj` that the NuGet template created. You will find the project has a pre-generated set of Events matching your project name. These match the AkEvent names in your blueprint in the C# project. Additionally, all the necessary audio buses and game syncs have been created to match the settings used by Owlcat for the vanilla PC soundsets.

Go to the Audio tab. In the `Actor-Mixer Hierarchy`, go to `Default Work Unit` -> `Voices_Root`. As the name suggests, this is the root container for your custom audio. Inside it are two sub-containers. The first, `Asks`, will hold the majority of your audio, all the sounds that will occur during actual gameplay. The second, `Character_Creator_Sample`, is purely for the preview sounds heard when clicking on the voice in the character creator. They are split this way because vanilla soundsets use a separate dedicated soundbank to hold all the PC voice preview sounds. Since our bank will always be loaded into memory we don't need a separate preview bank.

