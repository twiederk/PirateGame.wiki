# Requirements

## Business
* [ ] Add overview map
* [ ] Raider does not move when inventory screen is shown (pause mode)
* [ ] Reduce zoom out to 1.2



## Technical
* [ ] Rename `_on_town_tile_town_entered` to `_on_town_entered`
* [ ] Rename `_on_town_menu_town_left` to `_on_town_left`




# To-Dos
* Player position must only updated when map is shown
* display towns on minimap
  * draw towns directly on minimap image
  * draw towns in light brown
  * Add TILE_SIZE / 2 to town postion to place them directly on a tile
* game pause when minimap is shown
  * game pause is only for pause menu
  * add additional flag/enum for simulation_pause and use it for town, inventory, minimap
    * stop calling TradingSystem.simulation, ProcGenWorld.simulation
    * stop executing player movement, raider movement
* rename mini_map files to minimap, maybe even class MiniMap to Minimap
* Improve animated sprite of minimap player: 100% red, larger circle




