# Configuration

Synthetics relies on data-driven behaviour rather than using Neoforge configs, with the exception of client configs.

If you have a good knowledge of datapacks, and want more detailed information, check the [Addons](../Addons/) section of this Wiki.

## Client Configs

The client config is used for determining the position of the energy and ability overlays on the screen. By default, this is in the bottom right, however the position and rotation of these can be changed.

## Making a Datapack

Whilst this wiki will not provide a complete guide for how Datapacks work, some hints will be provided.

Firstly, the [Synthetics Specific Data](https://github.com/TheDrOfDoctoring/Synthetics/tree/master/src/generated/resources/data/synthetics/synthetics) can be found here. This is all the definitons for abilities, body parts, augments, et cetera. The parent folder to this contains all synthetics data, including recipes, tags and loot tables.

Vanilla datapack systems only work on a per-world basis, however there are some mods that can be used to provide datapacks that apply across every world created on a modpack.

For example, the [KubeJS Data Folder](https://kubejs.com/wiki/folder-structure/data) or [Open Loader](https://www.curseforge.com/minecraft/mc-mods/open-loader).

If you want more in-depth information on datapacks in general, check the [Minecraft Wiki](https://minecraft.wiki/w/Data_pack)


## Custom Recipes

For more information on how to create custom Synthetic Forge recipes, or how to create recipes with Synthetics items as outputs, please refer to the [Recipes Page](Recipes.md)