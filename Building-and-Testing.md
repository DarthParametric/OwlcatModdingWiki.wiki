## Build in Visual Studio
Load the project solution in VS. Right click on the project in the Solution Explorer and choose Build. In the output window at the bottom of the screen you'll see the result. If everything worked as intended, you should see a `Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped` message. 

VS will automatically create a folder for your mod in the game's Mod folder (if it doesn't already exist) and copy the the mod's DLL, Info.json, your soundbank, and SoundbanksInfo.xml to that folder. It will also zip up your mod's content ready for distribution, which you can find in `<ProjectName>\<ProjectName>\bin\Debug\`, although note that this will be deleted when you perform a Clean.

With the mod built and exported, it's time to test it in-game.

## Testing the Mod
Run the game. You may want to open the Unity Mod Manager window at the main menu to confirm that your mod shows up in the list and that it is active. You have two options for an initial test. Either quickly start a new game, or load an existing game and hire a mercenary. Either way only requires skipping through to the end of character creation to the Voice selection window. 

Now the moment of truth. You should see your custom voice in the list below all the vanilla voices for whichever gender you assigned it to. Click on it to confirm you get sound playback. Click on it multiple times to confirm you're getting a randomised selection from your assigned samples. Click on some of the vanilla voices to compare the volume of their sounds to the volume of yours. Make a note if it needs to be adjusted either up or down later in Wwise. Also make sure that the music is being correctly ducked (i.e. its volume lowers) when your voice plays, and that there is no unwanted distortion or reverberation. 

