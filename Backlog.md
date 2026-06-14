# New
* Bug: `ship_sailing.tres`: Segelship => Segelschiff
* Player moves to fast on land (reduce `LAND_SPEED`)
* Display town names on map
* Display town names only when player has visited the town
* Add border of water around world
* Display message when game is saved


# Now
* Save/load inventory of player
* Save/load inventory of towns
* Add forest as land area
* Add Woodcamp in forest as new town
* Add more goods (wood)
* Support smaller and larger towns. Later towns have more goods to trade and their sprite has more houses
* Improve image of sailing ship
* Add Player.global_position and Player.tile_map_position to debug screen
* Generate background images for towns with AI
* Habor and farm should have different images
* Bug: When player enters habor by boat and exits the city the state must be again BOAT, but it is LAND => use TDD here!!!
* Bug: When coast is north the player can't disembark ship
* Display player inventory (gold, goods, ship)
* Hide Ship table when town offers no ships
* Create command line to export project



# Next
* Player moves slower through forest
* Smaller ships decade faster
* Create ShopMenu as part of Town to allow to by ships
* Allow to buy wagons to increase capacity of player
* Search for websites which offer AI to create content for games like images, sprite sheets, etc.
* Display sound when displaying  message in TownMenu
* Publish game on Stream
* The player can add buildings to a town (Kontor, Kirche, Kathedrale, Dom, Rathaus, ...).
  * Adding buildings increases the rank of the player.
  * The player can increase the size of the city by adding buildings
* The Kontor allows the player to store goods
* Player starts in a town. Does the player need a home town?
* Cover Trading.simulation with unit tests
* Add Town.stock_limit
* The collision sprite of the ship doesn't match the sprite of the player
* Should there be a max number for stock of towns?
* Improve collision of tiles for coast
* Improve drawing of tiles for coast
* Add new Mine in mountains as new town
* Bug: More than one town can be in same location
* Bug: Starting position in town
* Bug: Starting position in cliff
* Bug: Starting position in tree
* Bug: Player can leave screen if land reaches to lower (south) border, maybe same is possible for right (east)
* Add fish to water, which can be collected by player
* Add day and night cycle. At night the player can't see where to travel, but towns and other caravans can have lights.
* Add page to display game controls (ESC -> quit; E -> board/disemark ship, w/a/s/d and arrow key for movement)
* How large must the noise texture be?
* Add overview map
* Add treasure
* Create claude structure and files
* Add Godot CLI to allow AI to execute test

# Later
* Use only one tileset for all terrains (see [
Godot 4 TileMap Tutorial Ep 10 | Advance Terrains in Godot 4.3](https://www.youtube.com/watch?v=qqBhzkUiIKM))
* Add fog of war
* Replace Town_Menu with real town map
* Add more place to explore on map (treasure, cities of different size, ancient sites, lost places)
* Add battle system battle system (land and water)
* Add promotion system with new titles
* Add NPC player which also journey in the world and get titles. They compete with the player for titles.
* Add rivers
* Add appliction icon
* Use own terrains from other games
* Add GUT for tests

