1. Download the plugin through the marketplace for a UE version you have currently have
2. Open the command prompt 
3. Run this command to build the plugin

> "**%UNREAL_DESIRED%**/Engine/Build/BatchFiles/RunUAT.bat" BuildPlugin -Plugin="**%UNREAL_CURRENT%**/Engine/Plugins/Markeplace/BlueprintAssist/BlueprintAssist.uplugin" -Package="**%OUT_LOCATION%**" -CreateSubFolder

Example: Building for desired version `UE_5.0EA` and our current version is `UE4.26`.

> "**C:/Program Files/Epic Games/UE_5.0EA/Engine/Build/BatchFiles/RunUAT.bat**" BuildPlugin -Plugin="**C:/Program Files/Epic Games/UE4.26/Engine/Plugins/Marketplace/BlueprintAssist/BlueprintAssist.uplugin**" -Package="**C:/TempBlueprintAssist**" -CreateSubFolder

4. Copy the built plugin from your package location (C:/TempBlueprintAssist) into either
    * Project plugin location `%PROJECT_DIR%/Plugins`
    * Engine plugin marketplace folder `C:/Epic Games/UE_5.0EA/Engine/Plugins/Marketplace`

---

## *Note: All files in the package location will be deleted, so make you are packaging to an empty folder! In the example we use C:/TempBlueprintAssist*

