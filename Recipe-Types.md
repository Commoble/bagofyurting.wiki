Bag of Yurting adds the following recipe serializers for use in recipe jsons.

## Shaped Bag of Yurting Upgrade

The `bagofyurting:shaped_bag_of_yurting_upgrade` crafting recipe format has the same format as [vanilla shaped recipes](https://minecraft.fandom.com/wiki/Recipe#crafting_shaped), but with several special properties; if the crafting result is a bag of yurting, and at least one of the ingredients in the recipe is also a bag of yurting, then additional data will be added to the result:

* The new bag's tier will be one tier higher than the lowest-tier bag used in the ingredients
* If any of the ingredient bags are dyed, then the new bag's color will be a blend of the colors of the dyed ingredient bags

The shaped upgrade is no longer used by default as of version 1.2.0.0, as the default upgrade recipe now uses the shapeless recipe; the shaped format is still useable by datapacks.

## Shapeless Bag of Yurting Upgrade

The `bagofyurting:shapeless_bag_of_yurting_upgrade` crafting recipe format has the same format as [vanilla shapeless recipes](https://minecraft.fandom.com/wiki/Recipe#crafting_shapeless), but with the same tier-upgrading and dying properties as the shaped upgrade recipe.

## History

| Version | Changelog
|---|-
| 1.16.4-1.2.0.0 | Added shapeless upgrade recipe type; the default upgrade recipe now uses the shapeless format
| 1.0.0.0 | Added shaped upgrade recipe type