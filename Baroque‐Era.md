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
