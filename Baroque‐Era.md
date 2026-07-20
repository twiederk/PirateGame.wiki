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
4
 
5
## World Map
6
 
7
- The player moves freely in real time across the world map.
8
- Time always advances, even when the player is standing still.
9
- A continuous day/night cycle affects visibility and travel.
10
- Caravans, merchants, patrols, and raiders move independently of the player.
11
- The world should feel alive and continue without player interaction.
12
 
13
## Trading
14
 
15
- Every city has its own supply and demand.
16
- Cities produce and consume different goods.
17
- Prices change over time based on local conditions.
18
- Trade fairs occur on specific dates.
19
- Missing a trade fair can significantly affect profits.
20
- Time is therefore a strategic resource.
21
 
22
## Danger
23
 
24
- Raiders patrol important trade routes.
25
- Raiders can spot and pursue caravans.
26
- Military patrols make some roads safer than others.
27
- Remote routes may offer higher profits but involve greater risk.
28
- Weather, war, and bandit activity can change route safety dynamically.
29
 
30
## Travel Speed
31
 
32
The speed of a caravan depends on multiple factors:
33
 
34
- Number of wagons
35
- Cargo weight
36
- Horse quality
37
- Road quality
38
- Terrain
39
- Weather conditions
40
- Escort size
41
 
42
This creates meaningful trade-offs:
43
 
44
### Fast Caravan
45
 
46
- Low cargo capacity
47
- Lower operating costs
48
- Easier to evade raiders
49
- Reaches markets sooner
50
 
51
### Large Caravan
52
 
53
- High cargo capacity
54
- Higher profits per trip
55
- Slower movement
56
- More vulnerable to attacks
57
 
58
## Time Scale
59
 
60
Use a continuous world clock.
61
 
62
Example:
63
 
64
```text
65
1 real second = 10 game minutes
66
```
67
 
68
Allow the player to accelerate time:
69
 
70
```text
71
1x
72
4x
73
16x
74
64x
75
```
76
 
77
This keeps long journeys enjoyable while preserving the feeling that travel takes days or weeks.
78
 
79
## The Core Idea
80
 
81
Movement itself should create gameplay.
82
 
83
Travel should generate:
84
 
85
- Chases
86
- Escapes
87
- Trade opportunities
88
- Encounters with merchants
89
- Patrol inspections
90
- Treasure discoveries
91
- Weather events
92
- Bandit ambushes
93
 
94
The player's decisions while travelling should be as important as the buying and selling of goods.
95
 
96
## Desired Player Experience
97
 
98
The player should regularly face decisions like:
99
 
100
> "Do I spend 10 days travelling to Venice for a potentially huge profit, or stay nearby and make smaller but safer trades?"
101
 
102
When distance, danger, and time all matter, travel becomes an important and enjoyable part of the game rather than merely moving from one city to another.