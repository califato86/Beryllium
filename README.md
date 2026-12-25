# Beryllium
Yet Another Optimization Mod


Beryllium is (yet another) optimization mod for Minecraft Fabric 26.2, which so far **fecks a lot with how chunks are handled and saved**. Most notable achievement is **compressing world (whiles still being able to play it live, this is not zipping world) from around 30GB to 13.5GB**. I made my own region file to store the minecraft world, compressed with ZSTD 15 (automatic during world save) algorithm which is way more efficient for compression and fast enough for gameplay, compared to Minecraft's default algorithm (ZLib). 

**_PLEASE do NOT delete this mod unless you CONVERTED THE WORLD BACK TO MINECRAFT'S DEFAULT WORLD FILE (MCA)!
_**
This mod automatically converts any played world's file from MCA (Minecraft Anvil region) to experimental BRG (Beryllium Region). This mod works similarly to LinearReader mod https://www.curseforge.com/minecraft/mc-mods/linearreader

The main reason why I try do it myself mostly because LinearReader for some reason doesn't work on my server, and I want to learn how it works.
