# AI Agents

This module demonstrates several AI behaviors interacting in a shared grid-based world simulation. The current agents cover different styles of decision-making, including greedy pursuit, exploration with memory, goal-oriented planning, and more advanced enemy pursuit using pathfinding and line-of-sight logic.

The agents are designed to run inside the group’s example world, `AIWorld`, which provides the shared grid, agent state, enemy/item queries, and interaction rules. Some agents depend directly on `AIWorld` APIs for their full behavior, especially item- and enemy-aware agents like `TrailblazerAgent` and `SmartEnemyAgent`. :contentReference[oaicite:4]{index=4} :contentReference[oaicite:5]{index=5}

## Player Agents

These are agents represented as the player that navigate the world and try to survive or progress through the dungeon. Depending on the implementation, they may focus on exploration, combat, or goal-driven behavior.

---

### `LearningExplorerAgent`

`LearningExplorerAgent` is an exploration-focused player agent that prioritizes covering the map rather than chasing enemies or interacting with loot. It uses memory of previously visited cells together with BFS guidance toward the nearest reachable unvisited cell. It only works with the four cardinal movement actions: `up`, `down`, `left`, and `right`. :contentReference[oaicite:6]{index=6} :contentReference[oaicite:7]{index=7}

#### Design Decisions

The main design goal of this agent is exploration efficiency. Rather than planning long-term combat or item strategies, it evaluates only movement actions and scores them according to heuristics that encourage discovering new parts of the map.

The agent stores lightweight internal memory instead of building a complex world model. It tracks:
- Visit counts for cells
- The last selected action
- The previous position
- Whether a previous position exists
- Whether the first turn has occurred

This allows it to avoid repeatedly bouncing between two cells while still remaining simple enough to reason about. :contentReference[oaicite:8]{index=8} :contentReference[oaicite:9]{index=9}

#### Important Details

Each turn, the agent:
- Updates memory by incrementing the visit count of its current cell
- Runs BFS to find the nearest reachable unvisited cell
- Scores each possible movement action
- Picks the action with the highest score
- Stores the current position as the previous position
- Stores the chosen action as `last_action` :contentReference[oaicite:10]{index=10} :contentReference[oaicite:11]{index=11}

Its action scoring combines several heuristics:
- Invalid moves and wall collisions receive a massive penalty
- Colliding with another agent receives a massive penalty
- Moving too close to another agent receives a moderate penalty
- Moving into an unvisited cell receives a strong reward
- Revisiting cells is penalized based on how often they were already visited
- The step that matches the BFS direction toward the nearest unvisited cell receives an extra reward
- Moving back to the previous position receives an anti-oscillation penalty :contentReference[oaicite:12]{index=12}

#### Concerns

Despite the name, this agent does not currently perform true learning in a reinforcement-learning sense. It remembers visited cells and uses that memory to guide future movement, but it does not update action policies from success or failure over time.

Two learning-related functions exist:
- `GetActionSuccessCount(...)`
- `GetActionFailureCount(...)`

At the moment, both return `0`, so they are placeholders rather than active learning components. :contentReference[oaicite:13]{index=13}

So in practice, the current “learning” consists of:
- Remembering which cells have been visited
- Using that information to prefer unexplored regions
- Avoiding simple back-and-forth loops

---

### `TrailblazerAgent`

`TrailblazerAgent` is a goal-oriented player agent that mixes planning, combat, item collection, healing, and exploration. It is the most decision-heavy player agent currently implemented and is intended to run specifically inside `AIWorld`, since it depends on world APIs for floor items, enemies, and agent state. :contentReference[oaicite:14]{index=14}

#### Design Decisions

This agent is built around a small GOAP-style planning system. Instead of choosing actions only from immediate heuristics, it builds a short plan based on world state predicates such as:
- Low health
- Whether healing is available
- Whether a weapon is owned
- Whether the agent is standing on a heal or weapon item
- Whether an enemy is adjacent
- Whether any enemies are still alive
- Whether heal or weapon items are visible in the world :contentReference[oaicite:15]{index=15}

The planner then tries to satisfy one of several implicit goals:
- Recover from low HP
- Acquire a weapon if one is visible and the agent does not already have one
- Eliminate living enemies
- Explore if no stronger goal is active :contentReference[oaicite:16]{index=16}

