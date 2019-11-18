The following are the currently planned releases with their included features.

## 1.0.0

* Game state is available via the TerrarAI mod and is accessible via the `Listener` class
* Basic player configuration can be done through the `WorldConfigurer` class
* Entering and exiting worlds can be done programatically with the `WorldConfigurer` class

## 1.1.0

* Thorough API documentation
* Improvements to the way state is reported
    * Player buffs are reported
    * Unanchored and anchored slices are differentiated in the `GameState` class
* Improvements to game configuration
    * Additions to world configuration allow tiles to be set
    * Additions to NPC configuration allow per-instance health and status configuration, and overall spawning rules configuration
    * Addition of time-of-day configuration
    * Addition of event configuration
    * Additions to player configuration allow inventory and coordinate configuration
* Scenarios Suite and Scenario Creation Tool
    * Scenario Suite provides
        * Baseline 'Scenarios' which each define an initial game configuration, termination game state, success game state, and reward function. 
        * A library for determining rewards for non-trivial game state objectives
    * Scenario Creation Tool is a pyQt5 GUI for easily creating scenarios

## 1.2.0

* (Not Guaranteed) The TerrarAI mod is available as a published mod in tModLoader, removing the need to build the mod
* (Not Guaranteed) TerrarAI provides a built-in method for game acceleration, removing the need for Cheat Engine
* Scenarios Suite improvements
    * Scenarios Suite provides methods to dynamically generate scenarios given scenarios specifications
* (Not Guaranteed) Concurrent training support via Docker
    * Docker images are provided with necessary components to train on Terraria
    * The Agent interface facilitates concurrent training on multiple Docker instances