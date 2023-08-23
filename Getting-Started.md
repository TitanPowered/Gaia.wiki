Check [[Commands]] for a list of all available actions.

## Creating an Arena
1. Select a region with a wooden axe or WorldEdit 
1. Type and execute `/gaia create <name>`
1. Wait for confirmation and you are done!

#### A couple notes
Arenas are automatically split into chunk sub-regions and are saved individually on your server's storage.
This allows arenas to be loaded in parts without taxing your server's memory and GC. Thus, for optimal results, make sure your arenas are chunk aligned. Only basic information about arenas is kept in memory, chunk data is only loaded when an arena is reverting, making the plugin extremely lightweight.

It's recommended you use an SSD to ensure disk IO is not a bottleneck.

## Reverting an Arena
Use `/gaia revert` to revert the arena you are currently standing in.

You can also specify the arena to revert by providing its name `/gaia revert [name]`

#### A couple notes
When reverting an arena, Gaia verifies the file integrity for each individual saved sub-region.
This ensures that any corrupted data will NOT affect your world.

## Arena Points
Points are basically coordinate positions inside an arena that act as a teleportation warp.

The goal of arena points is NOT to replace warps but rather be used as spawnpoints inside an arena.