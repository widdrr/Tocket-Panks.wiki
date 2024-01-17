# Environment changes
* To make the environment more interesting and more difficult for the agent to learn, we added variation in terrain height.
* We used Perlin Noise to generate a "realistic looking" terrain. 
* We also removed the upper bound of the map to allow the agents to shoot higher

# Reward function
* Since most of the times the agents can't shoot straight to the enemy anymore due to terrain peaks between them, shooting at a higher angle is a better strategy. However, having a high penalty right beside a high reward (the wall was right behind the enemy tank) makes the agent prefer shooting in the ground with a chance of hitting the enemy rather than shooting the enemy with a chance of hitting the wall.
* We simplified the reward function even more:
  * 1 if the tank hits the opponent
  * -1 if the tank hits itself
  * 0 otherwise
* This change made the agents learn higher shots, which are usually better when the terrain does not have a constant height.