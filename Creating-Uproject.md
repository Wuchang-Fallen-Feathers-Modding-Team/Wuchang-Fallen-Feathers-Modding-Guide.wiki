# Wuchang: Fallen Feathers - Modding Setup Guide

## Overview

This comprehensive guide will walk you through setting up your development environment for creating mods for **Wuchang: Fallen Feathers**. You'll learn how to create an Unreal Engine project (.uproject) that serves as the foundation for your modding projects.

> [!IMPORTANT]
> Before you continue, make sure you have installed **Visual Studio** with the necessary components following this [[Setting Up Visual Studio](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-for-unreal-engine?application_version=5.1)]. Otherwise, Unreal Engine won't be able to build packages later in the development process.

---

## Step 1: Installing Unreal Engine 5.1.1

> [!NOTE]
> Install the [[Epic Games Launcher](https://store.epicgames.com/en-US/download)] and install UE 5.1.1 under the Unreal Engine tab.

### Installation Process

1. **Open Epic Games Launcher** and navigate to the **Library** tab
2. **Click the Plus (+) button** to add a new engine version
3. **Choose 5.1.1** from the dropdown list in the new entry
4. **Click Install**

![Epic Games Launcher - Version Selection](https://github.com/user-attachments/assets/5d668279-6497-46ca-8fa9-ead0aa87189a)

### Configure Installation Options

Keep **only** the following options enabled by default (uncheck all others for optimal installation):

![Epic Games Launcher - Installation Options](https://github.com/user-attachments/assets/eae8b5b0-1c1e-4c9f-add2-085e31e46994)

> [!TIP]
> You can return to the Epic Games Launcher at any time to modify these installation options.

After installation is completed, you can launch Unreal Engine.

---

## Step 2: Creating Your Unreal Engine Project

Create a new project inside the launcher using the following configuration:

### Project Configuration Steps

1. **Click the left sidebar**: Select **GAMES**
2. **Select Template**: Choose **Blank**
3. **Choose Project Location**: Select a location on your disk where the project will be stored
4. **Disable the following options**:
   - ❌ **Starter Content** (Not useful for modding)
   - ❌ **Raytracing** (Optional but not needed for modding)
5. **Name your project**: Choose any name you prefer (example: "Project_Plague")

![Unreal Engine Project Settings](https://github.com/user-attachments/assets/da8b3b72-c3ad-4780-90b4-0245fd8912c2)

6. **Click the Create button** and wait for the project to build (this may take several minutes)

---


## Step 3: Change Project Settings at Build Configuration

**Navigation Path**: Open **Edit** → **Project Settings** → Search "build" → Change/Set from **Development** to **Shipping**

## **OR**

**Navigation Path**: Open **Edit** → **Project Settings** → **Project** → **Packaging** → Change/Set from **Development** to **Shipping**


## Step 4: Essential Project Settings Configuration

Once the project window loads, you need to configure several critical settings for mod development.

### Access Project Settings

Navigate to **Edit** → **Project Settings**

![Project Settings Menu](https://github.com/user-attachments/assets/179c2673-64cc-4200-a3f6-3e983b1618fd)

### Configure Packaging Settings

> [!NOTE]
> You need to enable the **Generate Chunks** and disable the **IOStore** feature for proper [[Mod Packaging](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Packaging-Mods)] functionality.

In the **Packaging** section, enable the following options:

1. Enable/Toggle on **Generate Chunks**
2. Disable/Toggle off **IOStore**
3. Enable/Toggle on **Cook everything in the project content directory (ignore list of maps below)**

> [!TIP]
> To zoom in on any image, right-click and select "Open image in new tab" for better visibility.

## Generate Chunks:
<img alt="UE5ProjectEnableChunk" src="https://github.com/user-attachments/assets/955d0500-290d-4958-aac3-69692f1a4a16" />

## IOStore:
<img alt="UE5DisableIOStore" src="https://github.com/user-attachments/assets/2498512d-a0b2-4aa8-b31d-752ae1091c75" />

## Cook everything in the project content directory (ignore list of maps below):
<img alt="UE5ProjectEnableChunkEverythingProjectContent" src="https://github.com/user-attachments/assets/89ee3ff6-3cf1-4551-ae7f-3261210738a9" />

## Enable Chunk ID Assignment:

Enable the **Allow Chunk ID Assignment** feature in editor preferences. This allows you to manually assign Chunk IDs to your assets in Unreal Engine.

**Navigation Path**: Open **Edit** → **Editor Preferences** → Search "chunkID" → Enable/Toggle on **Allow Chunk ID Assignment**

## **OR**

**Navigation Path**: Open **Edit** → **Editor Preferences** → **General** → **Experimental** → Enable/Toggle on **Allow Chunk ID Assignment**

<img alt="UE5EditorPreferencesEnableAllowChunkID" src="https://github.com/user-attachments/assets/7d53b381-cfb3-4b08-a19c-53abd3dccd76" />

### Finalize Setup

1. **Save your project** and close all settings windows
2. **Restart the editor** (recommended for all changes to take effect)

**Congratulations!** You are now ready to begin your **Wuchang: Fallen Feathers** modding journey.

---

## Understanding the Development Workflow

This workflow mirrors the same process that professional game developers use to create Unreal Engine games. Think of the mod you're creating as a **small fragment** that you're adding to the existing game ecosystem.

> [!NOTE]
> You can now begin setting up your mod content inside the engine. For detailed information on importing assets, refer to our guide on [[Importing Assets in UE](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Models#importing-to-ue)].

---

## Additional Resources

- [[Official Unreal Engine Documentation](https://docs.unrealengine.com/)]
- [[Visual Studio Setup for UE](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-for-unreal-engine)]
- [[Wuchang Modding Community](https://github.com/Wuchang-Fallen-Feathers-Modding-Team)]