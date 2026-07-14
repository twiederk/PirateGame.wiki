# Requirements

## Business
* [ ] Player needs hint where to find next treasure map
* [ ] Add border of water around world
* [ ] Bug: At border of map player can sail into forest, because grass tiles are directly at the coast
* [x] Cities should not spawn at edge of world
* [x] Bug: Towns can span on mountain/cliff
* [x] Bug: More than one town can be in same location
* [x] Bug: Raider can span on mountain/cliff
* [x] Flowers grow only in grassland not in forest 


## Technical
* [ ] Use only one tileset for all terrains (see [Godot 4 TileMap Tutorial Ep 10 | Advance Terrains in Godot 4.3](https://www.youtube.com/watch?v=qqBhzkUiIKM)) to avoid overlapping arrays
* [x] Update batch commands to Godot 4.7
* [x] Bug: `ProcGenWorld.get_raiders` reports nodes exit as children of node `ProcGenWorld.raiders` which are not of type `Raider`. Added `print` statements to get more information. Suggestion it is part of the `FightCloud` animation.


# To-Dos



