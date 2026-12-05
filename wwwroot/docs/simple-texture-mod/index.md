# Making Your First Mod - Simple Texture Edit

I've been creating mods for Tears of the Kingdom (**TOTK**) since it first launched in 2023. In the TOTK Modding Hub Discord server, new users will often ask for recommendations on what makes a good first project. My response is always that they should either make a simple texture edit or a simple attribute edit. In this tutorial, I'll be walking through the steps on making a simple texture edit using the Tears of the Kingdom Visual Studio Code extension (**TKVSC**), and how to package it for release using the Tears of the Kingdom Mod Manager (**TKMM**) addon for TKVSC.

## Requirements

1. Legally acquired [RomFS dump](https://tkvsc.dev/docs/game-dump-guide/index.html) of the game
2. [Visual Studio Code](https://code.visualstudio.com/download) (VS Code)
3. [TKVSC](https://tkvsc.dev/docs/setup-guide/index.html)
4. Relevant TKVSC Addons based on your game:
    
    4a. TOTK: [TKVSC TKMM-CLI Addon](https://github.com/TKVSC-Team/tkvsc-addons/releases/latest)

    4b. OOT: [TKVSC OOTNS2 Addon](https://gamebanana.com/tools/24818)


In this guide, we will go through the process of creating a mod that edits the colors of the tunics worn by the Kokiri. 


## Steps

### 0. Project Setup
Per the TKVSC setup guide, create a new project and set it as the active project.

### 1. Locate the Texture

This step is a comprehensive guide on locating textures. If you already know which texture you need to modify, add it to the active project and skip to Step 2.


In `\Pack\Actor\`, there are many files ending in `.pack.zs`. These are actor packs. They contain lots of information on . Generally speaking, they are named quite logically. Browse until you find the actor that 

When you've found the correct actor, click its name it to view the files inside of it. Open `\Component\ModelInfo`, then select the file inside of there. Its contents should look something like this:

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_ModelInfo.png alt="A screenshot of the ModelInfo parameter file for Npc_Kokiri_MC_001" width="70%"/>

Some actors may have additional lines in this file, but the important two are `ModelProjectName` and `FmdbName`. Together, these tell you the filename of the model. Navigate to the `Model` folder in your game dump, and locate the file that matches this name convention based on the `ModelInfo` file you have open: 

`ModelProjectName.FmdbName.bfres`

Note that there may be an additional extension at the end of the filename, such as `.zs` or `.mc`, depending on whether or not you've already decompressed the files. Select the model name to open TKVSC's BFRES window:

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_ModelPath.png alt="A screenshot of the Model file within TKVSC's file browser" width="70%"/>

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_BfresWindow.png alt="A screenshot of the Model file within TKVSC's file browser" width="70%"/>


Select a shape from the `Shapes` list to highlight it in the viewport. When you determine the shape that uses the texture you want to edit, take note of the `Material` entry listed in the table below the `Shapes` list. For this example, I will be looking at `Mt_Cloth`. Once you know which materials are relevant to your mod, move to the Textures tab. By default, textures are grouped by their material, and those materials are sorted alphabetically. Locate each texture, then right click them and choose `Add to Active Project`.

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_TextureList.png alt="A screenshot of the Textures tab of the BFRES viewer in TKVSC" width="70%"/>

### 2. Modify the Texture

Return to the `Your Projects` tab, and navigate to the texture(s) you just added to the active project. Select one of them, and you should see a window resembling the one below:

<img src="https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_TextureWindow_01.png" alt="A screenshot of the Texture Editor in TKVSC, before replacing the texture" width="70%"/>

Note that the default preview size for textures is 256x256, however you can expand or revert this preview using the button in the top-left of the editor. If you'd like to make edits to the original texture, choose `Export Texture`. DDS is the required format for reimporting textures, it's recommended to use [NVIDIA Texture Tools](https://developer.nvidia.com/texture-tools-exporter) or a similar program to convert into this filetype. Ensure that when encoding the DDS, you use the same format as the `Format` field in the `Image Info` section of TKVSC's texture viewer. Once you've ready to replace the texture, choose `Import Texture`. The texture preview will update in real time once you've chosen the image to replace the texture with:

<img src="https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_TextureWindow_02.png" alt="A screenshot of the Texture Editor in TKVSC, after replacing the texture" width="70%"/>

### 3. Resource Size Table
Follow the [RESTBL Calculator Guide](https://gamebanana.com/tuts/20486) to generate a Resource Size Table for your mod.


Congratulations, your mod is now ready to test! Once you've confirmed your mod works ingame, share it on GameBanana!

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_Ingame.png alt="An ingame screenshot of the Dark Shop Owner Outfit mod" width="70%"/>
