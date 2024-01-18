# Introduction
Our project aims to train various reinforcement learning agents on a a simplified version of the videogame **Pocket Tanks**:

![image](https://github.com/widdrr/Tocket-Panks/assets/57840702/c498b891-a4bf-4dfa-b437-a2151d075cbe)

The game is a 2-Player 2D artillery game, where players take turns trying to hit each other with various weapons, by setting the angle and power of each shot.

The goal is for the agent to efficiently play and accurately hit it's target.

# Plan
Our plan is to slowly build the environment and train the agents at every iteration.

Once we successfully trained a satisfactory agent, we can go ahead and add more complexity to the environment.

# Contents
In chronological order, our environment went through 3 different iterations:
- [Flat and static](https://github.com/widdrr/Tocket-Panks/wiki/Flat-era)
- [Explosions and knockback](https://github.com/widdrr/Tocket-Panks/wiki/Kaboom-Era)
- [Random terrain](https://github.com/widdrr/Tocket-Panks/wiki/Terrain-Era)

# Conclusions
We stopped before getting the chance to implement different weapon types or destructible terrain, so there is little strategy involved. Indeed, currently the game is easily solved by just computing the perfect shot for any position, which can be done without reinforcement learning.

That being said, reinforcement learning approaches still managed to solve the problem with great accuracy.

We learned a great deal about choosing our observations, deciding a reward function and fine tuning hyper parameters.

# Possible future developments
- Further complicate the environment, add different weapons, movement and destructible terrain.
- Try out Behavioral Cloning, our agent could learn from human play, or other types of AI
- Try out Adversarial Self Play again, now that we have better knowledge.