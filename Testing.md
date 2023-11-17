| Test Number | Test Part | Test Purpose | Test Data | Expected Outcome |
|-------------|-----------|--------------|-----------|-------------------|
| 1. Movement | a | Test whether the player can move right | “d” or “right” pressed | The player spaceship should move to the right |
| 1. Movement | b | Test whether the player can move left | “a” or “left” pressed | The player spaceship should move to the left |
| 1. Movement | c | Test whether the player can move up | “w” or “up” pressed | The player spaceship should move up |
| 1. Movement | d | Test whether the player can move down | “s” or “down” pressed | The player spaceship should move down |
| 2. Shooting | a | Test whether the player is able to shoot | “Left click” pressed | The player should shoot a bullet in the direction they are looking |
| 2. Shooting | b | Test whether there is a cooldown on shooting | “Left click” pressed | The player should only be able to shoot at a certain speed to make the game harder |
| 2. Shooting | c | Test whether the player can shoot whilst moving | “Left click” pressed, “w, a, s, d” | The player should be able to shoot while moving right, left, up, down. |
| 2. Shooting | d | Test whether the player bullets get removed when touching an enemy | “Left click” | The bullets should be removed when touching an enemy |
| 2. Shooting | e | Test whether the player bullets get removed when touching the edge of the screen | “Left click” | The bullets should be removed when they hit the edges of the screen |
| 2. Shooting | f | Test whether the player bullets destroy enemy bullets when touching | “Left click” | The player bullets should destroy the enemy bullets when touching and carry on moving |
| 3. Enemies | a | Test whether the enemies move down towards the bottom of the screen | null | The enemies should move down the screen and disappear when reached the bottom |
| 3. Enemies | b | Test whether the enemies shoot towards the player | null | Enemies should aim towards the player's location and shoot |
| 3. Enemies | c | Test whether the enemies bullets harm the player | null | The enemy bullets should deal damage to the player (can be seen using the health bar and the game over screen) |
| 3. Enemies | d | Test whether the player loses if 3 enemies reach the bottom of the screen | null | If 3 enemies reach the bottom, the player loses. |
| 3. Enemies | e | Test whether the waves of enemies spawn | null | When the enemies in the current wave are killed, the next wave spawns |
| 3. Enemies | f | Test whether enemies drop boosts | null | At random when killed, enemies have a chance to drop boosts. |
| 3. Enemies | g | Test whether enemy bullet speed and movement speed varies | null | Movement and bullet speed should vary between enemies |
| 3. Enemies | h | Test if enemy spawn position is random | null | Enemies should spawn randomly |
| 4. Boosts | a | Test if the player can pick up boosts | null | When touching the boost, it should be removed from the world and should either be added to the inventory or increase health or bullet speed (drop rate of boosts increased temporarily to show this) |
| 4. Boosts | b | Test if the player can use the speed boost | “Space” pressed | Speed boost counter should appear in bottom left and when used should decrease, player speed should increase for a set time before wearing off (drop rate of boost increased temporarily to show this) |
| 4. Boosts | c | Test if the health boost works | null | The health boost should reset the health bar and set the player health back to 100 (drop rate of boost increased temporarily to show this) |
| 4. Boosts | d | Test if the bullet boost works | null | The bullet boost should increase bullet speed by 2 every time one is picked up (drop rate of boost increased temporarily to show this) |
| 5. Win/Lose | a | Test whether the lose screen appears when the players health hits 0 | null | When the player takes damage and health reaches 0, the game should stop and the lose screen should appear. |
| 5. Win/Lose | b | Test whether the lose screen appears when 3 enemies reach the bottom of the screen | null | When 3 enemies reach the bottom, the “misses” text should update and the lose screen should show, the game should also end |
| 5. Win/Lose | c | Test whether the win screen shows when the player clears all the waves | null | When all waves are cleared, the you win screen should show and the game should end (the number of waves have been reduced temporarily to show this) |
| 6. Health bar | a | Test whether the health bar updates when the player is hit | null | The health bar should lower when the player takes damage |
| 6. Health bar | b | Test whether the player dies when the health bar reaches 0 | null | When the health bar reaches 0 the player should die and game should end |
| 6. Health bar | c | Test whether the health bar resets when the player picks up a health boost | null | The health bar should reset back to 100% (health boost drop chance temporarily increased to show this) |
| 7. On-Screen-Text | a | Test whether the score increases every time an enemy is killed | null | The score should increase by 10 every time an enemy is killed |
| 7. On-Screen-Text | b | Test whether the misses text updates whenever a enemy reaches the bottom | null | The misses text should decrement every time an enemy is missed |
| 7. On-Screen-Text | c | Test whether the speed boost number text updates when picked up and used | “space” | The speed boost text should update when picked up (+1) and update when used |
