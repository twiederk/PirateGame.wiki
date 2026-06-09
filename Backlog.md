# New
* Display player inventory (gold, goods, ship)
* Add new towns (Woodcamp in forest, Mine in mountains)
* Add forest as land area
* Allow to save and load game
* Add more goods
* Smaller ships are slower and decade faster
* Generate background images for towns with AI
* Try to replace the wanderer sprite map with sprite map of boat
* Support smaller and larger towns. Later towns have more goods to trade and their sprite has more houses

# Now
* Bug: When player enters habor by boat and exits the city the state must be again BOAT, but it is LAND => use TDD here!!!
* TradingItem => use TDD here!!!
  * Allow stock to be 0
  * Ensure that stock of TradeItem could not be negative
  * Should there be a max number for stock
  * Avoid that price can be 0 or negative for TradingItem
* Habor and farm should have different images
* Display messages when buying and selling goods, like "Nicht genug Geld", "Laderaum voll"
* Move methods from TradingSystem to proper classes
* Remove internal variables form TradingSystem
  * var _player: Player
  * var _towns: Array[Town]
* TradingSystem should not directly manipulate vars of player. Player should offer methods for this and hide his internal data instead.
* Rename Player.inventory and Town.inventory to stock and use StockItem, maybe TownStockItem and PlayerStockItem
* Bug: When coast is north the player can't disembark ship
* Improve collision of tiles for coast
* Improve drawing of tiles for coast
* Create spritesheet for ship
* The collision sprite of the ship doesn't match the sprite of the player


# Next
* In TownMenu _update_gui and _update_all_rows contain duplicate code (see display of Gold and Laderaum)
* Bug: Player should not start in town
* Bug: More than one town can be in same location
* Create command line to export project
* Add fish to water, which can be collected by player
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
* Add more place to explore on map (treasure, cities of different size, ancient sites, lost places)
* Add battle system battle system (land and water)
* Add promotion system with new titles
* Add NPC player which also journey in the world and get titles. They compete with the player for titles.
* Add rivers
* Add appliction icon
* Use own terrains from other games
* Add GUT for tests
* Add shallow and deep water
