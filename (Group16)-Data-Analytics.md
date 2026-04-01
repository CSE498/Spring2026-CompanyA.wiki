# Group 16 Data Analytics
The Data Analytics module provides insight into the game by collecting and visualizing different data points, as well as keeping track of agent actions.
## AnalyticsManager
Purpose: 
The purpose of the AnalyticsManager class is to centralize the collection and storage of analytics data for the module. It provides a place where game events and data can be logged, accessed, and later passed to other classes such as the StatsTracker class for summary generation and to be displayed.

Responsibilities:
-The AnalyticsManager class is responsible for storing and managing the logs used in the game
-It currently stores multiple DataLogs used to track numerical data over a span of time and an ActionLog to track player specific Actions
-The class currently stores a health, damage dealt, and enemies tracked logs for keeping track of numeric data, but can be switched based on what's most useful to the game
-The class also stores an ActionLog for player specific actions.

Functionality:
-When an Analytics Manager object is created, it initializes with empty logs
-The class provides functions for logging events when they occur in the game:
-LogHealth, LogDamageDealt, LogEnemiesTracked, and LogAction
Example:

-The class also provides getter functions for each log so data can be shared with other module components. For example, the Statstracker class uses these functions to compute summary statistics, and the HeatMap uses the Actionlog to analyze player movement.

-The class also provides a reset function to clear all stored log data

Other Notes:
-The class keep analytics stored centralized making it easier to know where the data should be sent
-The current DataLogs are flexible and can be replaced or added to based on the needs of the game 



## StatsTracker
## HeatMap