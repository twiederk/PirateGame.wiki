# Requirements

## Business
* [ ] Player needs hint where to find next treasure map
* [x] Add margin to world
* [x] Cities should not spawn at edge of world
* [x] Bug: Towns can span on mountain/cliff
* [x] Bug: More than one town can be in same location
* [x] Bug: Raider can span on mountain/cliff
* [x] Flowers grow only in grassland not in forest 


## Technical
* [x] Update batch commands to Godot 4.7
* [x] Bug: `ProcGenWorld.get_raiders` reports nodes exit as children of node `ProcGenWorld.raiders` which are not of type `Raider`. Added `print` statements to get more information. Suggestion it is part of the `FightCloud` animation.


# To-Dos
* Add `ProgGenWorld.get_towns_with_treasure`
* Add `towns_with_treasure` to `TownMenu.init` as parameter
* When the town has treasure nothing has to be changed in `TownMenu`
* When the town has no treasure. Select the nearest town out of `towns_with_treasure`
* When `nearest_town_with_treasure` is already visited set text of treasure_hint_label to: "In `nearest_town_with_treasure.name` verkaufen sie eine Schatzkarte.
* When `nearest_town_with_treasure` is not visited, determine the cardinal direction based on the degrees of the direction vector (north, northeast, east, sountheast, south, southwest, west or northwest. Set the text of treasure_hint_label to "In einer Stadt im `cardinal direction` verkaufen sie eine Schatzkarte.
* Based on the treasure_resource of the treasure of the city it can also be written:
  * common: ...verkaufen sie eine Schatzekarte...
  * rare: ...verkaufen sie eine seltene Schatzekarte...
  * very rafe: ...verkaufen sie eine sehr seltene Schatzekarte...


