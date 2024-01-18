Welcome to the Space-Game wiki

# Game Title: Star Defender
Contributors: Kaleem, Husnain, Jake

### introduction to the game

As the savior of Earth, you find yourself in the cockpit of the Avenger, a cutting-edge spacecraft armed with the latest in advanced weaponry. The battleground stretches before you, with the radiant glow of Earth in the distance, casting a solemn reminder of the stakes at hand.
The hum of the spaceship's engines resonates through the cabin as you brace for the imminent onslaught. The Xerion armada approaches, darkening the cosmic horizon. Your mission is clear: defend Earth and obliterate the enemy forces before they breach the planet's defenses.
With a deep breath, you engage the thrusters, and the Avenger propels forward into the heart of the galactic warzone. The fate of Earth rests on your shoulders. Will you emerge as the Earth’s Guardian, ensuring the survival of your home, or will the relentless onslaught prove too formidable, spelling doom for Earth? The battle for the cosmos begins now.

### Design

| Diagram Type        | Diagram                                                                                         |
|---------------------|-------------------------------------------------------------------------------------------------|
| Uml Diagram (main classes)         | <img src="https://github.com/kaleemshah21/Space-Game/blob/main/images/diagrams/Main%20Uml.png" alt="Uml Diagram" width="" height="" />                           |
| Use Case Diagram          | <img src="https://github.com/kaleemshah21/Space-Game/blob/main/images/diagrams/Space%20Game%20Use%20Case%20Light.png" alt="" width="" height="" />                           |
| Flow Chart (menu system)           | <img src="https://github.com/kaleemshah21/Space-Game/blob/main/images/diagrams/Untitled%20Diagram.drawio.png" alt="" width="" height="" />                           |




### Design Considerations
* Before developing the game, one of the major considerations was how to make the game harder and harder as the player continues eliminating the enemies, the solution we came up with for this was to add a wave feature which would add additional enemies per wave when the previous wave was defeated, there are methods which set the enemy health and speed which can also increase the difficulty further into the waves.

* Another consideration was how the bullet objects would be dealt with once they have hit either enemies, the player or the edge of the world, the solution to this was to check whether they are touching any of the items above and then proceed to remove them.

* Another issue that was brought up was what would the penalty be for the enemies hitting the bottom of the screen (where the player is protecting) a solution for this was to implement a feature to only allow a set number of enemies past before the player fails the game.

* As the waves get harder, the player may need a helping hand in order to stand a chance, so to give the player a better chance, powerups would be randomly dropped upon enemy deaths which can give for example a speed boost, faster fire rate.

* As well we took into consideration of creating a main menu screen where the player can select to play the game or view the instructions and to see the keybinds for the game alongside adding a logo of the game into the main menu as well.

* In order to give a better experience to the player, sounds should be added for the player shooting, dying, using boosts, menu music etc in order to give a better feel to the overall game.

* One of the earliest considerations was how the player would move and what keys to use, the player controls we decided on were w a s d or up left down right for the respective movements.

* The enemy behavior was also a consideration as we werent sure on what the movement pattern or shooting behavior would be, in the end we decided to have slight variations in the speed and shooting rate of the enemies to ensure variability. We also ensured that the enemy spawn locations were random within a given section of the screen.

### Overview of the classes used

* Spaceship Class:
Attributes: Health, speed, cooldown, boost-related variables.
Behaviors: Movement, shooting, boost interaction, collision detection, health tracking, and game-over conditions.

* Bullet Class:
Attributes: Speed.
Behaviors: Moving, collision detection with walls and enemies.
* Enemy Class:
Attributes: Health, speed, cooldown, drop-related variables.
Behaviors: Movement, shooting, collision detection, drop handling, and removal.

* HealthBar Class:
Attributes: Health points, health bar dimensions.
Behaviors: Updating and displaying the health bar.

* Explosion Class:
Behaviors: Displaying explosion animation, interacting with other objects during the explosion.
SpeedBoost, Healthboost, Bulletboost Classes:
Behaviors: Representing boosts, interacting with the player, and updating player attributes.

* RestartButton Class:
Behaviors: Restarting the game upon click.

* Win and Lose Classes:
Behaviors: Displaying win or lose messages.

* MyWorld Class (World):
Attributes: Game state variables, lists for enemies, waves, and boosts.
Behaviors: Initializing the world, preparing game objects, managing waves, handling game-over conditions.



### Development and Issues/Challenges faced
_During development so far we've encountered the types of errors we've encountered so far are:_

* We were trying to implement a health bar system into the game and when it came to testing it out though other computer systems in the group we were hit with an error where the player got hit it just it would throw an error and that was due to we were trying to create a new object for the health bar on the spaceship instead of passing it though so instead we’ve managed to change it to a pass though and everything works as intended.

* We encounter another error where the enemy had been hit from the players projectile, the explosion from the enemy ship would remain on the map till the was reset, this was due to an coding error where we called the explosion twice so to the fix this problem we ended up removing the method from the subclass that was tied to the coding for the explosion.

* An issue that occurred with the Menu system was that when the player lost or won, the enemies were still moving in the background which caused the next waves to spawn over the menu screen, in order to stop this, we added game over logic which stops all activities like enemy movement, and spaceship movement to ensure the game came to a halt without stopping  or exiting the game.

* One of the smaller issues we faced was balancing the drop rates of boosts to ensure the game was balanced and not too easy or hard to complete for a more enjoyable yet somewhat challenging experience, by testing the game thoroughly and playing for a few hours we decided on the set drop rates for the boosts.

* Throughout the development of the game we encountered many issues involving methods running when the player or enemies are removed, causing the game to crash, in order to avoid this, we added code to check whether the object is still present and if so it runs the method, if not its returns.

* With the wave system, enemies were spawned randomly at the top third of the screen, however there was initially no collision detection to prevent enemies spawning on top of each other, to counter this, we added a method to detect enemies at the location of the enemy just added, if there are more than one object at the location, it will assign a collision boolean to true, remove the enemy and loop to add it again.


### Demonstration 

the mouse and key overlay, isnt included in the game, it is used just to show the keys pressed 





https://github.com/kaleemshah21/Space-Game/assets/80137233/11a7c562-e6bd-42d1-822d-f38609ca009b


### Presentation
In the presentation below, the demo video has been removed to lower file size in order to upload, the demo video used in the slide is above


[Star Defender New.pptx](https://github.com/kaleemshah21/Space-Game/files/13981971/Star.Defender.New.pptx)




### Evaluation

All in all the game turned out quite well, throughout the development process we encountered many issues and challenges but each was quickly overcome and we all learnt from each challenge and prevented making the same mistakes later on in development, for example making a new object of the healthbar instead of passing the exact object through to the world class. We have met all the requirements of the assignment such as the player character having an attribute of health, the player being able to collect and store items and then use the items, as well as enemies to ensure the game is challenging. If we had more time a few improvements that we could have made would have been adding multiple levels to the game for example boss fights or levels at different areas in space. We would also add a feature which saves the scoreboard locally to ensure there was a highscore which could add another great aspect to the game, I also feel like the images and sprites used could have been better overall and the sound selection could have been improved.

### Assignment Brief

[Assignment Brief](https://docs.google.com/document/d/15DKp_6l0yInjZa2PAOWwI6t3GONUtlyU/edit)
