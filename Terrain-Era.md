# Environment changes
* To make the environment more interesting and more difficult for the agent to learn, we added variation in terrain height.
* We used Perlin Noise to generate "realistic looking" terrain. 
* We also removed the upper bound of the map to allow the agents to shoot higher.
<img width="800" alt="image" src="https://github.com/widdrr/Tocket-Panks/assets/95495921/0f53d701-c63f-4e67-a11f-d533a0abdebd">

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
* When it has a clear line of sight, the agent often shoots straight to the opponent.
![image](https://github.com/widdrr/Tocket-Panks/assets/92049917/9400c859-a522-4b72-93c6-4e7f216b2f90)
![image](https://github.com/widdrr/Tocket-Panks/assets/92049917/76d3b586-1128-44b3-b593-0a013c65d776)
![image](https://github.com/widdrr/Tocket-Panks/assets/92049917/efa313d3-ab21-47c7-9083-9379b58dc2fa)

## DQN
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

## PPO with discrete action space
* Because of the success of this agent on previous iterations of our environment, we obviously had to train one here
* The agent was trained on 3 arenas
### Configuration
```yaml
hyperparameters:
      batch_size: 512
      buffer_size: 5120
      learning_rate: 0.0003
      beta: 0.006
      epsilon: 0.2
      lambd: 0.95
      num_epoch: 10
      shared_critic: false
      learning_rate_schedule: linear
      beta_schedule: constant
      epsilon_schedule: linear
    checkpoint_interval: 500000
    network_settings:
      normalize: false
      hidden_units: 32
      num_layers: 4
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
* It is the finest agent we trained, having the best results in Vs matches with other models.
* The agent is able to consistently hit the target from almost every position.
* There are however certain positions the agent simply cannot play and will miss 100% of the time.
* After 600k steps the mean reward starts to oscillate quite a bit.
<img width="1200" alt="image" src="https://github.com/widdrr/Tocket-Panks/assets/95495921/ad1fc671-41ca-4dc5-af47-f40e6b998750">
<img width="1200" alt="image" src="https://github.com/widdrr/Tocket-Panks/assets/95495921/72e670ef-068b-4890-9550-cee58e0c37ec">

## PPO with continuous action space
* For the first time since the first iteration, we decided to try continuous action spaces again.
* We figured given enough experiences, the agent will overcome the biased distribution and continuous actions would allow the agent to better generalize.
* The agent was trained on 3 arenas
### Configuration
Same as the other PPO
### Results
* The most significant observation resulted from the training is the sudden collapse of the training process known as **Catastrophic interference**
* We were able to save the .onnx of the agent right before the collapse.
* The agent performed really well, but despite the high reward it lost to it's discrete counterpart in VS matches.
<img width="1200" alt="image" src="https://github.com/widdrr/Tocket-Panks/assets/95495921/88e1531f-8c86-4103-8e1e-d4d023015731">
<img width="1200" alt="image" src="https://github.com/widdrr/Tocket-Panks/assets/95495921/09a006e9-43a5-426d-a585-53b784d6de97">

## Comparison
* At the end of the day we can conclude that PPO(discrete action space) had the best result, beating all others.
* This is not necessarily indicative of the algorithm's quality, it's more likely our hyper-parametrization at play.
* SAC learned the fastest and had the best cumulative reward results, but despite that still lost in practice.
* DQN started learning at a rapid pace but it quickly slowed down and plateaued.
* PPO with continuous action space suffered from catastrophic forgetting which might be mitigated with better parameters.
<img width="1200" alt="image" src="https://github.com/widdrr/Tocket-Panks/assets/95495921/f16c9daa-115e-4287-b402-120b78077df3">

