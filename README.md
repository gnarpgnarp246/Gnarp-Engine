# Gnarp Engine
Private source preview for Windows by gnarpgnarp246 / xp0nh3d_.

Based on JS Engine, Psych Engine and Friday Night Funkin'. See LICENSE.md and the in-game credits in source/CreditsState.hx. The game icon was redrawn from artwork by boxxycat.

## Contents
The ZIP contains the engine source, Haxe project configuration, core tests and an empty mods directory. Extract it before working on the project. No song packs, personal mods, local saves, binaries or asset libraries are included. Building a playable copy requires the separate engine assets and Haxe dependencies.

## Testing
From the extracted directory with Haxe installed, run `haxe -cp core -cp tests -main FreeplayDataTest --interp`.

Android support is experimental. No APK is included.
The mobile prototype maps simultaneous screen touches to equal-width gameplay lanes. Only the lane mapping has been tested. Menus and native dependencies still need porting.
