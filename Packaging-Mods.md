> [!IMPORTANT]
> There are two methods to package mods: cooking for Windows and then using retoc to create the mod archives, or package directly as archives from the engine.
For Wuchang: Fallen Feathers, we currently only use the Packaging process until Retoc works with the game.

## Step 1: PrimaryAssetLabel

To turn your assets inside UE into a mod (.utoc.ucas.pak), first you need to create a `DataAsset` and choose `PrimaryAssetLabel` from the list.
You can create it in the folder where your model is for easier review, but technically, it can be anywhere you want.

> Click Add/Import> Miscellaneous> Date Asset >PrimaryAssetLabel

<img alt="UE5AddPAL" src="https://github.com/user-attachments/assets/65bf64e9-38c0-42df-a7a2-6a3bb711f9cf" />

After choosing PrimaryAssetLabel example like this:

<img alt="UE5ChoosePALCreation" src="https://github.com/user-attachments/assets/11a6c168-4bc8-4590-9e65-f6500791adc4" />

Set `priority` to `1` ( default value `0` has been proven to be working, but just in case)

Then you put in a ChunkID which can be anything except the ID the Game already uses, for example, chunk ID: `96`

Set `Cook Rule` to `Always Cook` and add your Assets in the List under `Explicit Assets`.

Enable/Toggle on `Is Runtime Label` option on PrimaryAssetLabel (PAL) like this:

<img alt="UE5PALOptions" src="https://github.com/user-attachments/assets/7886dc3c-8ee5-4850-b479-d22ef1f4335a" />

Click the `+` button under the Explicit Assets section to add each imported asset you need.

Click `Save` in the PrimaryAssetLabel window.

Click `Save All` in UE.

> [!WARNING]
> You should not have Skeleton included in PrimaryAssetLabel. You should only have assets you wanna replace to be assigned in a label, for example, textures, models(Skeletal mesh). If you didn't work on any materials in UE, then don't assign it either. If you didn't need a custom PhysicsAsset, then you can delete the PhysicsAsset in UE or leave it as not assigned with its original name from import. If you are not using Koenji's InvertFix AnimBP, then don't assign an Animation Blueprint.

> Skeletal Mesh(purple): Assign

> Skeleton(blue): Don't assign

> Textures(red): Assign

> AnimBP(orange): Don't assign if it's a dummy AnimBP. 

> PhysicsAsset(yellow): Assign if customized.

> Material(green): Assign only if modified.

## Step 2(Optional): Assign to Chunk

Alternatively, you can still do manual chunk ID assigning even after finishing PrimaryAssetLabel to ensure you won't encounter random errors. You can skip this step if no error is encountered when launching the game.

Right click on your modified asset> `Assign Action`> `Assign to Chunk`> set a number that's the same as in your PrimaryAssetLabel> `Save all`



> [!WARNING]
> Don't assign a Chunk ID with Skeleton, but your model(Skeleton Mesh) and textures. It's not necessary to assign PhysicsAsset if you didn't swap any models or have it customized. If you haven't modified material assets, then don't assign it either. If you are not using Koenji's InvertFix AnimBP, then don't assign an Animation Blueprint.

> Skeletal Mesh(purple): Assign

> Skeleton(blue): Don't assign

> Textures(red): Assign

> AnimBP(orange): Don't assign if it's a dummy AnimBP. 

> PhysicsAsset(yellow): Assign if customized.

> Material(green): Assign only if modified.

Click `Save All`  in your uproject after all sets up to apply the changes before packaging.

## Step 3: Packaging Project

Go to `File`> `Packaging Project`> `Windows`, choose an output folder, and it will create pakchunk files for each ChunkID that exists in your project. You can set multiple up by creating multiple DataAssets.



> [!TIP]
> To automate this process of packaging and [installing](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Installing-Mods), you can use [PRMZL](https://github.com/Misberave/UE-Mod-PRMZL/tree/Stellar-Blade), a batch script that, after setting up with all the paths, will Pack>Rename>Move>optionally zip and launch the game. Upon your experimenting and editing, you can save the changed results in the Engine, run the batch, and wait for the Game to boot up.

Alternatively, we might add more details of the Installation if later, when the Custom Engine is updated for Stellar Blade. Stay Tuned. For now, you can use the [Epic Launcher version](https://store.epicgames.com/en-US/download) for the entire mod packaging process.

> [!NOTE]
> Next we will move on to the step of [Installing Mods](https://github.com/Wuchang-Fallen-Feathers-Modding-Team/Wuchang-Fallen-Feathers-Modding-Guide/wiki/Installing-Mods)