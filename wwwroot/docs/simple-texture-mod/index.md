# Making Your First Mod - Simple Texture Edit

I've been creating mods for Tears of the Kingdom (**TOTK**) since it first launched in 2023. In the TOTK Modding Hub Discord server, new users will often ask for recommendations on what makes a good first project. My response is always that they should either make a simple texture edit or a simple attribute edit. In this tutorial, I'll be walking through the steps on making a simple texture edit using the Tears of the Kingdom Visual Studio Code extension (**TKVSC**), and how to package it for release using the Tears of the Kingdom Mod Manager (**TKMM**) addon for TKVSC.

## Requirements

1. Legally acquired [RomFS dump](https://tkvsc.dev/docs/game-dump-guide/index.html) of the game
2. [Visual Studio Code](https://code.visualstudio.com/download) (VS Code)
3. [TKVSC](https://tkvsc.dev/docs/setup-guide/index.html)
4. Relevant TKVSC Addons based on your game:
    
    4a. TOTK: [TKVSC TKMM-CLI Addon](https://github.com/TKVSC-Team/tkvsc-addons/releases/latest)

    4b. OOT: [TKVSC OOTNS2 Addon](https://gamebanana.com/tools/24818)


In this guide, we will go through the process of creating a mod that edits the colors of the tunics worn by the Kokiri. To start, create a new project.


## Steps

### 1. Locate the Texture

This step is a comprehensive guide on locating textures. If you already know which texture you need to modify, add it to the active project and skip to Step 2.


In `\Pack\Actor\`, there are many files ending in `.pack.zs`. These are actor packs. They contain lots of information on . Generally speaking, they are named quite logically. Browse until you find the actor that 

When you've found the correct actor, click its name it to view the files inside of it. Open `\Component\ModelInfo`, then select the file inside of there. Its contents should look something like this:

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_ModelInfo.png alt="A screenshot of the ModelInfo parameter file for Npc_Kokiri_MC_001" width="70%"/>

Some actors may have additional lines in this file, but the important two are `ModelProjectName` and `FmdbName`. Together, these tell you the filename of the model. Navigate to the `Model` folder in your game dump, and locate the file that matches this name convention based on the `ModelInfo` file you have open: 

`ModelProjectName.FmdbName.bfres.zs`.

Select the model name to open TKVSC's BFRES window:

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_ModelPath.png alt="A screenshot of the Model file within TKVSC's file browser" width="70%"/>

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_BfresWindow.png alt="A screenshot of the Model file within TKVSC's file browser" width="70%"/>


Select a shape from the `Shapes` list to highlight it in the viewport. When you determine the shape that uses the texture you want to edit, take note of the `Material` entry listed in the table below the `Shapes` list. For this example, I will be looking at `Mt_Cloth`. Once you know which materials are relevant to your mod, move to the Textures tab. By default, textures are grouped by their material, and those materials are sorted alphabetically. Locate each texture, then right click them and choose `Add to Active Project`.

<img src=https://raw.githubusercontent.com/BladesawStudios/tkvsc-team-wiki/refs/heads/main/wwwroot/docs/simple-texture-mod/mod_simpletexture_OOT_TextureList.png alt="A screenshot of the Textures tab of the BFRES viewer in TKVSC" width="70%"/>

### 2. Modify the Attribute

In the `Your Projects` tab of TKVSC, add or create a new Project folder, then set it as the active project. Navigate to the `Game Dump` tab, and use the `Filter Archives...` searchbar to search for the name of each actor pack. you wish to modify. Since all of the Hylian set actors have `Armor_001` at the start of their name, we can search for that, and the relevant files will appear. Actor packs are generally located in `\Pack\Actor`, the reason the `UI` folder appears is because the UI icons are treated as archives, but it isn't needed for this mod. Next, we add `Armor_001_Head.pack.zs`, `Armor_001_Upper.pack.zs`, and `Armor_001_Lower.pack.zs` to the active mod project. You don't need to add `Armor_001_Head_B.pack.zs` for reasons that will be explained later on. Additionally, in the `\RSDB` folder, add the file beginning with `PouchActorInfo`.

Head back to the `Your Projects` tab and navigate to the project you're working in. The files we added to the project should be in `romfs\Pack\Actor` within that folder, as shown below:\
<img src="https://raw.githubusercontent.com/TKVSC-Team/totk-vscode/refs/heads/main/docs/tutorials/mod_simpleattribute/attribute_ProjectFileList.png" alt="A screenshot of TKVSC's Your Projects tab focusing on the files in the sample project." width="70%"/>\
Click on the `.pack.zs` files to browse their contents. In each of them, the file we want to edit is located in `\Component\ArmorParam`. Open this file, and edit the value in the `BaseDefense` field. For the sake of making it a clear ingame difference, we'll change this value to 20. Make this change in each actor pack, and save each file:\
<img src="https://raw.githubusercontent.com/TKVSC-Team/totk-vscode/refs/heads/main/docs/tutorials/mod_simpleattribute/attribute_ArmorParamEdit.png" alt="A screenshot of TKVSC's Your Projects tab focusing on the files in the sample project." width="70%"/>\
*Due to TKVSC's Canonical Sync feature, several other actor packs will be pulled into your mod project when you save the files. This is normal, and is something TKVSC does automatically to save you time by preventing the need to edit the same file multiple times when their contents are identical in the vanilla game.*

In Tears of the Kingdom, the functional value of equipment (armors, weapons, shields, and bows) is separate from the label, so it's important to update the displayed value to clearly communicate to those using your mod what changes it makes. The labelled value is located in the `PouchActorInfo` file that we added to the mod project in Step 1.

Navigate to the `PouchActorInfo` file in your project folder, and search for the actor name of each of the 3 actors you copied in before. The field you'll want to edit here is `EquipmentPerformance`, which determines the number shown in the inventory when hovering over an item. Without changing thie value, the armor pieces would still each have 20 defense, but they would be labelled as having 3 defense.\
<img src="https://raw.githubusercontent.com/TKVSC-Team/totk-vscode/refs/heads/main/docs/tutorials/mod_simpleattribute/attribute_RSDB.png" alt="A screenshot of TKVSC's Your Projects tab focusing on the files in the sample project." width="70%"/>

In `PouchActorInfo`, for the Hylian Hood mod that we're making, you'll also want to edit the `EquipmentPerformance` value for the actor `Armor_1152_Head`, which is the actor name for the unupgraded hood-down variant of the Hylian Hood. It's the only armor piece in the game that can be lowered or raised, so it's a special case in that regard.

### 3. Package Mod for Distribution
Click on the `.tkproj` file in your Project folder and fill in the fields with the relevant information on your mod. For a detailed explanation on the purpose of each field, please see the [TKMM Wiki](https://tkmm.org/docs/creating-mods/#basic-fields). Once you've configured the `.tkproj` file, right click it in the Your Projects tab and choose `Package as TKCL`. Now you can share it however you'd like. Remember, in order to upload a `.tkcl` file on GameBanana, you have to put it inside of an archive first (`.zip`, `.7z`, `.rar`, etc).