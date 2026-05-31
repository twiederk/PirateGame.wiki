# New
- Replace Town_Menu with real town map
- Add day and night cycle. At night the player can't see where to travel, but towns and other caravans can have lights.
- Create GoodRow row as own scene (TownMenu)
- Cover simulation with unit tests
- fix unit tests of TradingSystem
- draw function of get_price
- Refactor TradingSystem
  - Replace json with real classes and properties
  - Move methods to proper classes (Player, Town)
- In town menu remove dollar sign in price column. Add gold instead
- Bug: Fix display of town name in town menu


# Now
* What makes fun in the game
  * Get inspiration form Pirates from Sid Meier, Heart of Africa (c64) and Gold of the Americans
  * Explore map => more intresting map, treasure, cities, ancient sites, lost places
  * Make money by trading between cities => implement trading
  * Battles => implement battle system (land and water)
  * Promotion => new titles
* Bug: When coast is north the player can't disembark ship
* Improve collision of tiles for coast
* Improve drawing of tiles for coast
* Create spritesheet for ship
* The collision sprite of the ship doesn't match the sprite of the player


# Next
* Add page to display game controls (ESC -> quit; E -> board/disemark ship, w/a/s/d and arrow key for movement)
* Bug: Starting position in cliff
* Bug: Starting position in tree
* Startup takes long maybe generation of noise is the reason
* How large must the noise texture be?
* Create separate scene for tilemap
* Bug: Player can leave screen if land reaches to lower (south) border, maybe same is possible for right (east)
* Add start menu
* Add overview map
* Add treasure
* Add screenshot to `README.md`
* Create claude structure and files
* Fix magic numbers in `proc_gen_world.gd`


# Later
* Add rivers
* Add appliction icon
* Use own terrains from other games
* Add GUT for tests
* Add shallow and deep water
