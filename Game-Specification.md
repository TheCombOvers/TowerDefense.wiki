# Tower Defense Game Specification

This document contains the specifications of our Tower Defense game.

## Game Play
* At the title screen, the player will choose their difficulty and what map they wish to play on
* Any difficulty and map can be accessed from the start
* Once the game begins the player places their initial towers
* At the start of the game, the player will have 10 lives and an amount of money based off of the chosen difficulty
* After the player is satisfied with their placement they can start the first wave of enemies
* The player will earn points and cash upon destroying enemies
* The player will lose a life if an enemy gets to the end of the path
* The player can buy bigger and better towers with the cash earned from destroying the enemies
* After the end of each wave, the player will have a "rest" period between waves to strategize and place towers. This will be around a minute.
* The player may begin the next round before the rest period ends by clicking the start wave button
* The player can also place towers during the rounds
* After the player has won they may continue playing in an endless mode, earning more and more points
* There will be a high scoreboard in the title menu showing the highest scores earned for each map

## Game Controls
The player controls the game mainly through the mouse.  The player will click on the tower that they wish to place and click again at the position they wish to place the tower if the position is valid.  The player can also click on towers that have been placed to check the stats of that tower.  This is also how upgrades will be accessed.  Shortcut keys will be available if the player wishes to use them for certain tasks in-game.
## Scoring
In order to score points, the player must defeat enemies before they reach the end of the path.  The number of points earned per enemy will be dependent on what type of enemy is destroyed.  
* Basic ground infantry - 2 points
* Advanced ground infantry - 5 points
* Basic ground vehicle - 8 points
* Advanced ground vehicle - 15 points
* Basic aircraft - 10 points
* Advanced aircraft - 20 points
* Ground boss - 45 points
* Air boss - 60 points

Bonus points will be awarded at the end of each game dependant upon how many lives you finish the game with as well as any excess money you have leftover.
* Lives x 100 points
* 1 point for every $1 unspent
Note: The money points will not be awarded if the player chooses to enter “endless” mode.

### Endless Mode Scoring
If the player chooses to continue in the “endless” mode, the player will earn bonus points for each wave the player defeats as well as any excess money the player has leftover.
* Waves x 100 points
* 1 point for every $1 unspent
## Difficulty Levels
There will be three levels of difficulty. Easy, Medium and Hard. The Difficulty will vary the number of waves required to win the game and the starting cash.
* Easy - 10 Waves, $200
* Med - 20 Waves, $150
* Hard - 30 Waves, $100

## Cheat Mode
If “Cheat” mode is enabled the player will start off with $999,999 and the player’s lives will not drop if an enemy gets to the end of the path. 
## AI Functionality
The enemy will follow a set path on the map. The turrets will automatically rotate to an enemy within its attack radius and attack the enemy furthest along the path. For example, if two enemies (A&B) are within a turret’s attack radius and Enemy A is 50% complete with the path while the Enemy B is only 10% complete with the path, then the turret will target Enemy A until it is out of range. Once Enemy A is out of range, the turret will target Enemy B if it’s still in range. ##

### Turrets
( range = radius) <br>
Machine gun turret <br>
This turret can only target a single "ground" unit. It has a range of 125 pixels and deals 4 damage per second. It costs $50.
<br>
Flak turret <br>
This turret can only target a single "air" unit. It has a range of 225 pixels and deals 2 damage per second. It costs $75.
<br>
Mortar turret <br>
This turret can only target a single "ground" unit. It has a range of 375 pixels and deals 50 splash damage per 5 seconds. It costs $150.
<br>
Stun turret <br>
This turret can only target a single "ground" or "air" unit. It has a range of 200 pixels and deals 15 damage per 2 seconds. It costs $200.
<br>
Laser turret <br>
This turret can only target a single "ground" or "air" unit. It has a range of 175 pixels and deals 10 damage per second. It costs $125.
<br>
Tesla turret <br>
This turret can target multiple "ground" units. It has a range of 100 pixels and deals 3 damage per second. It costs $175.
<br>
### Enemies
Basic ground infantry <br>
This unit has 20 health and awards $5 upon death. "Ground" unit. Moves 50 pixels per second. <br>
Advanced ground infantry <br>
This unit has 50 health and awards $15 upon death. "Ground" unit. Moves 30 pixels per second. <br>
Basic ground vehicle <br>
This unit has 30 health and awards $10 upon death. "Ground" unit. Moves 80 pixels per second. <br>
Advanced ground vehicle <br>
This unit has 80 health and awards $25 upon death. "Ground" unit. Moves 70 pixels per second. <br>
Basic aircraft <br>
This unit has 20 health and awards $10 upon death. "Air" unit. Moves 50 pixels per second. <br>
Advanced aircraft <br>
This unit has 60 health and awards $20 upon death. "Air" unit. Moves 30 pixels per second. <br>
Ground boss <br>
This unit has 100 health and awards $50 upon death. "Ground" unit. Moves 20 pixels per second. <br>
Air boss <br>
This unit has 150 health and awards $75 upon death. "Air" unit. Moves 20 pixels per second. <br>

## Sound Effects and Background music

