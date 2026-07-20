# Simulating Baroque-Era Travel

*A lightweight design approach for dangerous, slow travel between cities in a trading game.*

## Core Design Idea

For a Baroque-era trading game, you do not need to simulate every day, night, village, inn, or roadside stop.

Instead, treat travel as an **expedition**. The player chooses a destination, time advances, and the journey becomes a short sequence with risk, delay, and atmosphere.

> Design goal:
>
> "That journey was not around the corner. I just spent days or weeks on the road, and something could have gone wrong."

---

# Option 1: Travel Progress Bar

When the player travels between cities, show a dedicated travel screen.

| Item | Value |
|--------|--------|
| Departure | 3 May 1685 |
| Arrival | 10 May 1685 |
| Duration | 7 days |

A short animation advances time:

```text
☀ Day 1
🌙 Night 1
☀ Day 2
🌙 Night 2
☀ Day 3
...
🏰 Arrival
```

### Random Travel Events

- Bandits attack the caravan
- A wagon wheel breaks
- A storm delays the journey
- A monastery offers shelter
- Another merchant caravan joins
- Disease forces a detour

---

# Option 2: Travel as Encounter Cards

The map contains only major cities.

Every route has:

- Distance
- Travel time
- Danger level

| Route | Time | Danger |
|---------|---------|---------|
| Amsterdam → Cologne | 4 days | Low |
| Cologne → Frankfurt | 3 days | Medium |
| Frankfurt → Vienna | 8 days | High |

During travel, the game draws 0–3 encounter cards.

---

# Option 3: Strategic Time System

Maintain a global calendar.

```text
15 March 1684
```

Every player action consumes time.

| Action | Time Cost |
|----------|----------|
| Travel to nearby city | 2–3 days |
| Travel across region | 1–2 weeks |
| Buy goods | 1 hour |
| Attend trade fair | 1 day |
| Repair ship or wagon | 3 days |

### Why this works

Time becomes a resource.

- Seasonal prices
- Trade fairs
- Contract deadlines
- Weather
- Harvest seasons

---

# Option 4: Seasonal Travel

- 🌱 Spring
- ☀ Summer
- 🍂 Autumn
- ❄ Winter

| Route | Summer | Winter |
|---------|---------|---------|
| Frankfurt → Leipzig | 5 days | 8 days |
| Venice → Amsterdam | 14 days | 25 days |

---

# Lightweight Day/Night Effect

- Sunrise on departure
- Multiple day/night transitions during travel
- Sunset upon arrival
- Calendar advances automatically

---

# Recommended Combination

- Major cities only
- Global calendar
- Travel measured in days or weeks
- Random travel events
- Animated day/night progression
- Seasonal modifiers for travel speed and risk

This creates a strong feeling of distance, danger, and historical travel times without requiring hundreds of villages or detailed daily simulation.


If I were building a Baroque-era trading game inspired by Mount & Blade, I would adopt the following principles.

## World Map

- The player moves freely in real time across the world map.
- Time always advances, even when the player is standing still.
- A continuous day/night cycle affects visibility and travel.
- Caravans, merchants, patrols, and raiders move independently of the player.
- The world should feel alive and continue without player interaction.

## Trading

- Every city has its own supply and demand.
- Cities produce and consume different goods.
- Prices change over time based on local conditions.
- Trade fairs occur on specific dates.
- Missing a trade fair can significantly affect profits.
- Time is therefore a strategic resource.

## Danger

- Raiders patrol important trade routes.
- Raiders can spot and pursue caravans.
- Military patrols make some roads safer than others.
- Remote routes may offer higher profits but involve greater risk.
- Weather, war, and bandit activity can change route safety dynamically.

## Travel Speed

The speed of a caravan depends on multiple factors:

- Number of wagons
- Cargo weight
- Horse quality
- Road quality
- Terrain
- Weather conditions
- Escort size

This creates meaningful trade-offs:

### Fast Caravan

- Low cargo capacity
- Lower operating costs
- Easier to evade raiders
- Reaches markets sooner

### Large Caravan

- High cargo capacity
- Higher profits per trip
- Slower movement
- More vulnerable to attacks

## Time Scale

Use a continuous world clock.

Example:

```text
1 real second = 10 game minutes
```

Allow the player to accelerate time:

```text
1x
4x
16x
64x
```

This keeps long journeys enjoyable while preserving the feeling that travel takes days or weeks.

## The Core Idea

Movement itself should create gameplay.

Travel should generate:

- Chases
- Escapes
- Trade opportunities
- Encounters with merchants
- Patrol inspections
- Treasure discoveries
- Weather events
- Bandit ambushes

The player's decisions while travelling should be as important as the buying and selling of goods.

## Desired Player Experience

The player should regularly face decisions like:

> "Do I spend 10 days travelling to Venice for a potentially huge profit, or stay nearby and make smaller but safer trades?"

When distance, danger, and time all matter, travel becomes an important and enjoyable part of the game rather than merely moving from one city to another.