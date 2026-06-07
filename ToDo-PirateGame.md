# Requirements

## Business
* [x] In town menu remove dollar sign in price column. Add gold instead
* [x] Bug: Fix display of town name in town menu
* [ ] Add a second good



## Technical
* [ ] Create GoodRow row as own scene (TownMenu)
* [ ] Cover simulation with unit tests
* [ ] fix unit tests of TradingSystem
* [ ] draw function of get_price
* [ ] Replace json with real classes and properties
* [ ] Move methods to proper classes (Town)



# To-Dos
* Use EXACT coding to implement multi-good trading system
  * prepare `test_player_sells_fish_in_habor` as next test for EXACT coding
* Remove internal variables form TradingSystem
  * var _player: Player
  * var _towns: Array[Town]
* TradingSystem should not directly manipulate vars of player. Player should offer methods for this and hide his internal data instead.
* Rename Player.inventory and Town.inventory to stock and use StockItem, maybe TownStockItem and PlayerStockItem
* Should Town.initialize_inventory() called in Town._ready()?
* Simulation is crashing when called after timeout()!!!
* TownResource must support all goods
* Consumen and produce must use GoodResource
