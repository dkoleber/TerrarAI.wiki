# It's not me, it's you (, Terraria)

## Preface

One key feature that most RL environments require is the ability to simulate the environment at faster than real time. Depending on the complexity of the task, more or less time might be necessary to train an agent. 

For example, AlphaStar trained each of its 600+ agents for 200+ years of SC2 each. Based on the average game length of SC2, around 12 minutes, this equates to about 8.7 million games played per agent. Each agent played multiple games concurrently.

Another example is from an environment used to test [emergent tool use by OpenAI](https://openai.com/blog/emergent-tool-use/). In this case, the time to train was significantly less but still reached hundreds of millions of games during training.

## How does this factor into TerrarAI?

Let's answer that with a string of questions and answers.

### It's important that we can accelerate the Terraria environment. What options do we have?

Two options. Accelerating the game, and/or training on multiple instances of the game concurrently.

### How do we accelerate the game?

The game is set to run at 60 ticks per second to line up with 60hz visual output. Cheat Engine's speedhack can accelerate the game to over 100x, but Terraria will only render up to 60 frames per second so the agent will be missing valuable data.

### If we'd be missing frames during acceleration, is there a way to get input for the agent in a form besides visual? 

Not really. It's theoretically possible to encode the local game environment, but not only is this costly, but there's not a great way to pass that encoding to an agent. Either the agent is spun up when Terraria starts, or we need a way to pass it out of Terraria. While there might be other ways to do it, the easiest way is through a server. Even if we assumed the highest throughput method (likely UDP sockets), it still might be too slow. 

Let's assume that we 1) found an efficient way to encode environment state and 2) found an efficient way to pass that state out of Terraria and to an agent. Single instance training will still not be enough to sufficiently train an agent in any reasonable amount of time. We need concurrecy.

### How can we make Terraria concurrent?

Multiple instances of Terraria can be run at a time, and the TerrarAI mod auto-resolves the necessary port for the state server so multiple TerrarAI instances don't overlap. However, Terraria has some issues when run concurrently. In single player mode, Terraria pauses the game when the process isn't in the foreground. 

### Is there a way to make Terraria not pause when in the background?

Yes. Run the game as a multiplayer server. However, multiple Terraria multiplayer servers can't be run on the same host, meaning multiple Terraria instances can't run on different worlds.

### Is there a way to run multiple Terraria servers?

Yes. Run them in virtual/containerized environments. Now we can point each Terraria instance on the host to the servers running in virtual envs. However, we've run into our next problem: Terraria stops executing simulated keyboard/mouse inputs when the game is running in the background. That means we can't provide input to each instance simultaneously.

### Is there a way to provide input to each Terraria instance simultaneously?

Yes, there are two ways. 
Option 1) Run the Terraria instances in the virtual envs, and create a server to receive input commands from the agent on the host and execute them in the venv. 
Option 2) Create a server within Terraria to receive input commands and execute them within the game, rather than having to simulate the inputs.

Both options require a server which is yet another potential narrowing of the pipeline. 

### Does this mean there's a workable solution?

Yes, if the following conditions are met:
* There is an efficient way to speed up the game speed without sacrificing too much agent input data (which means there's a limit to the acceleration factor around 10)
* There is an efficient way to encode the environment from a game which has tens of attributes per object in the environment (seems unlikely)
* There is a way to virtualize multiple instances of Terraria and their respective servers (possible, but requires increased compute power)
* There is an efficient way to send input to the Terraria instances.

It is unlikely that the amount of work required to jump through those hoops to enable sufficient training requirements will be worth the results of being able to train an RL agent in this environment.