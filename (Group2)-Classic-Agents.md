# Group 2 Classic Agents:

## Important NEW Notes (4/20) for UI/Worlds groups to take note of 

`WorldBase::Interaction()` is meant to be called when the player does an interaction like "left click" or "E" - interaction function which is overloaded on agents will be called and "something" will happen such as if it is an enemy then damage is immediately dealt to the enemy. 
If it is a farming agent or another agent then ... **This has yet to be fully worked out since we are waiting for the UI groups to tell us what they need here to open menus or other screens** 
- If you know how you want to receive this then we will immediately work on a PR for it to send you what you need based on the interaction

For the opposite direction (enemy damages player): This is decided within our decision tree where the action will resolve as "stand still and immediately call damage action against player". 

This is our damage pipeline with both asking `DamageCalculator::Calculate` for the damage and calling through `AgentBase::TakeDamage()`




## Player Character (`PlayerAgent`)

### Design Decisions:

The main player character got moved into WorldBase and is stored in the agent\_set with a unique pointer and with direct
access by a pointer in that class. This player is going to store all the important features directly as an abstraction
from the world class.

This is opposed to putting the player character in the agent\_set and having it as a AgentBase\* which means it can't
have all the special features that a PlayerAgent should be able to be owned and instead that would be owned by the world
which is not ideal.

### Important Details:

In this we had to modify some functions (creating another AddAgent overload) and NOTE:

You need to run

```bash
auto* player = GetPlayer();
ExampleWorld::ConfigAgent(*player); 
```

if you want the configs of the world to apply to the player.


## Inventory (`Inventory`):

### Design Decisions:

I changed things up slightly. So pay attention

First as design decision, I could either store a list of items in each inventory slot to account for stack and the size of the list 
is the amount of items in the slot OR just save (item, quantity) in each slot. I chose the latter for speed and cleanliness. Hence:

1. There are two different types of items in the game: Unique items, non-unique items
    1. Unique Items: Items that should only have a stack size of 1 and having the same name != same item
   2. non-unique: Items where ID is essentially the name of the item or can be defined by a universal string across items
   Ex. Rock → All rocks should stack. Id on creation doesn't matter
