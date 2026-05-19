# Requirements

## Business
* [ ] Implement trading system with two cities



## Technical



# To-Dos
* Bug: You can make money by buying and selling the same good in the same town.

## Core Setup
- Hardcoded seed
- Smaller map
- Add city tiles
- Add two cities

## Data Models
- Define Goods (base price)
- Define MarketItem (stock, supply, demand)
- Define Player inventory (capacity)

## City & Market
- Initialize city markets
- Assign production/consumption per city
- Implement price calculation
- Clamp prices (min/max)

## UI
- see Sid Meiers Pirates, ask AI
- City screen mockup
  - City name as title
  - City goods + prices
  - player goods
  - player cargo
  - player gold
  - Different background for different city
  - Buy/sell controls
  - Add function to buy good
  - Add function to sell good

## Trading Logic
- Buy goods (update inventory, gold, stock)
- Sell goods (update inventory, gold, stock)
- Validate transactions (capacity, money)

## Simulation
- Market update loop (production/consumption)
- Time progression (travel or wait)
- Price recalculation after updates

## Gameplay
- Travel between cities
- Trigger time passage during travel




