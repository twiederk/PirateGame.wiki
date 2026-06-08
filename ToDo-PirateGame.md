# Requirements

## Business
* [x] Format gold of player: 1000 => 1.000 (see MathDungeon -> Quersumme)
* [x] Display seed
* [x] Bug: Habors appear on farm land, but should only appear on coast



## Technical
* [ ] draw function of get_price
* [ ] Should Town.initialize_inventory() called in Town._ready()?
* [ ] Cover simulation with unit tests
* [ ] fix unit tests of TradingSystem


# To-Dos
* Bug: When player enters habor by boat and exits the city the state must be again BOAT, but it is LAND
  * use TDD here!!!
* TradingItem
  * Allow stock to be 0
  * Should there be a max number for stock
  * Avoid that price can be 0 or negative for TradingItem
  * use TDD here!!!
* How does the funktion behave with different base values?
  * Draw function in excel
```
	var base = 15
	for x in range(0, 1000):
		var y = int(base * (20.0 / max(x, 1)))
		print(str(x) + ": " + str(y))

```