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
- [ ] Move methods from TradingSystem to proper classes
- [ ] TradingSystem should not directly manipulate vars of player. Player should offer methods for this and hide his internal data instead.
- [ ] In TownMenu _update_gui and _update_all_rows contain duplicate code (see display of Gold and Laderaum)


# To-Dos
