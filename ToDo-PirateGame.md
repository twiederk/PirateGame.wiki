# Requirements

## Business
- [ ] Allow to buy a ship in habor



## Technical
- [x] TradingItem
  - [x] Allow stock to be 0
  - [x] Ensure that stock of TradeItem could not be negative
- [x] Remove internal variables form TradingSystem
  - [x] var _player: Player
  - [x] var _towns: Array[Town]
- [x] Add data hiding for Player._inventory
- [x] Add data hiding for Town._inventory
- [x] Add data hiding for TradingItem._good_resource
- [x] In TownMenu _update_gui and _update_all_rows contain duplicate code (see display of Gold and Laderaum)


# To-Dos
* Add Player.has_ship: bool = false
* Check in _input if has_ship is true, only then the input of 'e' is executed
* Add button to buy ship to TownMenu
  * Disable button when player already has_ship
* The price for the ship is written on the button like: Schiff kaufen (500 gold)
* _on_buy_ship_button_pressed
  * check if player has enough gold
  * remove gold from player
  * Player.has_ship = true
