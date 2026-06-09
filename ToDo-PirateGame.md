# Requirements

## Business
- [ ] Allow to buy a ship in habor



## Technical
- [ ] TradingItem => use TDD here!!!
  - [ ] Allow stock to be 0
  - [ ] Ensure that stock of TradeItem could not be negative
  - [ ] Should there be a max number for stock
  - [ ] Avoid that price can be 0 or negative for TradingItem
- [ ] Move methods from TradingSystem to proper classes
- [ ] Remove internal variables form TradingSystem
  - [ ] var _player: Player
  - [ ] var _towns: Array[Town]
- [ ] TradingSystem should not directly manipulate vars of player. Player should offer methods for this and hide his internal data instead.
- [ ] In TownMenu _update_gui and _update_all_rows contain duplicate code (see display of Gold and Laderaum)


# To-Dos
