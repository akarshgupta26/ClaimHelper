# ClaimHelper (Fabric, Minecraft 26.4, client-side)

Made by Mewzo26 | @mewzogotpaws

## Build
GitHub: put the CONTENTS of this folder at the root of your repository (including the hidden
.github folder), push, open the Actions tab, then download the ClaimHelper-jar artifact and unzip it.

PC: install JDK 25 and Gradle 9.8.0, then run `gradle build`. The jar is in build/libs.

## Install
Fabric Loader 0.20.1 and Fabric API for 26.4, then put the jar in the mods folder.

## Keys (rebind in Options > Controls)
Right Alt: GUI (also /claimhelper)    K: preview camera    J: switch drag target
Arrows: move left/right/forward/back    PageUp/PageDown: move up/down

## Flow
1. Setup tab: enter the size, then "Show box at me", "Corner at coords" or "Center at coords".
2. Move tab: adjust the box, Pos1 or Pos2.
3. "Set Pos1 / Pos2 on server" (sends //pos1 and //pos2). Without permission for those,
   use //wand and left/right click the highlighted blocks (blocks in the air can't be clicked).
4. Click Yes/No in chat to expand, then name the region, then add members or owners.

## Commands the mod sends
//wand, //pos1, //pos2, //expand, /rg claim, /rg addmember, /rg addowner, /rg list, /rg info

## Discord logo (optional)
Save the official logo as src/main/resources/assets/claimhelper/textures/gui/discord.png
