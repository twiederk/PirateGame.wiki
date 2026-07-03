# New
* save and load raiders
* Bug: At border of map player can sail into forest, because grass tiles are directly at the coast
* The world map should be decided in blocks. This blocks can then be used to hide the map and to place raiders equally across the map
* Display visited towns differently on minimap, maybe with name
* Add town to `test_proc_world_gen.test_generate_minimap`
* rename mini_map files to minimap, even class MiniMap to Minimap
* Player should not be robbed at the beginning of the game
* game pause when minimap is shown
  * game pause is only for pause menu
  * add additional flag/enum for simulation_pause and use it for town, inventory, minimap
    * stop calling TradingSystem.simulation, ProcGenWorld.simulation
    * stop executing player movement, raider movement
* Raider does not move when inventory screen is shown (pause mode)
* Reduce zoom out to 1.2
* Rename `_on_town_tile_town_entered` to `_on_town_entered`
* Rename `_on_town_menu_town_left` to `_on_town_left`


# Now
* Everyone moves slower (Reduce speed of Player, Boat, Ship, Raider)
* Display fighting animation, when raider captures player, like in comics
* Place raiders evenly distributed across ProcGenWorld (see book Next Level)
* Play success sound when player achieves new rank, buys good or ship, collects fish
* Goods should spawn outside of player view field
* Why have towns disappeared? 3044944575
* Add animation of shaking trees when player moves through forest
* Add border of water around world
* Improve collision of tiles for coast
* Bug: When coast is north the player can't disembark ship
* Add Town.stock_limit
* The player can add buildings to a town (Kontor, Kirche, Kathedrale, Dom, Rathaus, ...).
  * Adding buildings increases the rank of the player.
  * The player can increase the size of the city by adding buildings
* Add Titles based on buildings: Herr, Baron, Graf, Fürst, Großfürst, Kurfürst, König 
* Allow to buy wagons to increase capacity of player
* Support smaller and larger towns. Later towns have more goods to trade and their sprite has more houses




# Next
* Towns could build own buildings based on there goods, involving the city to next level
* The player can buy horse, horse and cart to move faster and carry more
* Bug: When game is loaded a promotion message based on gold is displayed
* Join German game development community
* Add application icon
* Add battle system battle system (land and water)
* Add treasure
* Create command line to export project
* Allow vscode to start the game
* Player starts in a town. Does the player need a home town?
* When player starts in habor, it is ensured that he could by a ship.
* Add Player.global_position and Player.tile_map_position to debug screen
* Create ShopMenu as part of Town to allow to by ships
* Hide Ship table when town offers no ships
* Generate background images for towns with AI
* Habor and farm should have different images
* Player moves slower through forest
* Search for websites which offer AI to create content for games like images, sprite sheets, etc.
* Display sound when displaying  message in TownMenu
* Publish game on Stream
* The Kontor allows the player to store goods
* Cover Trading.simulation with unit tests
* The collision sprite of the ship doesn't match the sprite of the player
* Improve drawing of tiles for coast
* Add new Mine in mountains as new town
* Bug: More than one town can be in same location
* Add day and night cycle. At night the player can't see where to travel, but towns and other caravans can have lights.
* Add page to display game controls (ESC -> quit; E -> board/disemark ship, w/a/s/d and arrow key for movement)
* How large must the noise texture be?
* Create claude structure and files



# Later
* Add a storm which can hit the player (on sea and on land)
* Add natural disasters like earth quake and flood, which can change the world map
* Add desasters for cities like disease
* Smaller ships decade faster
* Support German and English
* The player should die
* Family history/background
* Add more ships and titles
  * Kapitän -> Schaluppe
  * Kapitän zur See -> Brigantine
  * Flottenkapitän -> Fregatte
  * Admiral -> Linienschiff
  * Großadmiral -> mehrere Schiffe / Flotte
* Use only one tileset for all terrains (see [
Godot 4 TileMap Tutorial Ep 10 | Advance Terrains in Godot 4.3](https://www.youtube.com/watch?v=qqBhzkUiIKM))
* Add fog of war
* Replace Town_Menu with real town map
* Add more place to explore on map (treasure, cities of different size, ancient sites, lost places)
* Add NPC player which also journey in the world and get titles. They compete with the player for titles.
* Add rivers
* Use own terrains from other games
