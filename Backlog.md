# New
* Target of the game is live the life of a trader in the Baroque epoch. The player can even die. He can continue the game as a child of him. Strokes of fate should cover his path of life.



# Now
* Use town names of Baroque period
* Play success sound when player achieves new rank, buys good or ship, collects fish
* Add treasure
  * Player can carry only on treasure map
  * Treasure maps can be bought in towns
  * Treasure map shows part of minimap with red cross at treasure location
  * Treasure map is displayed in inventory screen
  * New treasure scene needed with Area2D which can be entered and exited by the player. When entered and 'S' is presse the treasure is found => Message with money, maybe new title
  * Load and save treasure locations and treasure maps




# Next
* Fill diary of player what has happend in his life. Events: born in start town, entered new town, received new title* Everyone moves slower (Reduce speed of Player, Boat, Ship, Raider)
* Display info at `DebugScreen`. Number of towns, raiders, goods and number of simulation runs
* Flowers grow only in grassland not in forest 
* Place raiders evenly distributed across ProcGenWorld (see book Next Level)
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
* Display visited towns differently on minimap, maybe with name
* Bug: At border of map player can sail into forest, because grass tiles are directly at the coast
* Towns could build own buildings based on there goods, involving the city to next level
* The player can buy horse, horse and cart to move faster and carry more
* Bug: When game is loaded a promotion message based on gold is displayed
* Join German game development community
* Add application icon
* Add battle system battle system (land and water)
* Player starts in a town. Does the player need a home town?
* When player starts in habor, it is ensured that he could by a ship.
* Add Player.global_position and Player.tile_map_position to debug screen
* Create ShopMenu as part of Town to allow to by ships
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
* Bug: It seems that the game sometimes lags
* In the north of the world should be more winter towns
* Setting should be: This epoch is called the Baroque period (approx. 1600 to 1750), or more precisely, the Age of Absolutism.
* Provide prepared maps, like Franconia, Bavaria, Germany or Europe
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
