1. Download the plugin through the marketplace for a newer version of the engine
2. Open the command prompt
3. Build the plugin for your version of unreal using the command below

> "**%UNREAL_OLD%**\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin -Plugin="**%UNREAL_CURR%**\Engine\Plugins\Markeplace\BlueprintAssist\BlueprintAssist.uplugin" -Package="**%OUT_LOCATION%**" -CreateSubFolder

An example of the command filled in (we want to build for version 4.20 and our current version is 4.23):
> "**C:\Epic Games\UE_4.20\Engine\Build\BatchFiles\RunUAT.bat**" BuildPlugin -Plugin="**C:\Epic Games\UE_4.23\Engine\Plugins\Marketplace\BlueprintAssist\BlueprintAssist.uplugin**" -Package="**C:\TempFolder**" -CreateSubFolder

**Note:** *All files in the %OUT_LOCATION% folder will be deleted! So make you are packaging to an empty folder. In the example we use C:\TempFolder*