#### Important Details

The agent supports the following plan actions:
- Move to heal
- Pick up heal
- Use heal
- Move to weapon
- Pick up weapon
- Move to enemy
- Attack enemy
- Explore :contentReference[oaicite:17]{index=17}

Its behavior combines tactical reflexes with planning:
1. If an enemy is already adjacent, attack immediately
2. If the agent is standing on an item, pick it up immediately
3. Otherwise, update visit memory and build a plan
4. Execute the first step of the plan
5. Fall back to exploration if no better action is available :contentReference[oaicite:18]{index=18}

Movement behavior is split into several helpers:
- `NextMoveToward(...)` uses BFS to move toward a target item or location
- `ChaseEnemyMove(...)` uses BFS to move toward the best reachable tile that gets closer to an enemy
- `ExploreMove(...)` prefers less-visited cells and penalizes immediate backtracking :contentReference[oaicite:19]{index=19} :contentReference[oaicite:20]{index=20}

The planner itself is intentionally lightweight:
- World state is encoded as a bitmask of predicates
- Candidate actions are represented with preconditions and effects
- The planner searches over short action sequences up to a limited depth
- The first valid low-cost plan that satisfies the current goal is used :contentReference[oaicite:21]{index=21}

#### Concerns

This is a useful GOAP-style prototype, but it is still a simplified planner rather than a full general-purpose planning system.

Current limitations include:
- Plans are shallow and capped to short sequences
- The state representation is compact but narrow, so it only captures a limited set of tactical facts
- Goal selection is hardcoded rather than dynamically weighted
- It depends on `AIWorld`-specific APIs, so portability to other world types is limited
- It uses simple nearest-target logic for items and enemies, not richer threat or utility analysis :contentReference[oaicite:22]{index=22} :contentReference[oaicite:23]{index=23}

Still, it is currently the strongest example of planning-oriented player behavior in the module.

---

## Enemy Agents

Enemy agents are represented as hostile units whose purpose is to find and eliminate the player as efficiently as possible.

**Note:** health values are stored as doubles, and the UI may truncate them.

---

### `EnemyAgent`

`EnemyAgent` is the simplest enemy behavior in the module. It is a greedy pursuit agent that looks only one move ahead and chooses the cardinal move that best reduces Manhattan distance to another agent, which it treats as the player. It only requires the four movement actions: `up`, `down`, `left`, and `right`. :contentReference[oaicite:24]{index=24} :contentReference[oaicite:25]{index=25}

#### Design Decisions

The design here is intentionally minimal. The agent does not perform pathfinding or long-horizon planning. Instead, it:
- Predicts the next position for each possible move
- Rejects invalid or wall-colliding moves
- Finds the first other known agent and treats it as the player
- Scores each move by Manhattan distance to that player
- Chooses the move with the best score :contentReference[oaicite:26]{index=26} :contentReference[oaicite:27]{index=27}

This keeps the implementation very easy to understand and makes it a useful baseline enemy.

#### Important Details

Its scoring logic is straightforward:
- Out-of-bounds moves receive a massive negative score
- Moves into walls receive a massive negative score
- Smaller Manhattan distance to the player is better
- Since the score is `-distance`, the “best” move is the one that gets closest to the target in the next step :contentReference[oaicite:28]{index=28}

#### Concerns

This agent is best described as a greedy chaser. It does not perform true pathfinding such as BFS or A*.

Current limitations:
- It only evaluates the immediate next step
- It avoids walls directly in front of it, but does not reason about long detours
- It assumes the first other known agent is the player
- It has no attack, line-of-sight, or exploration-specific logic
- In more complicated maps, it may get stuck making locally good but globally poor decisions :contentReference[oaicite:29]{index=29}

---

### `SmartEnemyAgent`

`SmartEnemyAgent` is a more advanced enemy that combines immediate attacks, target acquisition, line-of-sight checks, BFS-based movement, attack-lane positioning, and fallback exploration. Compared with `EnemyAgent`, it is much better suited for navigating around obstacles and actively pursuing the player through the map. :contentReference[oaicite:30]{index=30}

