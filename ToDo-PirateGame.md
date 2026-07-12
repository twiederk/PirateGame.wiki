# Requirements

## Business
* [ ] Treasure map can be of different size
* [ ] Treasure maps should not be available in every town
* [ ] When to regenerate treasure maps?


## Technical
* [ ] Code of `ProcGenWorld.generate_*` methods can be moved to `Generator*` classes



# To-Dos
* Create three TreasureResources
  * common, rare, very rare
  * 100x100, 75x75, 50x50
  * Lowest to highest price
  * Lowest to highest reward
* Every town gets a treasure property, if it's null no map can be bought
* Generate treasure map creates different TreasureResources and give it to towns
* Simulation calls generate treasure to max, like goods and raiders do





