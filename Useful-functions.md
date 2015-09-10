# Useful functions for debugging (or cheating):

## Internal Environments
**Create a new Internal environment from a starting point, using a simple array of directions to create the internal environment**

Useful function:  
`quickstitchInternalEnvironment(internalLocation,cardinalDirectionStringArray)`

Examples:  
* `quickstitchInternalEnvironment(player.internalEnvironments{0},["north", "east", "southwest"])`
* `quickstitchInternalEnvironment(getCurrentInternalLocation(),internalEnvironmentConstants["TOWN2"])`

**Create a new outdoor location (not the settlement)**

Start: go to another outdoor location away from town

* `establishNewInternalEnvironment(player.currentLocation, false);`

Then go inside and: 

* `quickstitchInternalEnvironment(getCurrentInternalLocation(),internalEnvironmentSegments["WINDING_PATH"]);`

Or to get a segment that is rotated by some random angle and call it "Cave":

* `quickstitchInternalEnvironment(getCurrentInternalLocation(),
            rotateDirections(internalEnvironmentSegments["WINDING_PATH"], degreesOfRotation[rand(0,degreesOfRotation.length-1)]),
            "Cave");`

## Inventory
**Add item(s) to a player's or location's inventory**

Useful function:  
`addItemsToInventoryModel(inventory, genericItem, integer)`

Arguments: 
* replace `inventory` with: either `"player"`, `<number>` (an internalEnvironment index, `getCurrentInternalLocation()` is handy, or `new Location(player.currentLocation.x, player.currentLocation.y)` for the player's location in the world.
* replace `item` with any of assets.js's items (pretty much anything from `itemLibrary.food`, `itemLibrary.consumable`, and `itemLibrary.craftable`)
* quantity is the total number of the items to be added to the inventory  

Note: This list may not get updated, so see asset.js's getGenericItemAsset(item) to see the inventory-able items.

Examples:  
* `addItemsToInventoryModel(resolveInventory("player"), getGenericItemAsset("Apple"), 1)`
* `addItemsToInventoryModel(resolveInventory(0), getGenericItemAsset("Stick"), 1)`
* `addItemsToInventoryModel(resolveInventory(new Location(player.currentLocation.x, player.currentLocation.y), getGenericItemAsset("FirewoodBundle"), 1)`
* _To immediately redraw the inventory tables:_ `drawInventoryTable();`