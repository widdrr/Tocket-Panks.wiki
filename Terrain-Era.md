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
