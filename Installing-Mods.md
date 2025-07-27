# Wuchang: Fallen Feathers - Mod Installation Guide

## Overview

This guide covers the complete process of installing packaged mod files for Wuchang: Fallen Feathers. **Installation methods differ significantly** between game platforms, so follow the section that matches your game version.

> [!IMPORTANT]
> Before proceeding, ensure you have completed the [[Mod Packaging](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Packaging-Mods)] process. This guide assumes you have successfully created your mod package files.

---

## Prerequisites: [Wuchang Mod Enabler](https://ayakamods.cc/mods/wuchang-mod-enabler.819/)

> [!WARNING]
> **Essential Requirement: Mod Enabler Installation**
> 
> Before installing any mods, you **MUST** install the [[Wuchang Mod Enabler](https://ayakamods.cc/mods/wuchang-mod-enabler.819/)] first. Without this mod enabler, your mods will not load in the game.

### Installing Wuchang Mod Enabler

1. Download the [Wuchang Mod Enabler](https://ayakamods.cc/mods/wuchang-mod-enabler.819/) from AyakaMods
2. Follow the installation instructions provided with the mod enabler
3. Verify the enabler is working by launching the game once
4. Only proceed with mod installation after confirming the enabler functions correctly

> [!NOTE]
> The Wuchang Mod Enabler acts as a bridge that allows the game to recognize and load custom mod files. All mod installations depend on this foundational tool.

---

## Platform Differences Overview

| Platform | Naming Convention | Installation Location | Special Requirements |
|----------|-------------------|----------------------|---------------------|
| **Xbox Game Pass PC** | `Project_Plague-WinGDK_4_P.pak` | Game's main Paks folder | Specific naming required |
| **Steam/Epic** | `[AnyName]_P.pak` | `~mods` or `LogicMods` subfolder | Flexible naming with `_P` suffix |

---

## Step 1: Locating Your Packaged Mod Files

After completing the packaging process, navigate to your designated output folder to find your mod files.

### File Location Structure
Your packaged mod files will be located at:
```
[OutputFolder]\WindowsNoEditor\[ProjectName]\Content\Paks\
```

![Mod Package Location](https://github.com/user-attachments/assets/f093a6ef-d5dd-4c9e-8c29-1987e4e7c15e)

### Expected Files
You should find **1 file** in this directory:
- `pakchunk[YourChunkID]-WindowsNoEditor.pak`

> [!NOTE]
> These pakchunk files represent your completed mod files created during the Unreal Engine packaging process.

---

## Step 2: Platform-Specific Installation

Choose the installation method that matches your game platform:

### Xbox Game Pass PC (Microsoft Store)

#### Naming Requirements
For Xbox Game Pass PC, you **must** use the specific naming convention:

**Required filename**: `Project_Plague-WinGDK_4_P.pak`

#### Renaming Process
1. Locate your pakchunk file: `pakchunk[YourChunkID]-WindowsNoEditor.pak`
2. Rename it to: `Project_Plague-WinGDK_4_P.pak`

#### Installation Location
- Navigate to your Xbox Game Pass game directory
- Place the renamed file directly in the main `Paks` folder
- Path example: `C:\XboxGames\WUCHANG- Fallen Feathers\Content\Project_Plague\Content\Paks\`

<img alt="XboxGamePassPAKFolder" src="https://github.com/user-attachments/assets/0492e483-c307-48bc-90ad-c510243f3701" />

> [!WARNING]
> **Xbox Game Pass Specific Requirements**
> 
> - The exact filename `Project_Plague-WinGDK_4_P.pak` is **mandatory** for Xbox Game Pass
> - Do not create subfolders - place files directly in the main Paks directory
> - Failure to use the correct naming will prevent the mod from loading
> - Ensure Wuchang Mod Enabler is properly installed and functioning

---

### Steam/Epic Games Store

#### Naming Requirements
For Steam/Epic versions, you have **flexible naming** with one requirement:

**Required format**: `[YourModName]_P.pak`

#### Renaming Examples
- `MyAwesomeMod_P.pak`
- `CharacterSkin_P.pak`
- `TestMod_P.pak`

#### Installation Location Options
You have **two installation folder options**:

**Option 1: ~mods folder (Recommended)**
1. Navigate to: `[GameDirectory]\Project_Plague\Content\Paks\`
2. Create a new folder named `~mods`
3. Place your mod files inside this folder

**Option 2: LogicMods folder**
1. Navigate to: `[GameDirectory]\Project_Plague\Content\Paks\`
2. Create a new folder named `LogicMods`
3. Place your mod files inside this folder

#### Installation Process
1. Rename your pakchunk file: `pakchunk[YourChunkID]-WindowsNoEditor.pak` → `[YourModName]_P.pak`
2. Copy this one file (`.pak`) to your chosen subfolder
3. Path examples STEAM:
   - `D:\Steam\steamapps\common\Wuchang Fallen Feathers\Project_Plague\Content\Paks\~mods\`
   - `D:\Steam\steamapps\common\Wuchang Fallen Feathers\Project_Plague\Content\Paks\LogicMods\`
3.5. Path examples EPIC:
   - `D:\Epic Games\Wuchang Fallen Feathers\Project_Plague\Content\Paks\~mods\`
   - `D:\Epic Games\Wuchang Fallen Feathers\Project_Plague\Content\Paks\LogicMods\`

<img alt="SteamPAKFolder" src="https://github.com/user-attachments/assets/ab231a31-0894-4729-b149-13f11527b928" />

> [!TIP]
> **Steam/Epic Advantages**
> 
> - Flexible mod naming allows for better organization
> - Subfolder structure keeps mods separate from game files
> - Easier to manage multiple mods simultaneously
> - Works with both Steam and Epic Games Store versions

---

## Step 3: Verification and Testing

### Pre-Launch Checklist
- ✅ Wuchang Mod Enabler installed and functional
- ✅ Correct file naming for your platform
- ✅ Files placed in proper directory 
- ✅ One .pak file copied correctly
- ✅ No file conflicts with other mods

### Testing Your Installation
1. Launch the game normally
2. Check for mod functionality in-game
3. Monitor for crashes or conflicts
4. Verify assets load correctly
5. Confirm mod enabler is detecting your mods

---

## Troubleshooting

### Common Installation Issues

#### Mod Not Loading
- **First Check**: Verify Wuchang Mod Enabler is properly installed and functioning
- **Xbox Game Pass**: Verify exact filename `Project_Plague-WinGDK_4_P.pak`
- **Steam/Epic**: Ensure filename ends with `_P.pak`
- **All Platforms**: Check file placement in the correct directory

#### Game Crashes on Startup
- Check if Wuchang Mod Enabler is compatible with your game version
- Remove recently installed mods one by one to identify conflicts
- Verify all required files (.pak) are present
- Check game version compatibility

#### Mod Enabler Issues
- Download the latest version of Wuchang Mod Enabler
- Check compatibility with your game version
- Verify installation according to enabler documentation
- Test with a known working mod to confirm functionality

#### Asset Conflicts
> [!CAUTION]
> **Avoiding Mod Conflicts**
> 
> - Never install multiple mods that replace the same game asset
> - Test mods individually before combining them
> - Keep backup saves before installing new mods
> - Document your installed mods for easier troubleshooting
> - Ensure mod enabler supports multiple mods simultaneously

### Platform-Specific Issues

#### Xbox Game Pass PC
- **File permissions**: Ensure you have write access to the Xbox Games directory
- **Windows Store updates**: Game updates may remove mod files and affect enabler
- **Antivirus interference**: Some antivirus software may block mod files or enabler
- **Enabler compatibility**: Verify enabler works with Xbox Game Pass version

#### Steam/Epic Games Store
- **Game integrity**: Verify game files if mods stop working after updates
- **Folder permissions**: Ensure proper read/write permissions for mod folders
- **Path length**: Avoid extremely long file paths that may cause issues
- **Launcher differences**: Epic and Steam may have slightly different folder structures

---

## Best Practices

### Organization Tips
- Keep [Wuchang Mod Enabler](https://ayakamods.cc/mods/wuchang-mod-enabler.819/) updated to the latest version
- Use descriptive mod names for easier identification
- Keep mod documentation with installation notes
- Create mod lists for different playthroughs
- Regular backups of working mod configurations

### Safety Guidelines
- Always backup save files before installing mods or enabler
- Test mods in isolation before combining them
- Keep original game files intact
- Monitor game performance after mod installation
- Update enabler when game receives major updates

---

## Platform Summary

### Quick Reference

**Xbox Game Pass PC Users:**
- Prerequisite: Wuchang Mod Enabler installed
- Filename: `Project_Plague-WinGDK_4_P.pak`
- Location: Main Paks folder
- No subfolders required

**Steam/Epic Users:**
- Prerequisite: Wuchang Mod Enabler installed
- Filename: `[AnyName]_P.pak`
- Location: `~mods` or `LogicMods` subfolder
- Flexible naming and organization

> [!NOTE]
> **Staying Updated**
> 
> Installation methods may change with game updates. Always check:
> - [Wuchang Mod Enabler](https://ayakamods.cc/mods/wuchang-mod-enabler.819/) for updates
> - Modding community for the latest installation procedures
> - Game compatibility information before major updates