| Test Number | Test Part                                          | Test Purpose                                                                                         | Test Data                                | Expected Outcome                                                             |
|-------------|----------------------------------------------------|-------------------------------------------------------------------------------------------------------|------------------------------------------|-----------------------------------------------------------------------------|
| 1. Movement   | a                                                  | Test whether the player can move right                                                               | “d” or “right” pressed                   | The player spaceship should move to the right                              |
|             | b                                                  | Test whether the player can move left                                                                | “a” or “left” pressed                    | The player spaceship should move to the left                               |
|             | c                                                  | Test whether the player can move up                                                                  | “w” or “up” pressed                      | The player spaceship should move up                                       |
|             | d                                                  | Test whether the player can move down                                                                | “s” or “down” pressed                    | The player spaceship should move down                                     |
| 2. Shooting  | a                                                  | Test whether the player is able to shoot                                                             | “Left click” pressed                     | The player should shoot a bullet in the direction they are looking        |
|             | b                                                  | Test whether there is a cooldown on shooting                                                        | “Left click” pressed                     | The player should only be able to shoot at a certain speed                |
|             | c                                                  | Test whether the player can shoot whilst moving                                                    | “Left click” pressed, “w, a, s, d”       | The player should be able to shoot while moving in different directions   |
|             | d                                                  | Test whether the player bullets get removed when touching an enemy                                  | “Left click”                            | Bullets should be removed when touching an enemy                           |
|             | e                                                  | Test whether the player bullets get removed when touching the edge of the screen                   | “Left click”                            | Bullets should be removed when hitting the edges of the screen            |
|             | f                                                  | Test whether the player bullets destroy enemy bullets when touching                                | “Left click”                            | Player bullets should destroy enemy bullets and continue moving           |
|             | g                                                  | Test whether the enemies blow up when killed                                                        | “Left click”                            | There should be an explosion when an enemy is killed                       |
| 3. Enemies   | a                                                  | Test whether the enemies move down towards the bottom of the screen                                | null                                     | Enemies should move down and disappear when reaching the bottom           |
|             | b                                                  | Test whether the enemies shoot towards the player                                                  | null                                     | Enemies should aim towards the player and shoot                           |
|             | c                                                  | Test whether the enemies bullets harm the player                                                   | null                                     | Enemy bullets should damage the player                                     |
|             | d                                                  | Test whether the player loses if 3 enemies reach the bottom of the screen                           | null                                     | Player should lose if 3 enemies reach the bottom                           |
|             | e                                                  | Test whether the waves of enemies spawn                                                             | null                                     | Next wave should spawn after killing all enemies in the current wave     |
|             | f                                                  | Test whether enemies drop boosts                                                                    | null                                     | Enemies should have a chance to drop boosts when killed                    |
|             | g                                                  | Test whether enemy bullet speed and movement speed varies                                          | null                                     | Movement and bullet speed should vary between enemies                      |
|             | h                                                  | Test if enemy spawn position is random                                                             | null                                     | Enemies should spawn randomly                                              |
|             | i                                                  | Test if the enemy explodes upon death                                                               | “Left click”                            | Enemy should explode upon death                                           |
| 4. Boosts    | a                                                  | Test if the player can pick up boosts                                                               | null                                     | Player should pick up boosts and receive benefits                           |
|             | b                                                  | Test if the player can use the speed boost                                                          | “Space” pressed                         | Player speed should increase temporarily                                  |
|             | c                                                  | Test if the health boost works                                                                      | null                                     | Health boost should reset the player's health                              |
|             | d                                                  | Test if the bullet boost works                                                                      | null                                     | Bullet boost should increase bullet speed                                  |
| 5. Win/Lose  | a                                                  | Test whether the lose screen appears when the player's health hits 0                                | null                                     | Lose screen should appear when player's health reaches 0                   |
|             | b                                                  | Test whether the lose screen appears when 3 enemies reach the bottom of the screen                  | null                                     | Lose screen should appear when 3 enemies reach the bottom                   |
|             | c                                                  | Test whether the win screen shows when the player clears all the waves                               | null                                     | Win screen should appear when all waves are cleared                          |
| 6. Health bar| a                                                  | Test whether the health bar updates when the player is hit                                          | null                                     | Health bar should decrease when player is hit                              |
|             | b                                                  | Test whether the player dies when the health bar reaches 0                                           | null                                     | Player should die when health bar reaches 0                                |
|             | c                                                  | Test whether the health bar resets when the player picks up a health boost                            | null                                     | Health bar should reset when health boost is picked up                      |
| 7. On-Screen-Text | a                                         | Test whether the score increases every time an enemy is killed                                       | null                                     | Score should increase when an enemy is killed                               |
|             | b                                                  | Test whether the misses text updates whenever an enemy reaches the bottom                             | null                                     | Misses text should decrement when an enemy reaches the bottom              |
|             | c                                                  | Test whether the speed boost number text updates when picked up and used                              | “Space”                                 | Speed boost text should update when picked up and used                      |
| 8. Buttons   | a                                                  | Test whether the play again button shows on death or loss                                            | null                                     | Play again button should show                                              |
|             | b                                                  | Test whether the play again button changes color on hover                                            | null                                     | Play again button should change color on hover                              |
|             | c                                                  | Test whether the play again button shows when winning                                                | null                                     | Play again button should show when winning                                  |
|             | d                                                  | Test whether the play again button functions as intended                                             | “Left click”                            | Clicking the play again button should restart the game                      |
| 9. Menu      | a                                                  | Test whether the play button works                                                                   | “Left click”                            | Clicking the play button should start the game                               |
|             | b                                                  | Test whether the instructions button works                                                         | “Left click”                            | Clicking the instructions button should open the instructions page          |
|             | c                                                  | Test whether the exit button works                                                                 | “Left click”                            | Clicking the exit button should stop the game                                |
|             | d                                                  | Test whether the menu button works                                                                  | “Left click”                            | Clicking the menu button should go back to the menu                          |
|             | e                                                  | Test whether the hover effect works                                                                 | null                                     | Hovering over a button should change its transparency                       |
| 10. Sounds   | a                                                  | Test whether there is a sound when the player shoots                                                 | “Left click”                            | There should be a sound effect played when shooting                         |
|             | b                                                  | Test whether there is a sound when an enemy dies                                                    | null                                     | There should be a sound effect played when an enemy dies                    |
|             | c                                                  | Test whether there is a sound when the player uses the boost                                         | null                                     | There should be a sound effect played when the player uses a boost          |
|             | d                                                  | Test whether there is a sound when the player picks up boosts                                        | null                                     | There should be a sound effect played when the player picks up a boost      |
|             | e                                                  | Test whether there is a sound when the player loses                                                  | null                                     | There should be a sound effect played when the player loses                 |
|             | f                                                  | Test whether there is a sound in the menu                                                            | null                                     | There should be a sound effect played in the menu                           |



