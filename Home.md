Welcome to the Space-Game wiki

# Game Title: Star Defender

### introduction to the game
_This game consists of a player who controls a spaceship, the objective for the player is to defend and attack against enemy spaceships to prevent them from reaching the planet behind the player, if three enemies reach the bottom of the screen, the player has failed and it is game over, the goal is to survive the waves of enemies and protect the planet._

### Design Considerations
* _Before developing the game, one of the major considerations was how to make the game harder and harder as the player continues eliminating the enemies, the solution we came up with for this was to add a wave feature which would add additional enemies per wave when the previous wave was defeated, there are methods which set the enemy health and speed which can also increase the difficulty further into the waves._

* _Another consideration was how the bullet objects would be dealt with once they have hit either enemies, the player or the edge of the world, the solution to this was to check whether they are touching any of the items above and then proceed to remove them._

* _Another issue that was brought up was what would the penalty be for the enemies hitting the bottom of the screen (where the player is protecting) a solution for this was to implement a feature to only allow a set number of enemies past before the player fails the game._

* _As the waves get harder, the player may need a helping hand in order to stand a chance, so to give the player a better chance, powerups would be randomly dropped upon enemy deaths which can give for example a speed boost, faster fire rate._

### Overview of the classes used

_soon to be added_


### Development
_During development so far we've encountered the types of errors we've encountered so far are:_

* _We were trying to implement a health bar system into the game and when it came to testing it out though other computer systems in the group we were hit with an error where the player got hit it just it would throw an error and that was due to we were trying to create a new object for the health bar on the spaceship instead of passing it though so instead we’ve managed to change it to a pass though and everything works as intended._

### Demonstration 
_insert demo clip below_

### Evaluation

_Soon to be added_ 

### Assignment Brief


[CO452 PR1 Assignment Brief 2022-23.docx](https://github.com/kaleemshah21/Space-Game/files/13460061/CO452.PR1.Assignment.Brief.2022-23.docx)

[Assignment Brief](https://docs.google.com/document/d/15DKp_6l0yInjZa2PAOWwI6t3GONUtlyU/edit)
