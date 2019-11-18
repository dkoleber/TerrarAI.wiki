TerrarAI has two components: a Terraria mod, and a Python interface.

## The TerrarAI mod

In order to configure or get Terraria game state information, we need a component to be attached to the Terraria engine.
This is done by leveraging tModLoader via a mod. The TerraAI mod hosts a WCF server which provides multiple endpoints for subscribing to specific game state information, configuring the game state, and entering or exiting worlds.

## The Python Interface

The Python interface of TerrarAI is the portion which a reinforcement learning developer is going to interface with. It provides interfaces to interact with the TerrarAI mod as well as a library to perform or receive game IO for or from an agent.