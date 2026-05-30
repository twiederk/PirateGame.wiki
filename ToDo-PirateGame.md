# Requirements

## Business
* [ ] Implement trading system with two cities



## Technical



# To-Dos
- Replace SimulationTimer with delta-based time accumulation
```
var accumulator := 0.0
const SIMULATION_STEP := 1.0  # 1 second tick

func _process(delta):
    accumulator += delta

    while accumulator >= SIMULATION_STEP:
        simulate_step()
        accumulator -= SIMULATION_STEP
```
- Add price_update when necessary
- rename update_cached_stock to update_price
- Refactor TownMenu to avoid internal variables like: _trading_system, _player and _town (maybe not all)
- Replace json with real classes and properties
  - Fix TownTile with TownResource
- Move methods to proper classes
- Simulation
  - Time progression
  - Price recalculation after updates
  - Trigger time passage during travel
