<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wuchang: Fallen Feathers - Mod Installation Guide</h1>
<h2>Overview</h2>
<p>This guide covers the complete process of installing packaged mod files for Wuchang: Fallen Feathers. <strong>Installation methods differ significantly</strong> between game platforms, so follow the section that matches your game version.</p>
<blockquote>
<p>[!IMPORTANT]
Before proceeding, ensure you have completed the <a href="https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Packaging-Mods">Mod Packaging</a> process. This guide assumes you have successfully created your mod package files.</p>
</blockquote>
<hr>
<h2>Platform Differences Overview</h2>

Platform | Naming Convention | Installation Location | Special Requirements
-- | -- | -- | --
Xbox Game Pass PC | Project_Plague-WinGDK_4_P.pak | Game's main Paks folder | Specific naming required
Steam/Epic | [AnyName]_P.pak | ~mods or LogicMods subfolder | Flexible naming with _P suffix


<hr>
<h2>Step 1: Locating Your Packaged Mod Files</h2>
<p>After completing the packaging process, navigate to your designated output folder to find your mod files.</p>
<h3>File Location Structure</h3>
<p>Your packaged mod files will be located at:</p>
<pre><code>[OutputFolder]\WindowsNoEditor\[ProjectName]\Content\Paks\
</code></pre>
<p><img src="https://github.com/user-attachments/assets/f093a6ef-d5dd-4c9e-8c29-1987e4e7c15e" alt="Mod Package Location"></p>
<h3>Expected Files</h3>
<p>You should find <strong>2 files</strong> in this directory:</p>
<ul>
<li><code>pakchunk[YourChunkID]-WindowsNoEditor.pak</code></li>
<li><code>pakchunk[YourChunkID]-WindowsNoEditor.ucas</code></li>
</ul>
<blockquote>
<p>[!NOTE]
These pakchunk files represent your completed mod files created during the Unreal Engine packaging process.</p>
</blockquote>
<hr>
<h2>Step 2: Platform-Specific Installation</h2>
<p>Choose the installation method that matches your game platform:</p>
<h3>🎮 Xbox Game Pass PC (Microsoft Store)</h3>
<h4>Naming Requirements</h4>
<p>For Xbox Game Pass PC, you <strong>must</strong> use the specific naming convention:</p>
<p><strong>Required filename</strong>: <code>Project_Plague-WinGDK_4_P.pak</code></p>
<h4>Renaming Process</h4>
<ol>
<li><strong>Locate your pakchunk file</strong>: <code>pakchunk[YourChunkID]-WindowsNoEditor.pak</code></li>
<li><strong>Rename it to</strong>: <code>Project_Plague-WinGDK_4_P.pak</code></li>
<li><strong>Keep the .ucas file</strong> with its original name</li>
</ol>
<h4>Installation Location</h4>
<ul>
<li><strong>Navigate to your Xbox Game Pass game directory</strong></li>
<li><strong>Place the renamed file</strong> directly in the main <code>Paks</code> folder</li>
<li><strong>Path example</strong>: <code>C:\XboxGames\WuchangFallenFeathers\Content\Paks\</code></li>
</ul>
<blockquote>
<p>[!WARNING]
<strong>Xbox Game Pass Specific Requirements</strong></p>
<ul>
<li>The exact filename <code>Project_Plague-WinGDK_4_P.pak</code> is <strong>mandatory</strong> for Xbox Game Pass</li>
<li>Do not create subfolders - place files directly in the main Paks directory</li>
<li>Failure to use the correct naming will prevent the mod from loading</li>
</ul>
</blockquote>
<hr>
<h3>💨 Steam/Epic</h3>
<h4>Naming Requirements</h4>
<p>For Steam/Epic versions, you have <strong>flexible naming</strong> with one requirement:</p>
<p><strong>Required format</strong>: <code>[YourModName]_P.pak</code></p>
<h4>Renaming Examples</h4>
<ul>
<li><code>MyAwesomeMod_P.pak</code></li>
<li><code>CharacterSkin_P.pak</code></li>
<li><code>TestMod_P.pak</code></li>
</ul>
<h4>Installation Location Options</h4>
<p>You have <strong>two installation folder options</strong>:</p>
<p><strong>Option 1: ~mods folder (Recommended)</strong></p>
<ol>
<li><strong>Navigate to</strong>: <code>[GameDirectory]\SB\Content\Paks\</code></li>
<li><strong>Create a new folder</strong> named <code>~mods</code></li>
<li><strong>Place your mod files</strong> inside this folder</li>
</ol>
<p><strong>Option 2: LogicMods folder</strong></p>
<ol>
<li><strong>Navigate to</strong>: <code>[GameDirectory]\SB\Content\Paks\</code></li>
<li><strong>Create a new folder</strong> named <code>LogicMods</code></li>
<li><strong>Place your mod files</strong> inside this folder</li>
</ol>
<h4>Installation Process</h4>
<ol>
<li><strong>Rename your pakchunk file</strong>: <code>pakchunk[YourChunkID]-WindowsNoEditor.pak</code> → <code>[YourModName]_P.pak</code></li>
<li><strong>Copy both files</strong> (<code>.pak</code> and <code>.ucas</code>) to your chosen subfolder</li>
<li><strong>Path examples</strong>:
<ul>
<li><code>D:\Steam\steamapps\common\WuchangFallenFeathers\SB\Content\Paks\~mods\</code></li>
<li><code>D:\Steam\steamapps\common\WuchangFallenFeathers\SB\Content\Paks\LogicMods\</code></li>
</ul>
</li>
</ol>
<p><img src="https://github.com/user-attachments/assets/cf391b87-8679-4418-aa4a-41ffb780d205" alt="Steam/Epic Installation Structure"></p>
<blockquote>
<p>[!TIP]
<strong>Steam/Epic Advantages</strong></p>
<ul>
<li>Flexible mod naming allows for better organization</li>
<li>Subfolder structure keeps mods separate from game files</li>
<li>Easier to manage multiple mods simultaneously</li>
</ul>
</blockquote>
<hr>
<h2>Step 3: Verification and Testing</h2>
<h3>Pre-Launch Checklist</h3>
<ul>
<li>✅ <strong>Correct file naming</strong> for your platform</li>
<li>✅ <strong>Files placed in proper directory</strong></li>
<li>✅ <strong>Both .pak and .ucas files</strong> copied (if applicable)</li>
<li>✅ <strong>No file conflicts</strong> with other mods</li>
</ul>
<h3>Testing Your Installation</h3>
<ol>
<li><strong>Launch the game</strong> normally</li>
<li><strong>Check for mod functionality</strong> in-game</li>
<li><strong>Monitor for crashes</strong> or conflicts</li>
<li><strong>Verify assets load correctly</strong></li>
</ol>
<hr>
<h2>Troubleshooting</h2>
<h3>Common Installation Issues</h3>
<h4>Mod Not Loading</h4>
<ul>
<li><strong>Xbox Game Pass</strong>: Verify exact filename <code>Project_Plague-WinGDK_4_P.pak</code></li>
<li><strong>Steam/Epic</strong>: Ensure filename ends with <code>_P.pak</code></li>
<li><strong>All Platforms</strong>: Check file placement in correct directory</li>
</ul>
<h4>Game Crashes on Startup</h4>
<ul>
<li>Remove recently installed mods one by one to identify conflicts</li>
<li>Verify all required files (.pak and .ucas) are present</li>
<li>Check game version compatibility</li>
</ul>
<h4>Asset Conflicts</h4>
<blockquote>
<p>[!CAUTION]
<strong>Avoiding Mod Conflicts</strong></p>
<ul>
<li><strong>Never install multiple mods</strong> that replace the same game asset</li>
<li><strong>Test mods individually</strong> before combining them</li>
<li><strong>Keep backup saves</strong> before installing new mods</li>
<li><strong>Document your installed mods</strong> for easier troubleshooting</li>
</ul>
</blockquote>
<h3>Platform-Specific Issues</h3>
<h4>Xbox Game Pass PC</h4>
<ul>
<li><strong>File permissions</strong>: Ensure you have write access to the Xbox Games directory</li>
<li><strong>Windows Store updates</strong>: Game updates may remove mod files</li>
<li><strong>Antivirus interference</strong>: Some antivirus software may block mod files</li>
</ul>
<h4>Steam/Epic</h4>
<ul>
<li><strong>Game integrity</strong>: Verify game files if mods stop working after updates</li>
<li><strong>Folder permissions</strong>: Ensure proper read/write permissions for mod folders</li>
<li><strong>Path length</strong>: Avoid extremely long file paths that may cause issues</li>
</ul>
<hr>
<h2>Best Practices</h2>
<h3>Organization Tips</h3>
<ul>
<li><strong>Use descriptive mod names</strong> for easier identification</li>
<li><strong>Keep mod documentation</strong> with installation notes</li>
<li><strong>Create mod lists</strong> for different playthroughs</li>
<li><strong>Regular backups</strong> of working mod configurations</li>
</ul>
<h3>Safety Guidelines</h3>
<ul>
<li><strong>Always backup save files</strong> before installing mods</li>
<li><strong>Test mods in isolation</strong> before combining them</li>
<li><strong>Keep original game files</strong> intact</li>
<li><strong>Monitor game performance</strong> after mod installation</li>
</ul>
<hr>
<h2>Platform Summary</h2>
<h3>Quick Reference</h3>
<p><strong>Xbox Game Pass PC Users:</strong></p>
<ul>
<li>Filename: <code>Project_Plague-WinGDK_4_P.pak</code></li>
<li>Location: Main Paks folder</li>
<li>No subfolders required</li>
</ul>
<p><strong>Steam/Epic Users:</strong></p>
<ul>
<li>Filename: <code>[AnyName]_P.pak</code></li>
<li>Location: <code>~mods</code> or <code>LogicMods</code> subfolder</li>
<li>Flexible naming and organization</li>
</ul>
<blockquote>
<p>[!NOTE]
<strong>Staying Updated</strong></p>
<p>Installation methods may change with game updates. Check the modding community for the latest installation procedures and compatibility information.</p>
</blockquote>
<p><em>Happy modding!</em> 🎮</p></body></html><!--EndFragment-->
</body>
</html># Wuchang: Fallen Feathers - Mod Installation Guide

