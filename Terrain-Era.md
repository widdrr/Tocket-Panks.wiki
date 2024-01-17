# Environment changes
* To make the environment more interesting and more difficult for the agent to learn, we added variation in terrain height.
* We used Perlin Noise to generate a "realistic looking" terrain. 
* We also removed the upper bound of the map to allow the agents to shoot higher.

# Reward function
* Since most of the times the agents can't shoot straight to the enemy anymore due to terrain peaks between them, shooting at a higher angle is a better strategy
* Having the out of bounds area right behind the enemy tank makes the agent prefer undershooting rather than overshooting.
* To avoid that, we simplified the reward function even more:
  * 1 if the tank hits the opponent
  * -1 if the tank hits itself
  * 0 otherwise
* This change encourages agents to shoot higher and more powerful shots, which are usually better when the terrain does not have a constant height.