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
* [ ] Create Serialization class for Player, ProcGenWorld and TradingSystem to reduce code and resposibility for these classes
* [ ] Refactore `ProcGenWorld.set_save_data` and create `_restore_good_inventory_from_save` function
* [ ] Add test to set_save_data on `TransferSystem` and `ProcGenWorld` when save_data is missing (see `test_player.test_set_save_data_missing_data_use_defaults`)





# To-Dos
* Add global MessageBus
* Replace PromotionWidget with MessageWidget.
* MessageWidget displays promotion messages and good messages
* MessageWidget supports different background colors

