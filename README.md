# RockSalt_2

RockSalt is a snowbound cabin crime story made for the NFTS MA Synthespians module.

- Engine: Unreal Engine 5.5 (Blueprint project, no game C++ module)
- Audio: Wwise 2024.1.8 integration (`Plugins/Wwise*`, Wwise project in `RockSalt2/`)
- Flow: `MenuLevel` (Play / Credits / Quit) opens `LowPolySnowForest/Maps/Demo_Map`, which ends in `Ending/Wbp_EndingOptions` (two endings)

## Packaging a Windows build for itch.io

Unreal Engine 5 has no browser (HTML5/WebGL) target, and Windows builds have to be packaged on Windows.

1. Install Unreal Engine 5.5 and Visual Studio 2022 with the "Game development with C++" workload. The Wwise plugins are compiled from source because their `Binaries/` folders are git-ignored.
2. Open `RockSalt2.uproject` and let it rebuild the plugins.
3. Package from `Platforms > Windows > Package Project` (Shipping), or run:

   ```
   RunUAT.bat BuildCookRun -project="%CD%\RockSalt2.uproject" -platform=Win64 -clientconfig=Shipping -build -cook -stage -pak -iostore -package -archive -archivedirectory="%CD%\Release"
   ```

   Only `MenuLevel` and `Demo_Map` are cooked (`MapsToCook` in `Config/DefaultGame.ini`). The asset-pack demo maps are left out to keep the download small.
4. Zip the contents of `Release/Windows/` so `RockSalt2.exe` sits at the top of the zip, then upload it to itch.io as a Windows executable.
