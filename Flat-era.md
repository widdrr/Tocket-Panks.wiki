## Environment
The first environment is an arena with flat terrain and two players on opposing sides of the arena. The two players take turns shooting a projectile, with the aim of hitting the opponent. Each player has an agent script.

![image](https://github.com/widdrr/Tocket-Panks/assets/12715035/d83dd478-834b-458c-9561-6c91569d8230)

## Agent
* There is only one observation: the position of the target relative to the player.
    * As the players cannot move and there is no knockback, this observation is always one of two values, one for each player.
* The action space is composed of two discrete values: turret angle (0-360) and power (0-100).
* An episode begins when the projectile is launched and ends when the projectile hits the opponent, hits the terrain, or goes out of the arena's bounds.
* The reward is granted at the end of an episode and is computed as such:
    * $-1$ if the projectile hit the player that shot it or if it went out of bounds.
    * $e^{\frac{-d + 0.5}{5}}$, where $d$ is the distance between the point of impact and the opponent.

### Continuous action space
Initially, the two actions were continuous. The decision to switch to discrete values was taken due to the distribution of the continuous actions in the ML-Agents library.

When using a continuous action space, the library provides values in a normal distribution, which meant that in most episodes the player were shooting within a range of wrong angles and with too much power, instead of experimenting different actions uniformly.

## Parameters
At this stage, we only trained using PPO. With a high enough learning rate, the model learns quickly due to the very limited observation space. During inference, the players hit each other with 100% accuracy.

```yaml
hyperparameters:
  batch_size: 128
  buffer_size: 1600
  learning_rate: 1.0e-2
  beta: 5.0e-3
  epsilon: 0.2
  lambd: 0.95
  num_epoch: 6
  learning_rate_schedule: linear
  beta_schedule: constant
  epsilon_schedule: linear
network_settings:
  normalize: false
  hidden_units: 32
  num_layers: 1
reward_signals:
  extrinsic:
    gamma: 0.99
    strength: 1.0

```

![image](https://github.com/widdrr/Tocket-Panks/assets/12715035/95f60c4e-ea9d-4f4d-b7d4-d3f2822a3da8)

![image](https://github.com/widdrr/Tocket-Panks/assets/12715035/0161ab60-d456-47d1-afea-6522169ac330)

## Parallel training
We experimented with duplicating the arena and training the model in parallel. The effect was minimal due to the simplicity of the environment, but we did observe a slight speedup of the training.

## Self-play
We also tried enabling self-play in ML-Agents, but the environment is not well-suited for it and the model failed to learn. The agent shoots towards the opponent, but with nowhere near enough power to reach the target.

![image](https://github.com/widdrr/Tocket-Panks/assets/12715035/a9810919-fca0-4541-966a-97161bbd16cc)
![image](https://github.com/widdrr/Tocket-Panks/assets/12715035/f3c8e871-3a8a-423d-a471-a3456ff4f783)
![image](https://github.com/widdrr/Tocket-Panks/assets/12715035/8641ae9b-c484-4e15-8a83-04626d7c47ee)
![image](https://github.com/widdrr/Tocket-Panks/assets/12715035/d440f13f-90d9-4614-b283-95b60fff288e)
