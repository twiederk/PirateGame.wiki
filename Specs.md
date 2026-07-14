# Technical
* World map
  * width:  256 = `4 * 64`
  * height: 192 = `3 * 64`
* viewport
  * width: 640 px
  * height: 480 px

# ProcWorldGen
* `deep_water_arr` contains deep water positions
* `shallow_water_arr` contains shallow water positions		
* `sand_arr` contains sand, grass and cliff positions
* `grass_arr` contains grass, and cliff positions
* `tree_arr` contains grass positions which overlap with tree positions on tree noise


# Seeds
| Seed  | Description |
| -------- | ------- |
| `-57` | First world to implement trading system and cities |
| `1017542286` | |



# Physics Layer

| Layer | Name | Id in `world.tres` |
| -------- | ------- | ------- |
| Layer 1 | player | - |
| Layer 2 | water | 0 |
| Layer 3 | land | 1 |
| Layer 4 | environment | 2 |
