# Group 16 Data Analytics
The Data Analytics module provides insight into the game by collecting and visualizing different data points, as well as keeping track of agent actions.
## AnalyticsManager
Purpose: 
The purpose of the AnalyticsManager class is to centralize the collection and storage of analytics data for the module. It provides a place where game events and data can be logged, accessed, and later passed to other classes such as the StatsTracker class for summary generation and to be displayed.

Responsibilities:
-The AnalyticsManager class is responsible for storing and managing the logs used in the game
-It currently stores multiple DataLogs used to track numerical data over a span of time and an ActionLog to track player specific Actions
-The class currently stores a health, damage dealt, and enemies tracked logs for keeping track of numeric data, but can be switched based on what's most useful to the game




## StatsTracker
## HeatMap