#### Design Decisions

This agent is layered rather than purely greedy. Its decision order is:
1. Attack immediately if the player is adjacent
2. Hunt the target player
3. Explore when no stronger action is available :contentReference[oaicite:31]{index=31}

To support this, it keeps simple internal memory:
- Visit counts for cells
- A short deque of recent positions

This is mainly used for fallback exploration so the enemy does not repeatedly oscillate between the same two cells when not actively chasing. :contentReference[oaicite:32]{index=32} :contentReference[oaicite:33]{index=33}

#### Important Details

The agent identifies its target by selecting the nearest other positioned agent in the world. This currently assumes the player is simply another agent in the world, and a code comment notes that this may need revision when multiple agent types are present. :contentReference[oaicite:34]{index=34}

Its pursuit logic has several stages:

**Immediate attack**
- If the player is directly above, below, left, or right, it returns the corresponding directional attack action. :contentReference[oaicite:35]{index=35}

**Line-of-sight pursuit**
- If the player is in the same row or column and no walls block the path, the enemy moves directly along that line. :contentReference[oaicite:36]{index=36}

**Shortest attack-lane movement**
- If direct pursuit is not possible, the enemy evaluates the four tiles adjacent to the target
- It finds the best reachable attack tile using BFS distance
- It then takes the first BFS step toward that tile :contentReference[oaicite:37]{index=37}

**Exploration fallback**
- If no direct chase action is possible, it explores by preferring less-visited neighboring cells and penalizing immediate backtracking. :contentReference[oaicite:38]{index=38}

#### Concerns

This is significantly smarter than the basic `EnemyAgent`, but it still has some simplifying assumptions:
- It assumes the target player is just the nearest other agent
- Line of sight is only checked for same-row or same-column cases
- The “best attack lane” logic is focused on adjacency-based melee positioning
- There is no higher-level coordination between multiple enemies
- Exploration memory is simple and not tied to long-term strategy or learning :contentReference[oaicite:39]{index=39} :contentReference[oaicite:40]{index=40}

Even with those limitations, this agent is currently the most capable enemy implementation in the module.

---

## Example World

### `AIWorld`

`AIWorld` is the example environment where the agents interact. It acts as the central controller for the simulation and provides the game-specific queries and state that several agents depend on.

In particular, the uploaded agent implementations indicate that `AIWorld` is responsible for exposing:
- Floor item information
- Enemy information
- Agent combat/state information
- Position queries such as whether enemies or agents occupy specific tiles :contentReference[oaicite:41]{index=41} :contentReference[oaicite:42]{index=42}

This makes `AIWorld` more than just a passive grid. It is the world-specific API layer that enables richer agent behaviors such as planning, item collection, targeted attacks, and occupancy-aware pathfinding.

#### Concerns

Because some of the agents rely directly on `AIWorld` through `dynamic_cast`, they are not fully world-agnostic. If the project expands, it may be worth moving shared world-query interfaces upward so that more advanced agents do not depend so tightly on one concrete world type. :contentReference[oaicite:43]{index=43} :contentReference[oaicite:44]{index=44}

---

## Main Module

### `Group1_main.cpp`

This is the entry point that sets up and runs the simulation world. It is responsible for:
- Constructing the environment
- Spawning the agents
- Assigning positions and symbols
- Starting execution

It serves as the top-level integration point showing how `AIWorld` and the different agent classes work together in one simulation.

---

## General Notes / Current State

At the current stage of the project, the module demonstrates multiple styles of AI rather than one unified system:
- `EnemyAgent` shows simple greedy pursuit
- `LearningExplorerAgent` shows memory-guided exploration
- `TrailblazerAgent` shows GOAP-style planning with combat and loot
- `SmartEnemyAgent` shows layered pursuit with line-of-sight and pathfinding

This gives the module a good range of example behaviors, but several systems are still early-stage prototypes. The main areas for future improvement are:
- Stronger abstraction between world-specific APIs and agent logic
- More robust target selection when multiple agents exist
- Better long-term learning or adaptation for exploration agents
- Deeper planning and richer world-state modeling for goal-oriented agents
- More advanced enemy coordination and obstacle reasoning