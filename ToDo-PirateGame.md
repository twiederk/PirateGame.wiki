# Requirements

## Business
* [x] Place more fish in deep water
* [x] Display message when player collects fish
* [x] Replace town name "Clausthal-Zellerfeld"
* [ ] Add grain to be collected by the player
* [ ] Allow the player to choose between his ships
* [ ] Bug: When game is loaded a promotion message based on gold is displayed



## Technical
* [x] Play the game
* [x] Replace `ProcGenWorld` `city_denstity` and `good_denstity` with percentage
* [ ] Create `Serialization` class for `Player`, `ProcGenWorld `and `TradingSystem` to reduce code and resposibility for these classes
* [ ] Refactore `ProcGenWorld.set_save_data` and create `_restore_good_inventory_from_save` function
* [ ] Add test to set_save_data on `TradingSystemSerializer` and `ProcGenWorldSerializer` when save_data is missing (see `test_player.test_set_save_data_missing_data_use_defaults`)





# To-Dos
* [ ] Create `TradingSystemSerializer`
* [ ] Create `PlayerSerializer`
* [ ] Create `ProcGenWorldSerializer`
* Draw grain sprite
* Draw wood sprite
* Allow different sprites for good.tscn
* Save and load different goods

