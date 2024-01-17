# Environment changes

- After successfully training an agent on flat ground with static positions, the natural next step is for the agent to learn any position on flat ground.
- We could have simply teleported the tanks randomly, but we decided to make it more interesting.
- Projectiles now generate an explosion, giving damage and *knockback* depending on how close to the epicenter the tank is.
- This essentially means that our agents will naturally learn many positions once they start hitting each other, since they will be knocked around by the explosion.
- To prevent the tanks from getting blown off of the arena, the bounds are now solid and any projectiles hitting the bounds will not explode.

# Reward function

- Since it's now easier for the agent to at least hit the target with the explosion, we decided to simplify our reward function
- We ditched the distance-based reward in favor of a simpler model: 
  - -1 if the tank hits itself with the explosion
  - -1 if the tank shoots out of bounds
  - 1 if the tank hits the opponent
  - 0 otherwise
- Rewards are now more sparse, but this will be made up by sheer experience quantity; it will also encourage the agent to hit the target, instead of simply shooting closer.

# Training

- We are still duplicating the arenas, but it's now more useful
  - The agent can collect varied experiences in different positions and ensures the replay buffer is more varied
  - It speeds up training as most of the time is spent waiting for shots to travel and tanks to finish falling, so while this happens, other arenas can continue to generate experiences

# Models and Results
