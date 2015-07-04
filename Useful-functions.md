## Useful functions for debugging:

### Internal Environments
Create a new Internal environment from a starting point, using a simple array of directions to create the internal environment

Arguments: `(player.internalEnvironments{ieIndex}, [<cardinal direction string array>])`

Examples:  
`quickstitchInternalEnvironment(player.internalEnvironments{0},["north", "east", "southwest"]);`
`quickstitchInternalEnvironment(getCurrentInternalLocation(),internalEnvironmentConstants["TOWN2"]);`