## Knockback Damage
Knockback damage depends on entirely on `force` which is equal to your speed (above your normal move speed) when you contact a solid object.

This `force` dissipates each moment you are slammed against a solid object. The entire time it is dissipating, it is dealing damage to you, causing exponential growth.

So, if you strike a wall at a speed of 5, you will take 5+4+3+2+1 or 15 damage over 5 "steps" but striking a wall at a speed of 10 would inflict 10+9+...+2+1 or 55 damage.

## Poison Damage
Poison damage is based on both `quantity` and `toxicity`. Poison will dissipate over time based on its `quantity` and will deal damage equal to its `toxicity` as it does. If multiple types of poison are introduced, the `toxicity` of the deadliest will proliferate until all poison is gone. Poison is not affected by strength.