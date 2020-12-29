# Timestep
There are two common concepts for timesteps: variable and fixed.
Variable is non-deterministic, unpredictable at very small or large steps, but can deliver smooth updates.
Fixed is deterministic and predictable.

Rendering could be either fixed or variable.
Physics should not be updated synchronously with any rendering (i.e. frame rate).
Physics should update at a fixed rate to make it more predictable and easier to debug.

Further reading:
* [Fix Your Timestep](https://gafferongames.com/post/fix_your_timestep/)
* [deWiTTERS Gameloop](https://dewitters.com/dewitters-gameloop/)
* [Fixed Time Step Game Loop](https://www.gamedev.net/forums/topic/638521-fixed-time-step-game-loop/)
* [When Should I Use A Fixed Or Variable Time Step](https://gamedev.stackexchange.com/questions/1589/when-should-i-use-a-fixed-or-variable-time-step)