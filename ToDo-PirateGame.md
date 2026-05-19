# Requirements

## Business
* [ ] Implement trading system with two cities



## Technical



# To-Dos
Core Setup

Hardcoded seed
Smaller map
Add city tiles
Add two cities

Data Models

Define Goods (base price)
Define MarketItem (stock, supply, demand)
Define Player inventory (capacity)

City & Market

Initialize city markets
Assign production/consumption per city
Implement price calculation
Clamp prices (min/max)

UI

City screen mockup
Display:

city goods + prices
player cargo
player gold


Buy/sell controls

Trading Logic

Buy goods (update inventory, gold, stock)
Sell goods (update inventory, gold, stock)
Validate transactions (capacity, money)

Simulation

Market update loop (production/consumption)
Time progression (travel or wait)
Price recalculation after updates

Gameplay

Travel between cities
Trigger time passage during travel

Feedback

Show profit/loss
Display cargo usage
Highlight price differences


* Hardcoded seed
* smaller map
* Add tile for city
* Create city scene
* Create mockup
  * see Sid Meiers Pirates, ask AI
  * City name as title
  * Different background for different city
  * Display goods of city 
  * Display goods of player
  * Add function to buy good
  * Add function to sell good
* Add two cities on map
* Create data structure for trading system (see resources/trading_game_design.md)

