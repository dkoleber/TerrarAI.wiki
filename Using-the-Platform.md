## First a word on setting up your environment prior to training or testing...

The TerrarAI mod requires admin privileges to correctly host its game state server, so you'll need to run the tModLoader Terraria.exe executable with admin rights.

## Writing your Agent

Your agent must extend the `Agent` class in `python/Agent.py`. You must also create an agent factory which produces your agent. This factory must extend the `AgentFactory` class in `python/Agent.py`.

## Writing your Training Loop

Much of how you handle training is up to your discretion, but here are some core pieces that you'll need. An example is provided below.

### `class ActionManager` from `python/Action.py`

The ActionManager provides the interface for the action set that is available to your agent.

### `class StateListener` from `python/State.py`

The StateListener provides the interface to retrieve game state information from the game.

### `class WorldConfigurer` from `python/WorldConfiguration.py`

The WorldConfigurer provides an interface to enter and exit a world by player and world name, as well as methods to configure the game state.

## Example Usage

Here is an example training driver class which utilizes the key components from the TerrarAI Python library. This would be used in conjunction with an Agent and AgentFactory that you define.

```
class TrainingDriver:
    def __init__(self, agent_factory:AgentFactory):
        self.manager = ActionManager()
        self.listener = StateListener()
        self.world_configurer = WorldConfigurer()
        self.agent = agent_factory.get_agent(self.manager.get_action_space_definition())
        self.num_training_steps = 1000
        self.num_training_epochs = 1000
        self.target_world = 'Test_world_1'
        self.target_player = 'Test_player_1'

    def train_epoch(self):
        player_config_dict = {
            'life': 100,
            'maxLife':200
        }
        player_config_init = PlayerState(player_config_dict)

        for step in range(self.num_training_steps):
            self.world_configurer.enter_world(self.target_world, self.target_player)
            self.world_configurer.configure_player(player_config_init)

            game_state_init = self.listener.get_state()
            game_state = self.listener.get_state()
            while True: # Training loop
                agent_input = self.manager.get_screen()
                agent_output = self.agent.get_action(agent_input)
                self.manager.execute_actions(agent_output)
                game_state = self.listener.get_state()
                if (game_state.time_state.ticks - game_state_init.time_state.ticks) > 1000: # Training step termination condition
                    break
            self.world_configurer.exit_world()

            success = game_state.player_state.life > 100
            reward = 1 if success else -1
            self.agent.apply_reward(reward)

    def train(self):
        self.listener.unsubscribe_from_all()
        self.listener.subscribe_to_player_state()
        for epoch in range(self.num_training_epochs):
            self.train_epoch()


factory = your_agent_factory
trainer = TrainingDriver(factory)
trainer.train()
```


## Training your Agent

To train your agent quickly, it's crucial that you have the option to train at faster than real time.
To do this, use Cheat Engine to attach to the Terraria process once you're ready to start training, and use Cheat Engine's Speedhack feature to accelerate the Terraria engine speed. Terraria will skip frames it's unable to render in time, so choose your acceleration according to the granularity that you want to train your agent with. Note that Terraria is designed to run its engine at 60 ticks per second to cater to 60fps.
