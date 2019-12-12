# Tower Defense Game Specification

This document contains the specifications of our Tower Defense game.

## Game Play
* At the title screen, the player can click play to go to the difficulty page.
* At the difficulty screen, the player will choose their difficulty and what map they wish to play on
* Any difficulty and map can be accessed from the start
* Once the game begins the player places their initial towers
* At the start of the game, the player will have 10 lives and $200.
* After the player is satisfied with their placement they can start the first wave of enemies
* The player will earn points and cash upon destroying enemies
* The player will lose a life if an enemy gets to the end of the path
* The player can buy bigger and better towers with the cash earned from destroying the enemies
* The player can also upgrade the towers already placed.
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

## Difficulty Levels
There will be three levels of difficulty. Easy, Medium and Hard. The Difficulty will vary the number of waves required to win the game.
* Easy - 10 Waves
* Med - 20 Waves
* Hard - 30 Waves

## Cheat Mode
If “Cheat” mode is enabled the player will start off with $999,999 and the player’s lives will not drop if an enemy gets to the end of the path.

## AI Functionality
The enemy will follow a set path on the map. The turrets will automatically rotate to an enemy within its attack radius and attack the enemy furthest along the path. For example, if two enemies (A&B) are within a turret’s attack radius and Enemy A is 50% complete with the path while the Enemy B is only 10% complete with the path, then the turret will target Enemy A until it is out of range. Once Enemy A is out of range, the turret will target Enemy B if it’s still in range.

### Turrets
( range = radius) <br>
**Machine gun turret** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/machine%20gun%20tower.PNG)<br>
This turret can only target a single "ground" unit. It has a range of 125 pixels and deals 12 damage per second. It costs $50.
<br><br>
**Flak turret** <br>
![](https://github.com/TheCombOvers/TowerDefense/blob/master/TowerDefenseGUI/Resources/flak%20tower.png)<br>
This turret can only target a single "air" unit. It has a range of 225 pixels and deals 7 damage per second. It costs $75.
<br><br>
**Mortar turret** <br>
![](https://github.com/TheCombOvers/TowerDefense/blob/master/TowerDefenseGUI/Resources/mortar%20tower.PNG)<br>
This turret can only target a single "ground" unit. It has a range of 375 pixels and deals 25 splash damage per 5 seconds. It costs $150.
<br><br>
**Stun turret** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/stun%20tower.PNG)<br>
This turret can only target a single "ground" or "air" unit. It has a range of 200 pixels and deals 15 damage per 2 seconds. It costs $200.
<br><br>
**Laser turret** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/laser%20tower.png)<br>
This turret can only target a single "ground" or "air" unit. It has a range of 175 pixels and deals 30 damage per second. It costs $200.
<br><br>
**Tesla turret** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/laser%20tower.png)<br>
This turret can target multiple "ground" units. It has a range of 100 pixels and deals 12 damage per second. It costs $175.
<br><br>
### Enemies
**Basic ground infantry** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/Basic%20Ground%20Unit.png)<br>
This unit has 20 health and awards $10 upon death. "Ground" unit. Moves 3.125 pixels per second. <br><br>
**Advanced ground infantry** <br>
![](https://github.com/TheCombOvers/TowerDefense/blob/master/TowerDefenseGUI/Resources/Advanced%20Ground%20Unit.png)<br>
This unit has 50 health and awards $25 upon death. "Ground" unit. Moves 2.5 pixels per second. <br><br>
**Basic ground vehicle** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/Basic%20Ground%20Vehicle.png)<br>
This unit has 30 health and awards $15 upon death. "Ground" unit. Moves 6.25 pixels per second. <br><br>
**Advanced ground vehicle** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/Advanced%20Ground%20Vehicle.png)<br>
This unit has 80 health and awards $40 upon death. "Ground" unit. Moves 5 pixels per second. <br><br>
**Basic aircraft** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/Basic%20Aircraft.png)<br>
This unit has 30 health and awards $10 upon death. "Air" unit. Moves 6.25 pixels per second. <br><br>
**Advanced aircraft** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/Advanced%20Aircraft.png)<br>
This unit has 90 health and awards $30 upon death. "Air" unit. Moves 3.125 pixels per second. <br><br>
**Ground boss** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/Ground%20Boss.png)<br>
This unit has 250 health and awards $100 upon death. "Ground" unit. Moves 1 pixel per second. <br><br>
**Air boss** <br>
![](https://raw.githubusercontent.com/TheCombOvers/TowerDefense/master/TowerDefenseGUI/Resources/Aircraft%20Boss.png)<br>
This unit has 400 health and awards $200 upon death. "Air" unit. Moves 1.25 pixels per second. <br><br>

## Sound Effects and Background music

MachineGunSound.wav - http://soundbible.com - Public Domain (With attribution)<br>
FlakSound.wav - http://soundbible.com - Public Domain (With attribution)<br>
MortarSound.wav - http://soundbible.com - Public Domain (With attribution)<br>
TeslaSound.wav - http://soundbible.com - Public Domain (With attribution)<br>
LaserSound.wav - http://soundbible.com - Public Domain (With attribution)<br>
StunSound.wav - http://soundbible.com - Public Domain (With attribution)<br>
ShotgunSound.wav - http://soundbible.com - Public Domain (With attribution)<br>
ClipSound.wav - http://soundbible.com - Public Domain (With attribution)<br>
<br>
bensound-evolution.wav - Main menu music - from www.bensound.com<br>
Actionable.wav - Difficulty menu music - from www.bensound.com<br>
bensound-epic.wav - Gameplay music - from www.bensound.com<br>