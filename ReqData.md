# Fields:
**type** (String, Default: "none")

The type of requirement.
Requirements can be:
* none - Default requirement, always will be true
* advancement - True if the player has the advancement
* item - True if the item can be found in the inventory
* worldage - True if the world is as old or older than the value in days

**value** (String, Default: "")

Value for the requirement type. Examples:
* advancement - "minecraft:story/iron_tools"
* item - "minecraft:egg"
* worldage - "2"