| Test Number | Test Part                                          | Video |
|-------------|----------------------------------------------------|-------|
| 1. Movement  | a                                                 | https://github.com/kaleemshah21/Space-Game/assets/80137233/dae85244-0874-48f1-9e95-c48f7556c7c1 |
|             | b                                                 | (https://github.com/kaleemshah21/Space-Game/assets/80137233/dae85244-0874-48f1-9e95-c48f7556c7c1) |
|             | c                                                 | (https://github.com/kaleemshah21/Space-Game/assets/80137233/dae85244-0874-48f1-9e95-c48f7556c7c1) |
|             | d                                                 | (https://github.com/kaleemshah21/Space-Game/assets/80137233/dae85244-0874-48f1-9e95-c48f7556c7c1) |
| 2. Shooting  | a                                                 |https://github.com/kaleemshah21/Space-Game/assets/80137233/48a5a605-1e16-4ac1-aef9-7649b982cea9  |
|             | b                                                 | (https://github.com/kaleemshah21/Space-Game/assets/80137233/48a5a605-1e16-4ac1-aef9-7649b982cea9) |
|             | c                                                 | (https://github.com/kaleemshah21/Space-Game/assets/80137233/48a5a605-1e16-4ac1-aef9-7649b982cea9) |
|             | d                                                 | https://github.com/kaleemshah21/Space-Game/assets/80137233/6ae7c92b-55b6-4b6c-a890-8ced8b596a96 |
|             | e                                                 | (https://github.com/kaleemshah21/Space-Game/assets/80137233/6ae7c92b-55b6-4b6c-a890-8ced8b596a96) |
|             | f                                                 | (https://github.com/kaleemshah21/Space-Game/assets/80137233/6ae7c92b-55b6-4b6c-a890-8ced8b596a96) |
|             | g                                                 | https://github.com/kaleemshah21/Space-Game/assets/80137233/e6630ac9-2828-46aa-b662-79636c842d4d |
| 3. Enemies   | a                                                 ||
|             | b                                                 | [Video Link] |
|             | c                                                 | [Video Link] |
|             | d                                                 | [Video Link] |
|             | e                                                 | [Video Link] |
|             | f                                                 | [Video Link] |
|             | g                                                 | [Video Link] |
|             | h                                                 | [Video Link] |
|             | i                                                 | [Video Link] |
| 4. Boosts    | a                                                 | [Video Link] |
|             | b                                                 | [Video Link] |
|             | c                                                 | [Video Link] |
|             | d                                                 | [Video Link] |
| 5. Win/Lose  | a                                                 | [Video Link] |
|             | b                                                 | [Video Link] |
|             | c                                                 | [Video Link] |
| 6. Health bar| a                                                 | [Video Link] |
|             | b                                                 | [Video Link] |
|             | c                                                 | [Video Link] |
| 7. On-Screen-Text | a                                        | [Video Link] |
|             | b                                                 | [Video Link] |
|             | c                                                 | [Video Link] |
| 8. Buttons   | a                                                 | [Video Link] |
|             | b                                                 | [Video Link] |
|             | c                                                 | [Video Link] |
|             | d                                                 | [Video Link] |
| 9. Menu      | a                                                 | [Video Link] |
|             | b                                                 | [Video Link] |
|             | c                                                 | [Video Link] |
|             | d                                                 | [Video Link] |
|             | e                                                 | [Video Link] |
| 10. Sounds   | a                                                 | [Video Link] |
|              | b                                                 | [Video Link] |
|              | c                                                 | [Video Link] |
|              | d                                                 | [Video Link] |
|              | e                                                 | [Video Link] |
|              | f                                                 | [Video Link] |


All of the testing videos are in the google drive below, each video has been renamed to the test number and part:
https://drive.google.com/drive/folders/1FV1vAs5JiaSVhnu2D3_PwDi9tctedFu1?usp=sharing