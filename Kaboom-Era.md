# Environment changes

- After successfully training an agent on flat ground with static positions, the natural next step is for the agent to learn any position on flat ground.
- We could have simply teleported the tanks randomly, but we decided to make it more interesting.
- Projectiles now generate an explosion, giving damage and *knockback* depending on how close to the epicenter the tank is.
- This essentially means that our agents will naturally learn many positions once they start hitting each other, since they will be knocked around by the explosion.
- To prevent the tanks from getting blown off of the arena, the bounds are now solid and any projectiles hitting the bounds will not explode.

![image](https://github.com/widdrr/Tocket-Panks/assets/57840702/546e64e1-b4c0-444f-89c5-7b4bc45861d8)

# Reward function

- Since it's now easier for the agent to at least hit the target with the explosion, we decided to simplify our reward function
- We ditched the distance-based reward in favor of a simpler model: 
  - **-1** if the tank hits itself with the explosion
  - **-1** if the tank shoots out of bounds
  - **1** if the tank hits the opponent
  - **0** otherwise
- Rewards are now more sparse, but this will be made up by sheer experience quantity; it will also encourage the agent to hit the target, instead of simply shooting closer.

# Training

- We are still duplicating the arenas, but it's now more useful
  - The agent can collect experiences in different positions and ensures the replay buffer contains more variety.
  - It speeds up training as most of the time is spent waiting for shots to travel and tanks to finish falling, so while this happens, other arenas can continue to generate experiences.

# Models and Results
## PPO
- We first tried to train the exact same agent parameters as before on this new environment.
- The agent was trained on 6 arenas.

### Configuration
- Same as previous PPO

### Results:
- It performed surprisingly well, as seen in the chart below
- Our learning rate was probably too high, thus causing the **policy collapse** phenomenon observed
- The agent itself learned to shoot low and powerful and always preferred to undershoot rather than overshoot, in fear of receiving the -1 out of bounds penalty.
- It performs very well at long to medium range, but fails at close range; This is due to how little opportunities for training at close range it had;

![image](https://github.com/widdrr/Tocket-Panks/assets/57840702/c863c85b-c8ef-43c9-b9d7-801b16514a31)
![image](https://github.com/widdrr/Tocket-Panks/assets/57840702/28484d34-1616-46a8-9951-975d05b89a42)

## DQN
- We attempted to train a DQN agent as well.
- The implementation was an example provided by the mlagents framework that we modified to support our environment, but it still had problems.
- Specifically, we couldn't save this model as a .onnx, thus we only have the stats and observed behavior when training.
- The agent was only trained on 1 arena, due implementation limitations.
- There was also another bug which limited the amount of exploration the agent did.

### Configuration:
```yaml
hyperparameters:
  learning_rate: 0.003
  learning_rate_schedule: constant
  batch_size: 64
  buffer_size: 1000000
  buffer_init_steps: 0
  gamma: 0.99
  exploration_schedule: linear
  exploration_initial_eps: 0.8
  exploration_final_eps: 0.05
  target_update_interval: 10000
  tau: 0.005
  steps_per_update: 10.0
  save_replay_buffer: false
  reward_signal_steps_per_update: 10.0
network_settings:
  normalize: false
  hidden_units: 20
  num_layers: 2
  vis_encode_type: simple
  memory: null
  goal_conditioning_type: hyper
  deterministic: false
reward_signals:
  extrinsic:
    gamma: 0.99
    strength: 1.0
    network_settings:
      normalize: false
      hidden_units: 128
      num_layers: 2
      vis_encode_type: simple
      memory: null
      goal_conditioning_type: hyper
      deterministic: false
```

### Results:
- It quickly reached a pretty high plateau. 
- After that the reward varied a fair bit, but it never collapsed; it later became much more stable too.
- The agent had most of the same quirks as the other: shooting low and powerful, and unexperienced at close range

![image](https://github.com/widdrr/Tocket-Panks/assets/57840702/2ea964d2-1f91-4f49-8bf3-c796fd4a847b)
![image](https://github.com/widdrr/Tocket-Panks/assets/57840702/841c97d6-ad6c-4cbd-b8f1-957ce9335b66)

## Comparison
- Both PPO and DQN reach a good level of proficiency
- DQN learns quickly at first but slows down and takes longer to stabilize
- PPO suffers from policy collapse while the DQN seemed fine
- It's a shame we couldn't get the DQN to save and have the models play against each other.

![image](https://github.com/widdrr/Tocket-Panks/assets/57840702/fb7f6783-1c99-41b5-86a7-2735e0a64fef)