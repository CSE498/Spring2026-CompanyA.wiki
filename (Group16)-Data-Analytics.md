# Group 16 Data Analytics
The Data Analytics module provides insight into the game by collecting and visualizing different data points, as well as keeping track of agent actions.
## AnalyticsManager
Purpose: 
The purpose of the AnalyticsManager class is to centralize the collection and storage of analytics data for the module. It provides a place where game events and data can be logged, accessed, and later passed to other classes such as the StatsTracker class for summary generation and to be displayed.

Responsibilities:
The AnalyticsManager class is responsible for storing and managing the logs used in the game
It currently stores multiple DataLogs used to track numerical data over a span of time and an ActionLog to track player specific Actions
The class currently stores a health, damage dealt, and enemies tracked logs for keeping track of numeric data, but can be switched based on what's most useful to the game
The class also stores an ActionLog for player specific actions.

Functionality:
When an Analytics Manager object is created, it initializes with empty logs
The class provides functions for logging events when they occur in the game:
LogHealth, LogDamageDealt, LogEnemiesTracked, and LogAction

The class also provides getter functions for each log so data can be shared with other module components. For example, the Statstracker class uses these functions to compute summary statistics, and the HeatMap uses the Actionlog to analyze player movement.

The class also provides reset functions to clear all or specific data or action logs

Other Notes:
The class keep analytics stored centralized making it easier to know where the data should be sent
The current DataLogs are flexible and can be replaced or added to based on the needs of the game 



## StatsTracker

## HeatMap
Purpose:  
The purpose of the HeatMap class is to visualize player movement by dividing the world into a grid and counting how often valid movement positions occur in each section. This helps show where an agent or player spends the most time during gameplay.

Responsibilities:  
The HeatMap class is responsible for parsing movement data from an ActionLog and organizing it into a 2D grid structure.  
It tracks valid movement locations and counts how many times each grid cell is visited.  
It also keeps track of invalid locations that fall outside the map boundaries.

Functionality:  
When a HeatMap object is created, it takes in an ActionLog, an ideal heatmap size, and the total map size.  
The constructor validates the provided dimensions and computes the size that each heatmap cell represents in world space.  

The class provides a FillGrid function that processes stored movement locations and places them into the correct grid cell based on their coordinates.  
If a location falls outside of the valid map range, it is not counted in the grid and is instead stored in a separate invalid locations vector.  

The OutPutHeatMap function prints the heatmap in a text-based format and returns the grid values as a 2D vector.  
The LogLocations function allows additional ActionLog data to be added later so that new movement data can be processed.  
The GetInvalidInputs function returns any coordinates that were found to be outside the configured map bounds.

Other Notes:  
The HeatMap currently uses only actions with the type `"move"` when building location data.  
Locations are processed into the grid once, which prevents them from being counted multiple times on future updates.  
This class is useful for identifying common travel paths, frequently visited areas, and movement trends in the game.



## ReplayDriver
Purpose:  
The purpose of the ReplayDriver class is to replay recorded player or agent actions from an ActionLog so that past gameplay can be viewed again in sequence. It allows game actions to be reconstructed for visualization, debugging, or analysis.

Responsibilities:  
The ReplayDriver class is responsible for reading stored actions from an ActionLog and replaying them in the MazeWorld environment.  
It controls the pace of the replay using a configurable delay value.  
It also provides functionality for replaying actions over specific time ranges or replaying the full recorded game.

Functionality:  
When a ReplayDriver object is created, it is given a shared pointer to an ActionLog and an optional delay value in milliseconds.  
The class stores this ActionLog and uses it as the source of replay data.  

The ReplayAction helper function is used internally to replay a single action by converting stored movement data into the correct simulated input for the agent in the MazeWorld.  
The ReplayByTimeRange function replays only the actions whose timestamps fall within a selected start and end time.  
The ReplayFullGame function replays the entire ActionLog from beginning to end.

The class also provides a SetActionLog function so the stored ActionLog can be replaced if a different replay source is needed.

Other Notes:  
ReplayDriver is useful for debugging gameplay behavior, reviewing agent decisions, and visually demonstrating how a game session progressed.  
The delay value can be adjusted to make the replay faster or slower depending on testing or presentation needs.  
This class works closely with the ActionLog since it depends on stored action history to recreate gameplay events.