Sky Resources adds Minetweaker/CraftTweaker support. This will be updated to latest version.

`//Combustion`

`//OutputStack, heatNeeded, inputStacks`

`mods.skyresources.combustion.addRecipe(<minecraft:dirt> * 16, 200, <minecraft:cobblestone> * 3, <minecraft:sand>);`

`//OutputStack`

`mods.skyresources.combustion.removeRecipe(<minecraft:diamond>);`

` `

`//Concentrator`

`//OutputBlock, heatNeeded, inputBlock, inputStack`

`mods.skyresources.concentrator.addRecipe(<minecraft:dirt>, 200, <minecraft:cobblestone>, <minecraft:diamond>);`

`//OutputBlock`

`mods.skyresources.concentrator.removeRecipe(<minecraft:iron_ore>);`

` `

`//Infusion`

`//OutputStack, healthNeeded, inputBlock, inputStack`

`mods.skyresources.infusion.addRecipe(<minecraft:dirt> * 16, 20, <minecraft:cobblestone>, <minecraft:blaze_powder>);`

`//OutputStack`

`mods.skyresources.infusion.removeRecipe(<minecraft:dirt:1>);`

` `

`//Rock Grinder`

`//OutputStack, inputBlock, oreDictionaryCheck`

`mods.skyresources.rockgrinder.addRecipe(<minecraft:dirt> * 16, <minecraft:stone>, true);`

`//OutputStack`

`mods.skyresources.rockgrinder.removeRecipe(<minecraft:sand>);`

` `

`//Freezer`

`//OutputStack, inputStack, ticks`

`mods.skyresources.freezer.addRecipe(<minecraft:diamond>, <minecraft:stone>, 1200);`

`//OutputStack`

`mods.skyresources.freezer.removeRecipe(<minecraft:dirt:1>);`

` `

`//Heat Sources`

`//heatBlock, heatValue`

`mods.skyresources.heatsources.addHeatSource(<minecraft:obsidian>, 10);`

`//OutputStack (Doesn't work with blocks that don't have an item form)` 

`mods.skyresources.heatsources.removeHeatSource(<minecraft:torch>);`

