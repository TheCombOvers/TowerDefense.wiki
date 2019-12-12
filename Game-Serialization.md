# Game Serialization
The file for storing the level information will have each of these types of information (unless otherwise specified)
* The map ID for the map that they were playing on (MAPID)
* What wave they were on (WAVENUM)
* If that wave was in progress or about to start (ISWAVEOVER)
* How many Waves are required to win/difficulty (WAVTOT)
* How many enemies are left (WAVEPROG)
* The players current score and money (SCORE, MONEY)
* The players health (The first instance of HEALTH)
* Whether or not cheat mode is on (CHEAT) 
* The count of advanced and basic enemies still to spawn (COUNTA, and COUNTB respectively)
* The types of enemies being spawned in the current wave (TYPE1, and TYPE2 respectively)
* The enemies currently spawned in the game (The entries between ENEMIES and ENDENEMIES)
* With the enemies type (TYPE), x coordinates, (XPOS), y coordinates (YPOS), health (HEALTH), path progress (PATHPROG), and upgrade level (UPGRADELVL)
* If there are no enemies then ENEMIES and that section will be omitted
* The Turrets the player currently has on the field (Between TURRETS and ENDTURRETS) 
* With their type (TYPE), x grid coordinates, (XGRIDPOS), y grid coordinates (YGRIDPOS)
* If there are no turrets then TURRETS and the that section will be omited



The generic example and a regular example is as follows:
![](https://github.com/TheCombOvers/TowerDefense/blob/master/example.png)

Relevant source code files:

* [Unit Tests](https://github.com/TheCombOvers/TowerDefense/blob/master/TowerDefenseGUI/Model%20Files/TestModel.cs)
* [Game Model with Load/Save](https://github.com/TheCombOvers/TowerDefense/blob/master/TowerDefenseGUI/Model%20Files/GAme.cs)
* [One of Two Interfaces for serialize and deserialize](https://github.com/TheCombOvers/TowerDefense/blob/master/TowerDefenseGUI/Model%20Files/Turret.cs)
 

	