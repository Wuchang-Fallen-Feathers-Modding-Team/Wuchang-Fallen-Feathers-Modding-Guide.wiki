> [!IMPORTANT]
> Once the progression is done for [Mod Packaging](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Packaging-Mods), we need to install the packaged mod files for the game.

## Step 1: Find Your Mod

Relocate to your output folder. 

You will find the chunk-assigned results in: 

> \WindowsNoEditor\ProjectName\Content\Paks

<img alt="UE5PAKFolder" src="https://github.com/user-attachments/assets/f093a6ef-d5dd-4c9e-8c29-1987e4e7c15e" />

There should be a total of 2 files, which are: 

> pakchunk[YourChunkID]-WindowsNoEditor.pak

> [!NOTE]
> What you found are the pakchunks you set up with UE, which are the completed mod files.

## Step 2: Rename Your Mod
Rename the files in your favor with `_P` at the end of their names for the PAK file. This action will cause the game to load mod files and assign them to your Game Directory.

*Example:

> TestMod_P.pak

## Step 3: Install Your Mod
Copy the 3 files from the build folder into the game's Paks folder.
You can create a new subfolder inside the Paks folder and name it `~mods`. Move your files into the new subfolder.

![450893218-47004f56-aa7a-40b8-9df2-3a639af7d885](https://github.com/user-attachments/assets/cf391b87-8679-4418-aa4a-41ffb780d205)

*Example:

> D:\Steam\steamapps\common\StellarBladeDemo\SB\Content\Paks\ ~mods

> [!CAUTION]
> Don't install multiple mods that replace the same asset in the game, or they will conflict.