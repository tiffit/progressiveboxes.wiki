The loot data defines all the items the box can give and their rarity and requirements.

# Fields:
**item** ([ItemData](https://github.com/tiffit/progressiveboxes/wiki/ItemData))

This defines the actual item.

**weight** (Integer, Default: 1)

The weight is the rarity of this item. The higher the weight, the more common this item is. Chance can be calculated by dividing the weight by the total weight of all the items in this box.

For example:
If Item A has a weight of 75 and Item B has a weight of 25, Item B has a 25% chance of being picked.

**group** (Integer, Default: -1)

Defines a group for the LootData. When a box is opened, only one item from a group will be chosen. Group of -1 is no group.

**requirements** ([ReqData](https://github.com/tiffit/progressiveboxes/wiki/ReqData) Array)

This defines the requirements needed to be met before the player can obtain this item through the box.