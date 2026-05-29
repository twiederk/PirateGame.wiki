# Requirements

## Business
* [ ] Implement trading system with two cities



## Technical



# To-Dos
- Remove game_time from TradingSystem this is handled by the SimulationTimer
- Add PriceUpdateTimer
- rename uodate_cached_stock to update_price
- Refactor TownMenu to avoid internal variables like: _trading_system, _player and _town (maybe not all)
- Replace json with real classes and properties
  - Fix TownTile with TownResource
- Move methods to proper classes
- TradingSystem gets Autoload
- Use int instead of string for ids.
- Simulation
  - Time progression
  - Price recalculation after updates
  - Trigger time passage during travel
