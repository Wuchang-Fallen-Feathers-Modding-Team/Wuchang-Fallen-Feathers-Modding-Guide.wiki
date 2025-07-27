# Wuchang: Fallen Feathers - Mod Packaging Guide

## Overview

This guide will walk you through the process of packaging your Wuchang: Fallen Feathers mods into distributable `.pak` files. You'll learn how to use PrimaryAssetLabels, assign chunk IDs, and create proper mod packages.

> [!IMPORTANT]
> There are two methods available for packaging mods: cooking for Windows and then using Retoc to create mod archives, or packaging directly as archives from the engine. For Wuchang: Fallen Feathers, we currently use **only the direct packaging process** until Retoc compatibility is established with the game.

---

## Step 1: Creating a PrimaryAssetLabel

To convert your assets within Unreal Engine into a mod package (`.utoc`, `.ucas`, `.pak`), you must first create a `DataAsset` and select `PrimaryAssetLabel` from the available options.

### Creating the PrimaryAssetLabel

1. **Navigate to your asset location** (you can create it in the same folder as your model for easier organization, though it can be placed anywhere)

2. **Create the DataAsset**:
   - **Right-click** in the Content Browser
   - Select **Add/Import** → **Miscellaneous** → **Data Asset** → **PrimaryAssetLabel**

![Creating PrimaryAssetLabel](https://github.com/user-attachments/assets/65bf64e9-38c0-42df-a7a2-6a3bb711f9cf)

3. **Name your PrimaryAssetLabel** appropriately (example: "MyModLabel")

![PrimaryAssetLabel Creation](https://github.com/user-attachments/assets/11a6c168-4bc8-4590-9e65-f6500791adc4)

### Configuring PrimaryAssetLabel Settings

Open your newly created PrimaryAssetLabel and configure the following settings:

#### Basic Configuration
- **Priority**: Set to `1` (while `0` has been proven to work, `1` provides additional safety)
- **Chunk ID**: Choose any number **except** IDs already used by the game (example: `96`)
- **Cook Rule**: Set to **Always Cook**
- **Is Runtime Label**: Enable/Toggle on this option

#### Adding Assets
1. **Locate the Explicit Assets section**
2. **Click the `+` button** to add each imported asset you need for your mod
3. **Add only the assets you want to include** in your mod package

![PrimaryAssetLabel Configuration](https://github.com/user-attachments/assets/7886dc3c-8ee5-4850-b479-d22ef1f4335a)

#### Save Your Configuration
1. **Click Save** in the PrimaryAssetLabel window
2. **Click Save All** in Unreal Engine

### Asset Assignment Guidelines

> [!WARNING]
> **Critical Asset Assignment Rules**
> 
> Follow these guidelines to ensure proper mod functionality and avoid conflicts:

**✅ Assets to INCLUDE in PrimaryAssetLabel:**
- **Skeletal Mesh** (purple icon) - Always assign
- **Textures** (red icon) - Always assign  
- **Physics Asset** (yellow icon) - Only if customized
- **Materials** (green icon) - Only if modified

**❌ Assets to EXCLUDE from PrimaryAssetLabel:**
- **Skeleton** (blue icon) - Never assign
- **Animation Blueprint** (orange icon) - Don't assign if it's a dummy AnimBP
- **Unmodified assets** - Don't assign default/unchanged assets

---

## Step 2: Manual Chunk Assignment (Optional)

This step provides additional safety by manually assigning chunk IDs to ensure no random errors occur during gameplay. You can skip this step if no errors are encountered when testing your mod.

### Manual Assignment Process

1. **Right-click on your modified asset** in the Content Browser
2. **Select Assign Action** → **Assign to Chunk**
3. **Enter the same Chunk ID** number used in your PrimaryAssetLabel
4. **Click Save All**

### Asset Assignment Guidelines (Manual Method)

> [!WARNING]
> **Manual Chunk Assignment Rules**
> 
> Apply the same asset selection criteria as with PrimaryAssetLabel:

**✅ Assets to assign to chunks:**
- **Skeletal Mesh** (purple icon)
- **Textures** (red icon)
- **Physics Asset** (yellow icon) - Only if customized
- **Materials** (green icon) - Only if modified

**❌ Assets to avoid:**
- **Skeleton** (blue icon) - Never assign
- **Animation Blueprint** (orange icon) - Don't assign if it's a dummy AnimBP
- **Unmodified default assets**

**Final Step**: Click **Save All** in your project to apply all changes before packaging.

---

## Step 3: Packaging Your Project

### Packaging Process

1. **Navigate to File Menu**:
   - Go to **File** → **Package Project** → **Windows**

2. **Choose Output Location**:
   - Select a destination folder for your packaged mod files

3. **Wait for Packaging**:
   - The engine will create `pakchunk` files for each Chunk ID present in your project
   - You can create multiple mod packages by setting up multiple DataAssets with different Chunk IDs

### Automation Tools

> [!TIP]
> **Streamline Your Workflow**
> 
> To automate the packaging and installation process, consider using [PRMZL](https://github.com/Misberave/UE-Mod-PRMZL/tree/Stellar-Blade), a batch script that handles the complete workflow: **Pack** → **Rename** → **Move** → **Zip** (optional) → **Launch Game**.
> 
> After initial setup with all necessary paths, you can simply save your changes in the engine, run the batch script, and wait for the game to boot up with your mod installed.

### Engine Version Notes

We may provide additional installation details when the Custom Engine receives updates for Stellar Blade compatibility. For now, you can use the standard Epic Games Launcher version for the entire mod packaging process.

---

## Next Steps

> [!NOTE]
> **Continue Your Modding Journey**
> 
> Now that you've successfully packaged your mod, proceed to the next step: [Installing Mods](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Installing-Mods)

---

## Troubleshooting

### Common Issues
- **Package fails to build**: Verify all required assets are properly assigned
- **Game crashes on load**: Check that you haven't included Skeleton assets in your package
- **Textures not loading**: Ensure texture assets are included in the PrimaryAssetLabel

### Best Practices
- Always test your mod with a clean game installation
- Keep backup copies of your project before packaging
- Use descriptive names for your PrimaryAssetLabels and chunk IDs
- Document which assets you've modified for future reference