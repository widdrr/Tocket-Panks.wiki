# Environment changes
* To make the environment more interesting and more difficult for the agent to learn, we added variation in terrain height.
* We used Perlin Noise to generate a "realistic looking" terrain. 
* We also removed the upper bound of the map to allow the agents to shoot higher.
<img width="413" alt="image" src="https://github.com/widdrr/Tocket-Panks/assets/95495921/5c192f2f-2231-48c5-ac5a-4fec1a6a4660">

# Reward function
* Since most of the times the agents can't shoot straight to the enemy anymore due to terrain peaks between them, shooting at a higher angle is a better strategy
* Having the out of bounds area right behind the enemy tank makes the agent prefer undershooting rather than overshooting.
* To avoid that, we simplified the reward function even more:
  * 1 if the tank hits the opponent
  * -1 if the tank hits itself
  * 0 otherwise
* This change encourages agents to shoot higher and more powerful shots, which are usually better when the terrain does not have a constant height.

# Training
* We decided to stick to duplicating arenas, but we added a twist:
  * after every 200 turns the map is reconstructed randomly and because of that the agent is able to train in a much higher variety of terrains and positions
  * this is particularly helpful so that the agent doesn't overlearn on one particular arena(and not be able to play on others)
* In addition to the position of the target relative to the player, we also added the relative distance of the player and the highest point of the terrain between the two tanks
* The change appeared due to the existence of an area of ​​high terrain that made it difficult to find the good shooting angle; the agents from the preview eras were used to shot with a low angle and high power, tactic that doesn`t work in this version of the game

# Models and Results
## SAC
* Since it was already implemented in Unity ML Agents, we decided to train a SAC agent just to see how it would perform.
* The agent was trained on 3 arenas.
### Configuration
```yaml
hyperparameters:
  learning_rate: 0.001
  learning_rate_schedule: linear
  batch_size: 128
  buffer_size: 500000
  buffer_init_steps: 5000
  tau: 0.005
  steps_per_update: 1
  save_replay_buffer: false
  init_entcoef: 0.3
  reward_signal_steps_per_update: 1
checkpoint_interval: 500000
network_settings:
  normalize: false
  hidden_units: 32
  num_layers: 2
  vis_encode_type: simple
  memory: null
  goal_conditioning_type: hyper
  deterministic: false
reward_signals:
  extrinsic:
    gamma: 0.0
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
 ### Results
* The reward varied and never stabilized, but it had good results in the end.
* The **policy collapse** phenomenon did not happen for this agent.
* It learnt to shoot high when the opponent is further away and low and powerful at close range.
* This agent "takes risks", being the only one that often shoots really close to the ground when it has the opportunity.
![image](https://github.com/widdrr/Tocket-Panks/assets/92049917/9400c859-a522-4b72-93c6-4e7f216b2f90)
![image](https://github.com/widdrr/Tocket-Panks/assets/92049917/76d3b586-1128-44b3-b593-0a013c65d776)
![image](https://github.com/widdrr/Tocket-Panks/assets/92049917/efa313d3-ab21-47c7-9083-9379b58dc2fa)

# DQN
### Configuration
```yaml
hyperparameters:
  learning_rate: 0.001
  learning_rate_schedule: constant
  batch_size: 256
  buffer_size: 100000
  buffer_init_steps: 0
  gamma: 0.99
  exploration_schedule: linear
  exploration_initial_eps: 0.8
  exploration_final_eps: 0.05
  target_update_interval: 10000
  tau: 0.005
  steps_per_update: 1.0
  save_replay_buffer: false
  reward_signal_steps_per_update: 1.0
checkpoint_interval: 500000
network_settings:
  normalize: false
  hidden_units: 256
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
### Results
* The reward evolution was similar to SAC (maybe because both are off-policy methods), but performed worse than SAC overall.
* It learnt to shoot high in almost all cases.
* It near-misses more than other agents.
![image](https://github.com/widdrr/Tocket-Panks/assets/92049917/8014adb6-564c-415d-9369-dd61af258efb)
![image](https://github.com/widdrr/Tocket-Panks/assets/92049917/08da7a2d-8085-49a6-9b81-e8d02814ae1f)



