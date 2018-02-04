**Sky Resources adds Minetweaker/CraftTweaker support. This will be updated to latest version (current: _**1.12 pre-2.2.0**_).**

## Cauldron Cleaning
```
mods.skyresources.cauldronclean.addRecipe(ItemStack output, ItemStack input);
mods.skyresources.cauldronclean.addRecipe(ItemStack output, ItemStack input, float chance);
mods.skyresources.cauldronclean.removeRecipe(ItemStack output);
```

## Combustion
```
mods.skyresources.combustion.addRecipe(ItemStack output, ItemStack[] input, int temperature);
mods.skyresources.combustion.removeRecipe(ItemStack output);
```

## Crucible
```
mods.skyresources.crucible.addRecipe(LiquidStack output, ItemStack input);
mods.skyresources.crucible.removeRecipe(LiquidStack output);
```

## Condenser
```
mods.skyresources.condenser.addRecipe(ItemStack output, int tickTime, ItemStack catalyst, LiquidStack inputFluid);
mods.skyresources.condenser.addRecipe(ItemStack output, int tickTime, ItemStack catalyst, ItemStack inputBlock);
mods.skyresources.condenser.removeRecipe(ItemStack output);
```

## Freezer
```
mods.skyresources.freezer.addRecipe(ItemStack output, ItemStack input, int ticks);
mods.skyresources.freezer.removeRecipe(ItemStack output);
```

## Heat Sources (ONLY works with blocks that have an item form)
```
mods.skyresources.heatsources.add(ItemStack stack, int heatValue);
mods.skyresources.heatsources.remove(ItemStack stack);
```

## Life Infusion
```
mods.skyresources.infusion.addRecipe(ItemStack output, ItemStack inputStack, ItemStack inputBlock, int health);
mods.skyresources.infusion.removeRecipe(ItemStack output);
```

## Rock Grinder
```
mods.skyresources.rockgrinder.addRecipe(ItemStack output, ItemStack input);
mods.skyresources.rockgrinder.addRecipe(ItemStack output, ItemStack input, float chance);
mods.skyresources.rockgrinder.removeRecipe(ItemStack output);
```

## Cutting Knife
```
mods.skyresources.knife.addRecipe(ItemStack output, ItemStack input);
mods.skyresources.knife.removeRecipe(ItemStack output);
```

## Water Extractor (Extract)
```
mods.skyresources.waterextractor.extract.addRecipe(int waterOut, ItemStack output, ItemStack/OreDict input);
mods.skyresources.waterextractor.extract.removeRecipe(int waterOut, ItemStack output, ItemStack/OreDict input);
```

## Water Extractor (Insert)
```
mods.skyresources.waterextractor.insert.addRecipe(ItemStack output, ItemStack input, int waterIn);
mods.skyresources.waterextractor.insert.removeRecipe(IItemStack output);
```

## Fusion
```
mods.skyresources.fusion.addRecipe(ItemStack output, ItemStack[] input, float catalystUsedPerCraft);
mods.skyresources.fusion.removeRecipe(ItemStack output```
);
```

## Catalysts (Fusion)
```
mods.skyresources.catalysts.add(ItemStack stack, float value);
mods.skyresources.catalysts.remove(ItemStack stack);
```