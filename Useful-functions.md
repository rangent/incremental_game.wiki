## Useful functions for debugging:

### Internal Environments
_Create a new Internal environment_
_Arguments: `(player.internalEnvironments{ieIndex}, [<cardinal direction string array>])`
Examples:
`quickstitchInternalEnvironment(player.internalEnvironments{0},["north", "east", "southwest"]);`
`quickstitchInternalEnvironment(getCurrentInternalLocation(),internalEnvironmentConstants["TOWN2"]);`