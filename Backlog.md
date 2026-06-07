# New
* Add NPC player which also journey in the world and get titles. They compete with the player for titles.
* Add fish to water, which can be collected by player
* Display seed
* Format gold of player: 1000 => 1.000 (see MathDungeon -> Quersumme)
* Display messages when buying and selling goods, like "Nicht genug Geld", "Laderaum voll"
* Should Town.initialize_inventory() called in Town._ready()?
* Use EXACT coding to implement multi-good trading system
* Remove internal variables form TradingSystem
  * var _player: Player
  * var _towns: Array[Town]
* TradingSystem should not directly manipulate vars of player. Player should offer methods for this and hide his internal data instead.
* Rename Player.inventory and Town.inventory to stock and use StockItem, maybe TownStockItem and PlayerStockItem
* Cover simulation with unit tests
* fix unit tests of TradingSystem
* draw function of get_price
* Move methods to proper classes (Town)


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
* Add day and night cycle. At night the player can't see where to travel, but towns and other caravans can have lights.
* Replace Town_Menu with real town map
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