2. Hotbar slots are numbered first (Assume Hotbar-size = 10, backpack=20): hotbar index = 0,...,9 and backpack (starting at **top left of backpack**)
is 10,...,29
2. Inventory Insertion and Deletion follow backpack first so priority order is 10,...,29,0,1,...,9
3. you can modify the size of the backpack from what it is with the static constexpr variables but it will probably break some tests
so let me know once we reach some decision and I can update it
4. Adding **unique items can ONLY BE DONE 1 at a time**, putting AddItem(unique_item, 4) will hit an assert and stop. There is 1 ID defined 
for the item you passed in the other duplicates don't have ids. 
5. Passing in **non-unique items** can have ANY quantity and it will return the amount leftover (that wasn't added to the inventory) with 0 == everything was added
6. Remove works similarly returning the amount underflowed (the amount remaining to be removed. The amount removed is quantity passed in - returned value)
7. You can print the inventory to see how this all works. SwapSlots changes two slots in the inventory by index. 

See test file for usages and examples on using it. 
```bash
Inventory inv;
CHECK(inv.GetHandSlotIndex() == 0);
CHECK(inv.GetHand() == nullptr);
inv.AddItem(std::make_unique<MockTestItem>(0, "TestItem"), 3);
inv.SwapSlots(0, 10);
CHECK(inv.GetHandSlotIndex() == 0);
CHECK(inv.GetHand()->GetName() == "TestItem");
```




## Example World

### Explanation:

Generic simple box that allows interactions with a NPC while being chased by an enemy. It just demonstrates that
some of the groundwork is laid so NPC interactions and emeny combat can occur. 

### Pressing Concerns:

(what were some issues that need to be solved to bring this all to a bigger scale?)

## Agent Creation

### Design Decisions:

Instead of making a ton of small classes designing each of the agents (which can still be done), we decided to make 
it possible to just build them out of components in a Factory construction -- Go to the header and find your agent then 
transfer to the cpp to modify and see everything. It has its pros and cons but is nice as of now

### Use:
Creation use hasn't changed much. Either
```bash
AddAgent<AgentName>("string name");
AddAgent(std::make_unique<AgentName>(params));
// Full Example:
auto &farmer = AddAgent<FarmingAgent>("Farmer");
auto &enemy = AddAgent(std::make_unique<Enemy>(GetNextAgentId(), "Enemy", *this));
```

Pathing (WorldPath / PathGenerator)

Design Decisions:

Pathing support is kept separate from the agent classes so movement logic can be reused across different agent types and world interactions without hardcoding path behavior into Enemy, PlayerAgent, or NPC classes.

WorldPath acts as the main abstraction for storing and working with a path through the world, while PathGenerator is responsible for building those paths from world data. This separation keeps path representation and path construction as different responsibilities.

Important Details:

WorldPath is meant to represent a path cleanly and predictably so callers can inspect, follow, and validate movement routes without needing to know how the route was originally generated.

PathGenerator is used to create valid paths based on the world layout and movement rules rather than having each agent build paths on its own.

This allows movement-related code to stay more modular:
Agents decide what they want to do
PathGenerator determines how to get there
WorldPath stores the result

Keeping path logic outside of the agent classes also makes testing easier and avoids duplicating movement code across multiple agent types.

Pressing Concerns:

Pathing and movement rules may need to scale as the project grows.

Things that may require future improvement include:

Different movement rules for different agent types
More advanced obstacle handling
Path recalculation when the world changes dynamically
Clearer integration between behavior-tree decisions and movement/path execution

## Types of Agents
## Combat Stats (`CombatStats`)

### Design Decisions:
Combat numbers are kept separate from `AgentBase` HP so the world can tune attack/defense without modifying every agent type. This is currently a minimal struct used alongside the damage helper.

### Important Details:
- Fields: `attack` and `defense` (default values: `10.0` and `2.0`)
- HP, max HP, `TakeDamage`, and death logic remain on `AgentBase`
- `CombatStats` does **not** replace health-related functionality


## Damage (`DamageCalculator`)

### Design Decisions:
Damage is implemented as a single static function so that all callers (world logic, tests, future UI) use a consistent formula.

### Important Details:
- `DamageCalculator::Calculate(attacker, defender)` returns:
  ```
  max(1.0, attacker.attack - defender.defense)
  ```
- In `DemoSimpleWorldG2`, combat stats are stored on the world:
  - `mPlayerCombat`
  - `mEnemyCombat`
- These stats are passed into `Calculate` during combat resolution rather than being stored on `Enemy` or `PlayerAgent`


## Example World (`DemoSimpleWorldG2`)

### Explanation:
A simple sandbox world that allows interaction with an NPC while being chased by an enemy. It demonstrates that the groundwork is in place for both NPC interactions and enemy combat.

The concrete implementation is `DemoSimpleWorldG2` (there is no separate `ExampleWorld` class).

### Pressing Concerns:
- **Combat data location:**  
  Attack/defense live on the world (`mPlayerCombat` / `mEnemyCombat`), not agents. Scaling per weapon or per enemy will require redesign.

- **Interaction lumping:**  
  A single interaction pass handles:
  - Trading
  - Player–enemy combat
  - Special cases  
  A larger system should separate phases (targeting, states, turn order).

- **I/O limitations:**  
  Uses text prompts and `std::cin`, which is fine for demos but unsuitable for real-time or networked systems.

- **Enemy AI:**  
  Currently uses one behavior tree (`CreateEnemyFollowPlayerTree`). Larger systems will require:
  - Multiple trees
  - Blackboard contracts
  - More advanced AI layers

- **Range / line-of-sight:**  
  - `Enemy::GetAttackRange()` exists  
  - `AgentFactory::IsInRange` exists  
  - Demo currently uses adjacency-based melee rules


// Full example:
auto &farmer = AddAgent<FarmingAgent>("Farmer");
auto &enemy = AddAgent(std::make_unique<Enemy>(GetNextAgentId(), "Enemy", *this));



## NPCs (`FarmingAgent` / `MerchantAgent`)

### Design Decisions:
Friendly NPCs are implemented as agents with trading behavior.  
`FarmingAgent` derives from `MerchantAgent`.

Interactions are **not automatic**—the player must explicitly use an interact action within range.

### Important Details:
- **Interaction Range:**  
  In `DemoSimpleWorldG2`, agents are interactable when Chebyshev distance ≤ 1  
  (8-directional adjacency, same as combat range in the demo)

- **Enemy Restrictions:**  
  Enemies are explicitly prevented from trading with the farmer



## Trading System (`TradingSystem`)

### Design Decisions:

Trading is implemented as a **separate system** rather than being embedded directly inside `MerchantAgent` or `Inventory`.

This keeps responsibilities clearly separated:
- `MerchantAgent` → defines what a merchant is and when interaction is allowed  
- `Inventory` → handles item storage and stack logic  
- `TradingSystem` → handles trade validation and execution (buy/sell, gold transfer, stock updates)

This design allows trading logic to:
- be reused across different NPC types  
- remain consistent across all trading interactions  
- evolve independently from inventory or agent implementations  

### Important Details:

- **Trade Directions:**
  - **Buy:** Player purchases from merchant  
  - **Sell:** Player sells items to merchant  

- **Trade Trigger:**
  - Trading is triggered through the `INTERACT` action when the player is within interaction range of a merchant  
  - The world determines the interaction target and routes execution to the `TradingSystem`  

- **Merchant Inventory Model:**
  - Merchants support:
    - **Unlimited stock items** (infinite supply)
    - **Limited stock items** (tracked quantity)
  - If a player sells an item:
    - If the merchant already sells it → increase stock  
    - If not → create a new **limited offer**  

- **Offer Representation:**
  - Merchants internally represent items as trade offers containing:
    - item identifier (string)
    - price
    - quantity (for limited stock)
    - type (limited vs unlimited)

- **Gold Handling:**
  - Gold is stored directly on agents (`PlayerAgent`, `MerchantAgent`)
  - Gold is **not part of `Inventory`**
  - Trades:
    - validate available gold
    - transfer gold between agents

- **Inventory Integration:**
  - Uses `Inventory::AddItem` and `RemoveItem`
  - Supports:
    - stackable (non-unique) items  
    - unique items (must be quantity = 1)

- **Execution Guarantees:**
  - Trades are **atomic**:
    - if validation fails, no inventory or gold changes occur

- **Error Handling:**
  - Trades may fail due to:
    - insufficient gold
    - insufficient merchant stock
    - missing item
    - inventory capacity issues


### Example Usage:

```cpp
// Player buys item from merchant
TradingSystem::Buy(player, merchant, "HealthPotion", 2);

// Player sells item to merchant
TradingSystem::Sell(player, merchant, "LootItem", 1);
```


## Enemies (`Enemy`)

### Design Decisions:
`Enemy` derives from `AgentBase` and is controlled via a behavior tree.

- `SelectAction` ticks the behavior tree
- The chosen action is read from the blackboard (`selected_action`)
- AI logic (chase, patrol, etc.) is defined in `AgentFactory`, not hardcoded in `Enemy`

### Important Details:
- **Follow-player demo:**  
  `CreateEnemyFollowPlayerTree`:
  - Moves one cardinal step toward the player
  - Selects `interact` when adjacent (checked via `IsAdjacentForCombat`)

- **Combat Flow:**  
  - Interaction next to an enemy triggers combat
  - Uses `DamageCalculator`
  - Includes retaliation depending on the initiator



## General Overview / TLDR;



