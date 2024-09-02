In order to create the mod, we'll make use of an Owlcat NuGet template which will automate most of the tedious grunt work. Go to the [OwlcatNuGetTemplates](https://github.com/xADDBx/OwlcatNuGetTemplates) repository and follow the instructions in the readme to install the `wrathsoundvoicemod` template. If you already have Visual Studio installed then you can skip to the last three steps covering adding NuGet as a source, installation of the `Owlcat.Templates` package, and the creation of your project using the `wrathsoundvoicemod` template. The template not only creates the C# project, it also creates a Wwise project as well in the same folder.

**N.B.:** If you plan on uploading your mod to Github and don't want the Wwise project folder also being uploaded, once your project setup has been finalised open the `.gitignore` file in the project's root folder in a text editor like Notepad++, scroll to the bottom, and uncomment the line `WrathWwiseTemplate/` (note the trailing slash). This will result in only uploading the C# source code. By default only select Wwise folders are set to be ignored by Git.

Open `Main.cs` in Visual Studio. Scroll right down to the bottom and find the line:

```csharp
BlueprintRoot.Instance.CharGen.m_MaleVoices = BlueprintRoot.Instance.CharGen.m_MaleVoices
```

If you plan on creating a soundset for male characters then you don't need to change anything. However, if you want to create a soundset for female characters then you need to change this line to:

```csharp
BlueprintRoot.Instance.CharGen.m_FemaleVoices = BlueprintRoot.Instance.CharGen.m_FemaleVoices
```

Save `Main.cs`.

For a generic soundset, you shouldn't need to do anything more at this point than an initial Clean in Visual Studio to make sure the Assembly Publicize step takes place. Don't perform a Build yet or you'll get an error about missing files. If you wish to add additional AnimationEvents then that will require editing the blueprint in `Main.cs`, which will be covered later.
