# Class Diagram



## Game
Overseer of the game model. It holds the key variables and methods that are essential to the game.

## Spawner
Handles the spawning of enemy waves.

## Map
It contains the data for the map.

## Turret
Abstract Parent class that contains the core methods and variables for the turrets.

## Flak
Turret subclass that can only attack "air" enemies.

## Laser
Turret subclass that can attack "air" and "ground" enemies.

## MachineGun
Turret subclass that can only attack "ground" enemies.

## Mortar
Turret subclass that can only attack "ground" enemies. Does "splash" damage.

## Stun
Turret subclass that can attack "air" and "ground" enemies. Does the "stun" effect.

## Tesla
Turret subclass that can only attack "ground" enemies. It can damage multiple enemies at once.

## Enemy
Abstract Parent class that contains the core methods and variables for the enemies.

## Aircraft
An Enemy subclass for "air" units. These, when spawned, follow the overall path direction and move across or down the screen. It can be "basic" or "advanced".

## Boss
An Enemy subclass for "boss" units. It can be of type "air" or "ground" and follow the path accordingly.

## Infantry
An Enemy subclass for "ground" units. These, when spawned, follow the path and move along the map. It can be "basic" or "advanced".

## Vehicle
An Enemy subclass for "ground" units. These, when spawned, follow the path and move along the map. It can be "basic" or "advanced".