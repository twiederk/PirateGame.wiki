# Requirements

## Business
* [ ] Player needs hint where to find next treasure map
* [ ] Flowers grow only in grassland not in forest 
* [x] Cities should not spawn at edge of world
* [ ] Add border of water around world
* [ ] Bug: At border of map player can sail into forest, because grass tiles are directly at the coast
* [x] Bug: Towns can span on mountain/cliff
* [x] Bug: More than one town can be in same location
* [ ] Bug: Raider can span on mountain/cliff


## Technical
* [x] Update batch commands to Godot 4.7
* [x] Bug: `ProcGenWorld.get_raiders` reports nodes exit as children of node `ProcGenWorld.raiders` which are not of type `Raider`. Added `print` statements to get more information. Suggestion it is part of the `FightCloud` animation.


# To-Dos
* Towns
  * Spawn away from border
  * Spawn on different place than other
  * Spawn in sand, grass or plain
* Raiders
  * Spawn away from border
  * Spawn on different place than other
  * Spawn in sand, grass or plain