## Overview

This guide covers the complete process of installing packaged mod files for Wuchang: Fallen Feathers. **Installation methods differ significantly** between game platforms, so follow the section that matches your game version.

> [!IMPORTANT]
> Before proceeding, ensure you have completed the [[Mod Packaging](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Packaging-Mods)](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Packaging-Mods) process. This guide assumes you have successfully created your mod package files.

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
You should find **2 files** in this directory:
- `pakchunk[YourChunkID]-WindowsNoEditor.pak`
- `pakchunk[YourChunkID]-WindowsNoEditor.ucas`

> [!NOTE]
> These pakchunk files represent your completed mod files created during the Unreal Engine packaging process.

---

## Step 2: Platform-Specific Installation

Choose the installation method that matches your game platform:

### 🎮 Xbox Game Pass PC (Microsoft Store)

#### Naming Requirements
For Xbox Game Pass PC, you **must** use the specific naming convention:

**Required filename**: `Project_Plague-WinGDK_4_P.pak`

#### Renaming Process
1. **Locate your pakchunk file**: `pakchunk[YourChunkID]-WindowsNoEditor.pak`
2. **Rename it to**: `Project_Plague-WinGDK_4_P.pak`
3. **Keep the .ucas file** with its original name

#### Installation Location
- **Navigate to your Xbox Game Pass game directory**
- **Place the renamed file** directly in the main `Paks` folder
- **Path example**: `C:\XboxGames\WuchangFallenFeathers\Content\Paks\`

> [!WARNING]
> **Xbox Game Pass Specific Requirements**
> 
> - The exact filename `Project_Plague-WinGDK_4_P.pak` is **mandatory** for Xbox Game Pass
> - Do not create subfolders - place files directly in the main Paks directory
> - Failure to use the correct naming will prevent the mod from loading

---

### 💨 Steam/Epic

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
1. **Navigate to**: `[GameDirectory]\SB\Content\Paks\`
2. **Create a new folder** named `~mods`
3. **Place your mod files** inside this folder

**Option 2: LogicMods folder**
1. **Navigate to**: `[GameDirectory]\SB\Content\Paks\`
2. **Create a new folder** named `LogicMods`
3. **Place your mod files** inside this folder

#### Installation Process
1. **Rename your pakchunk file**: `pakchunk[YourChunkID]-WindowsNoEditor.pak` → `[YourModName]_P.pak`
2. **Copy both files** (`.pak` and `.ucas`) to your chosen subfolder
3. **Path examples**:
   - `D:\Steam\steamapps\common\WuchangFallenFeathers\SB\Content\Paks\~mods\`
   - `D:\Steam\steamapps\common\WuchangFallenFeathers\SB\Content\Paks\LogicMods\`

![Steam/Epic Installation Structure](https://github.com/user-attachments/assets/cf391b87-8679-4418-aa4a-41ffb780d205)

> [!TIP]
> **Steam/Epic Advantages**
> 
> - Flexible mod naming allows for better organization
> - Subfolder structure keeps mods separate from game files
> - Easier to manage multiple mods simultaneously

---

## Step 3: Verification and Testing

### Pre-Launch Checklist
- ✅ **Correct file naming** for your platform
- ✅ **Files placed in proper directory** 
- ✅ **Both .pak and .ucas files** copied (if applicable)
- ✅ **No file conflicts** with other mods

### Testing Your Installation
1. **Launch the game** normally
2. **Check for mod functionality** in-game
3. **Monitor for crashes** or conflicts
4. **Verify assets load correctly**

---

## Troubleshooting

### Common Installation Issues

#### Mod Not Loading
- **Xbox Game Pass**: Verify exact filename `Project_Plague-WinGDK_4_P.pak`
- **Steam/Epic**: Ensure filename ends with `_P.pak`
- **All Platforms**: Check file placement in correct directory

#### Game Crashes on Startup
- Remove recently installed mods one by one to identify conflicts
- Verify all required files (.pak and .ucas) are present
- Check game version compatibility

#### Asset Conflicts
> [!CAUTION]
> **Avoiding Mod Conflicts**
> 
> - **Never install multiple mods** that replace the same game asset
> - **Test mods individually** before combining them
> - **Keep backup saves** before installing new mods
> - **Document your installed mods** for easier troubleshooting

### Platform-Specific Issues

#### Xbox Game Pass PC
- **File permissions**: Ensure you have write access to the Xbox Games directory
- **Windows Store updates**: Game updates may remove mod files
- **Antivirus interference**: Some antivirus software may block mod files

#### Steam/Epic
- **Game integrity**: Verify game files if mods stop working after updates
- **Folder permissions**: Ensure proper read/write permissions for mod folders
- **Path length**: Avoid extremely long file paths that may cause issues

---

## Best Practices

### Organization Tips
- **Use descriptive mod names** for easier identification
- **Keep mod documentation** with installation notes
- **Create mod lists** for different playthroughs
- **Regular backups** of working mod configurations

### Safety Guidelines
- **Always backup save files** before installing mods
- **Test mods in isolation** before combining them
- **Keep original game files** intact
- **Monitor game performance** after mod installation

---

## Platform Summary

### Quick Reference

**Xbox Game Pass PC Users:**
- Filename: `Project_Plague-WinGDK_4_P.pak`
- Location: Main Paks folder
- No subfolders required

**Steam/Epic Users:**
- Filename: `[AnyName]_P.pak`
- Location: `~mods` or `LogicMods` subfolder
- Flexible naming and organization

> [!NOTE]
> **Staying Updated**
> 
> Installation methods may change with game updates. Check the modding community for the latest installation procedures and compatibility information.

*Happy modding!* 🎮