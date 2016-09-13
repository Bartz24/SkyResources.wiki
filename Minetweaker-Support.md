Sky Resources adds Minetweaker/CraftTweaker support. This will be updated to latest version.

`//Combustion`

`//OutputStack, heatNeeded, inputStacks`

`mods.skyresources.combustion.addRecipe(<minecraft:dirt> * 16, 200, [<minecraft:cobblestone> * 3, <minecraft:sand>]);`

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

`//OutputStack, inputBlock, oreDictionaryCheck, chance (optional, 0.0-1.0)`

`mods.skyresources.rockgrinder.addRecipe(<minecraft:dirt> * 16, <minecraft:stone>, true, 0.5);`

`//OutputStack`

`mods.skyresources.rockgrinder.removeRecipe(<minecraft:sand>);`

` `

`//Freezer`

`//OutputStack, inputStack, ticks`

`mods.skyresources.freezer.addRecipe(<minecraft:diamond>, <minecraft:stone>, 1200);`

`//OutputStack`

`mods.skyresources.freezer.removeRecipe(<minecraft:dirt:1>);`

` `

`//Crucible`

`//OutputFluid, inputStack`

`mods.skyresources.crucible.addRecipe(<liquid:lava> * 400, <minecraft:stone>);`

`//OutputFluid`

`mods.skyresources.crucible.removeRecipe(<liquid:lava> * 200);`

` `

`//Water Extractor (Insert)`

`//OutputBlock, waterAmount, inputBlock`

`mods.skyresources.waterextractor.insert.addRecipe(<minecraft:log>, 200, <minecraft:cobblestone>);`

`//OutputBlock`

`mods.skyresources.waterextractor.insert.removeRecipe(<minecraft:clay>);`

` `

`//Water Extractor (Extract)`

`//WaterAmount, inputBlock, outputBlock (optional)`

`mods.skyresources.waterextractor.extract.addRecipe(1, <minecraft:sand>, <minecraft:gravel>);`

`//InputBlock, waterAmount`

`mods.skyresources.waterextractor.extract.removeRecipe(<minecraft:leaves>, 50);`

` `

`//Heat Sources`

`//heatBlock, heatValue`

`mods.skyresources.heatsources.addHeatSource(<minecraft:obsidian>, 10);`

`//OutputStack (Doesn't work with blocks that don't have an item form)` 

`mods.skyresources.heatsources.removeHeatSource(<minecraft:torch>);`

