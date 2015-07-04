## Useful functions for debugging:

### Internal Environments
Create a new Internal environment from a starting point, using a simple array of directions to create the internal environment

Arguments: `(player.internalEnvironments{ieIndex}, [<cardinal direction string array>])`

Examples:  
`quickstitchInternalEnvironment(player.internalEnvironments{0},["north", "east", "southwest"])`
`quickstitchInternalEnvironment(getCurrentInternalLocation(),internalEnvironmentConstants["TOWN2"])`

### Inventory
Add item(s) to a player's or location's inventory:

Arguments: 
* replace `inventory` with: either `"player"`, `<number>` (an internalEnvironment index, `getCurrentInternalLocation()` is handy, or `new Location(player.currentLocation.x, player.currentLocation.y)` for the player's location in the world.
* replace `item` with any of assets.js's items (pretty much anything from `itemLibrary.food`, `itemLibrary.consumable`, and `itemLibrary.craftable`)
* quantity is the total number of the items to be added to the inventory  

Note: This list may not get updated, so see asset.js's getGenericItemAsset(item) to see the inventory-able items.

`addItemsToInventoryModel(resolveInventory(inventory), getGenericItemAsset(item), quantity)`