# first steps to using the library
1. Follow the [user setup guide](https://github.com/lotok14/LTKLib/tree/main#user-setup-guide) from the readme
2. In your `.csproj` file add a reference to the LTKLib dll like this:
```csproj
<Reference Include="LTKLib">
	<HintPath>[...]\ultimate chicken horse\BepInEx\plugins\LTKLib\LTKLib.dll</HintPath>
</Reference>
```
(replace [...] with the path to your game folder)