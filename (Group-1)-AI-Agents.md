# AI Agents
The Module demonstrates different AI behaviors (chasing, exploring, planning) interacting in a shared grid-based world simulation (generative world). 

**Planned**

An agent that takes action in the interactive world and makes decision to increase its generative world survivability.

## Player Agents
These are agents represented as the player that navigate the world and try to reach the goal of each dungeon. Whether through killing enemies or puzzle solving.

### LearningExplorerAgent
Implements an exploration-focused agent that uses memory and BFS to move toward less-visited or unvisited cells, prioritizing map coverage. It is designed to explore the map efficiently instead of chasing someone. It also given the same four movement actions as the enemy agent.

It keeps an internal state of:
* The number of times each grid cell has been visited
* It stores the last selected action
* It remembers the previous position
* The `has_prev_position`: used to prevent oscillating back and forth, but if cornered it will have to go back to previous cell 
* The `first_turn` currently just marks whether the first update happened

Every turn it gets to select an action itself:
* Runs a BFS search to find the nearest unvisited reachable cell
* Scores each move using several heuristics (informed guesses)
* Picks the highest-scoring action
* Stores the current position as `prev_position`
* Stores the chosen action as `last_action`
* Updates its memory of the current cell by increasing that cell’s visit count

Its scoring logic combines multiple ideas:
* Invalid move / wall -> massive penalty  
* Collision with another agent -> massive penalty  
* Being too close to another agent -> moderate penalty  
* Moving into an unvisited cell -> strong reward  
* Revisiting cells -> penalty proportional to how often it has already been there  
* Moving toward the BFS target -> extra bonus  
* Going back to the previous cell -> anti-oscillation penalty

#### **Concerns**
Despite the name LearningExplorerAgent, the current implementation does not actually learn from success/failure over time in a reinforcement-learning sense. 

We have defined these learning functions but currently no true AI functionality: 
* `GetActionSuccessCount(...)`  
* `GetActionFailureCount(...)`  

both currently return 0. 

So at the moment, the “learning” part is mainly: 
* Remembering which cells were visited  
* Using that memory to prefer unexplored areas  
* Avoiding getting stuck in small back-and-forth loops

### TrailblazerAgent
A goal-oriented (GOAP-style) agent that plans actions like healing, collecting items, attacking enemies, or exploring based on current needs.

## Enemy Agents
Agents represented as enemies. Their goal is to chase and eliminate the player agent as efficiently as possible

**note -- health of an agent is a double. UI will truncate** 

### EnemyAgent
This agent is a basic pursuit agent. For now, It only has the basic instructions the world provides: "up", "down", "left", and "right". The `Initialize()` just checks that those actions exist.  

It moves based on a score:
* It will avoid moving out of bounds or into a wall. We will enforce this by giving the agent a huge negative score.
* It gets the list of known agents from the world, finds the first other agent, and treats that one as the “player.”
* It computes the Manhattan distance (shortest distance from agent to goal) from the next position to that player.
* The closer the move gets to the player, the better the score.
* It picks the action with the highest score.
* For each possible move, it predicts the next position. 

#### **Concerns**
So as of right now, it does not do true pathfinding like BFS or A*(combo of heuristic path finding and BFS). In a sense it is a greedy chaser – It will always pick the best closest option without weighing future consequences.
* It only scores the immediate next step
* It avoids walls directly in front of it
* It does not reason about long detours around obstacles


### SmartEnemyAgent
A more advanced enemy that combines pathfinding, line-of-sight checks, attacking, and exploration, making decisions based on the situation.

## Example World
### AIWorld
This module defines an example game environment where all agents interact. It is the central controller of the simulation, coordinating all interactions between agents, enemies, and items while enforcing the rules of the game.

## Main Module
### Group1_main.cpp
Sets up and runs the simulation world. It creates the environment (AIWorld), spawns different agents, assigns their positions/symbols, and starts execution.