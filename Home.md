# Creating mods for Caribbean Legend

Thank you for your interest in modding Caribbean Legend!

To ease with the modding process, this game has an integrated Steam Workshop support.

This wiki page will help modmakers through the process of uploading their mod onto Workshop, if something is unclear, please, reach out to us and we'll try our best to help you!

## Table of Contents

## Structure

A mod is a directory whose contents are overlaid over the game's folder.

Suppose you have a file `resources\videos\blackmark.wmv`, if the game sees that file in your mod it'll load that file instead of the game's file.

Textures: Storm prioritizes `.tx` textures over raw `.tga` ones, so if you want to replace a texture, please use the `.tx` variant. If you're adding a new one then this doesn't matter.

Videos: Currently you should convert your videos into `.wmv` and name them the exact same way as the originals. You can use Kdenlive to create WMV videos.

Audio: Same thing, format is `.mp3`, rendered with FMOD API.

Scripts: Currently the scripts are proprietary, you can't add new ones. You can replace the existing ones, though. If this is something you absolutely need for your mod, please reach out to us privately.

Mods **can not** replace the following types of files:

- `.exe`, `.dll` - they are loaded before the overlay backend
- `engine.ini`, `options` - same reason
- `SAVE` - this folder is ignored by the overlay backend

Developers reserve the right to hide and/or ban your item, if they decide that your item purposefully hinders the players experience.

## Conflicts

To prevent issues with mods, the game will verify whether more than one mod replaces a particular file. If this is the case, an error dialogue will be shown and the offending mods will be disabled until the conflicts are resolved.

This means that, for example, two mods cannot replace one particular model. You have to pick one.

## Creation

Storm Workshop Tool is used to create and update the mods.

![image](https://github.com/nkrapivin/stormworkshoptool/assets/33228822/80bcae62-24c8-47c4-a1df-2cee3271c752)

This tool requires .NET Framework v4.8.1, operation is guaranteed on Windows 10 or newer. Older OSes are not supported since Steam doesn't support them either, we highly recommend you to upgrade if possible to avoid issues.

Regular "mod users" won't need this tool, it's only for mod makers.

Upon launch this tool will load a list of items you've published and display them in a ListView.
Above are two buttons, one refreshes the list, second creates a new item.

You can edit an existing item by double-clicking it in the list, you can not edit two items at the same time.

## Editing

The Item Editor is very simple to use.

![image](https://github.com/nkrapivin/stormworkshoptool/assets/33228822/d1c87f3a-6e4e-4223-b46d-3d50caedc81d)

You need to fill the following fields:

TODO