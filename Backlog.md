# New
* Generate ideas about things/dangers which can happen during a treasure chase. Ask AI about it. 
* Divide the world by climate zones
  * Add desert. The player can be attacked by giant worms in desert.
* Remove/Disable Zoom feature. Maybe only allow it for debugging.


# Now
* Everything which spawns needs to be inside the world margins (`ProcGenWorld.WORLD_MARGIN`)
* Ensure that starting position is inside of world margin
* Improve collision of tiles for coast
* The collision sprite of the ship doesn't match the sprite of the player
* Bug: When coast is north the player can't disembark ship
* Improve drawing of tiles for coast



# Next
* Place raiders evenly distributed across ProcGenWorld (see book Next Level)
* Add new Mine in mountains as new town
* Display info at `DebugScreen`. Number of towns, raiders, goods and number of simulation runs
* Add Player.global_position and Player.tile_map_position to `DebugScreen`
* Add more place to explore on map (treasure, cities of different size, ancient sites, lost places)
* The player can add buildings to a town (Kontor, Kirche, Kathedrale, Dom, Rathaus, ...).
  * Adding buildings increases the rank of the player.
  * The player can increase the size of the city by adding buildings
* Add Titles based on buildings: Herr, Baron, Graf, Fürst, Großfürst, Kurfürst, König 
* The player can buy horse, horse and cart to move faster and carry more
* Allow to buy wagons to increase capacity of player
* Support smaller and larger towns. Later towns have more goods to trade and their sprite has more houses
* Towns could build own buildings based on there goods, involving the city to next level
* Habor and farm should have different images
* Add Town.stock_limit
* Create ShopMenu as part of Town to allow to buy ships
* Player starts in a town. Does the player need a home town?
* When player starts in habor, it is ensured that he could buy a ship.
* The Kontor allows the player to store goods
* Generate background images for towns with AI
* Family history/background
* The player should die
* Fill diary of player what has happend in his life. Events: born in start town, entered new town, received new title* Everyone moves slower (Reduce speed of Player, Boat, Ship, Raider)
* Add day and night cycle. At night the player can't see where to travel, but towns and other caravans can have lights.
* Special treasures like: Stadtzepter von Hamburg, which must be brought to specific town
* In the north of the world should be more winter towns
* Setting should be: This epoch is called the Baroque period (approx. 1600 to 1750), or more precisely, the Age of Absolutism.
* Provide prepared maps, like Franconia, Bavaria, Germany or Europe
* Add a storm which can hit the player (on sea and on land)
* Add natural disasters like earth quake and flood, which can change the world map
* Add desasters for cities like disease
* Add application icon
* Join German game development community (check [Godot Forum](https://forum.godotengine.org/))
* Publish game on Stream
* Search for websites which offer AI to create content for games like images, sprite sheets, etc.
* Display sound when displaying  message in TownMenu
* Cover Trading.simulation with unit tests
* Add page to display game controls (ESC -> quit; E -> board/disemark ship, w/a/s/d and arrow key for movement)
* Support German and English



# Later
* Use only one tileset for all terrains (see [Godot 4 TileMap Tutorial Ep 10 | Advance Terrains in Godot 4.3](https://www.youtube.com/watch?v=qqBhzkUiIKM)) to avoid overlapping arrays
* Rename game to treasure hunt
* Add animation of shaking trees when player moves through forest
* Display visited towns differently on minimap, maybe with name
* Player moves slower through forest
* Add battle system battle system (land and water)
* Display wait animation during world generation
* Bug: It seems that the game sometimes lags
* Smaller ships decade faster
* Add more ships and titles
  * Kapitän -> Schaluppe
  * Kapitän zur See -> Brigantine
  * Flottenkapitän -> Fregatte
  * Admiral -> Linienschiff
  * Großadmiral -> mehrere Schiffe / Flotte
* Replace Town_Menu with real town map
* Add NPC player which also journey in the world and get titles. They compete with the player for titles.
* Add rivers
* Add border of water around world
