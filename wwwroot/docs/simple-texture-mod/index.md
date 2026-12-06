# Making Your First Mod - Simple Texture Edit

I've been creating mods for Zelda games since 2021. Across the various Zelda modding communities, new users will often ask for recommendations on what makes a good first project. My response that they should make a simple mod that edits either a texture, an attribute, or a sound. In this tutorial, I'll be walking through the steps on making a simple texture edit using the Tears of the Kingdom Visual Studio Code extension (**TKVSC**), and how to package it for release using the Tears of the Kingdom Mod Manager (**TKMM**) addon for TKVSC.

## Requirements

1. Legally acquired [RomFS dump](https://tkvsc.dev/docs/game-dump-guide/index.html) of the game
2. [Visual Studio Code](https://code.visualstudio.com/download) (VS Code)
3. [TKVSC](https://tkvsc.dev/docs/setup-guide/index.html) v1.0.3 or above
4. [TKVSC TKMM-CLI Addon](https://github.com/TKVSC-Team/tkvsc-addons/releases/latest)

In this guide, we will go through the process of creating a mod that changes the color of the Battery on Link's waist.


## Steps

### 0. Project Setup
Per the TKVSC setup guide, create a new project and set it as the active project.

### 1. Locate the Texture

This step is a comprehensive guide on locating textures. If you already know which texture you need to modify, add it to the active project and skip to Step 2.


In `\Pack\Actor\`, there are many files ending in `.pack.zs`. These are actor packs. They contain lots of parameters about an actor, including specifying which model they use. Generally speaking, they are named quite logically. Browse until you find the actor that uses the model you'd like to change the texture for.

When you've found the correct actor, click its name it to view the files inside of it. Open `\Component\ModelInfo`, then select the file inside of there. Its contents should look something like this:

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_ModelInfo.png alt="A screenshot of the ModelInfo parameter file for Accessory_Battery" width="70%"/>

Some actors may have additional lines in this file, but the important two are `ModelProjectName` and `FmdbName`. Together, these tell you the filename of the model. Navigate to the `Model` folder in your game dump, and locate the file that matches this name convention based on the `ModelInfo` file you have open: 

`ModelProjectName.FmdbName.bfres`

Note that there may be an additional extension at the end of the filename, such as `.zs` or `.mc`, depending on whether or not you've already decompressed the files. Select the model name to open TKVSC's BFRES window:

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_ModelPath.png alt="A screenshot of the Model file within TKVSC's file browser" width="70%"/>

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_BfresWindow.png alt="A screenshot of the Model file within TKVSC's file browser" width="70%"/>


Select a shape from the `Shapes` list to highlight it in the viewport. When you determine the shape that uses the texture you want to edit, take note of the `Material` entry listed in the table below the `Shapes` list. For this example, I will be looking at `Mt_Main`. Once you know which materials are relevant to your mod, move to the Textures tab. By default, textures are grouped by their material, and those materials are sorted alphabetically. Locate each texture, then right click them and choose `Add to Active Project`.

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_TextureList.png alt="A screenshot of the Textures tab of the BFRES viewer in TKVSC" width="70%"/>

### 2. Modify the Texture

Return to the `Your Projects` tab, and navigate to the texture(s) you just added to the active project. Select one of them, and you should see a window resembling the one below:

<img src="https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_TextureWindow_01.png" alt="A screenshot of the Texture Editor in TKVSC, before replacing the texture" width="70%"/>

Note that the default preview size for textures is 256x256, however you can expand or revert this preview using the button in the top-left of the editor. If you'd like to make edits to the original texture, choose `Export Texture`. DDS is the required format for reimporting textures, it's recommended to use [NVIDIA Texture Tools](https://developer.nvidia.com/texture-tools-exporter) or a similar program to convert into this filetype. Ensure that when encoding the DDS, you use the same format as the `Format` field in the `Image Info` section of TKVSC's texture viewer. Once you've ready to replace the texture, choose `Import Texture`. The texture preview will update in real time once you've chosen the image to replace the texture with:

<img src="https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_TextureWindow_02.png" alt="A screenshot of the Texture Editor in TKVSC, after replacing the texture" width="70%"/>

If you'd like to preview your modified texture on its model before testing it ingame, you can add the model to the same project as the custom texture. Then, from the `Your Projects` open the model to see your changes:

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_PreviewModified.png alt="BFRES viewer with the modified texture shown on the model" width="70%"/>

Congratulations, your mod is now ready to test! Once you've confirmed your mod works ingame, share it on GameBanana!

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_Ingame.png alt="An ingame screenshot of the Dark Battery Cell mod" width="70%"/>


### 3. Package Mod for Distribution
Click on the `.tkproj` file in your Project folder and fill in the fields with the relevant information on your mod. For a detailed explanation on the purpose of each field, please see the [TKMM Wiki](https://tkmm.org/docs/creating-mods/#basic-fields). Once you've configured the `.tkproj` file, right click the Project Folder in the Your Projects tab and choose `Package as TKCL`. Now you can share it however you'd like. Remember, in order to upload a `.tkcl` file on GameBanana, you have to put it inside of an archive first (`.zip`, `.7z`, `.rar`, etc).