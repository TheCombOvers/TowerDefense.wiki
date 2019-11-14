# Class Diagram

![](https://bju-my.sharepoint.com/personal/ayerk481_students_bju_edu/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fayerk481%5Fstudents%5Fbju%5Fedu%2FDocuments%2FIMG%5F3374%2Ejpg&parent=%2Fpersonal%2Fayerk481%5Fstudents%5Fbju%5Fedu%2FDocuments)

## Game
Overseer of the game model. It holds the key variables and methods that are essential to the game. <br>
int waveTotal; // number of waves required to win the game
int currentWave; // wave player is currently on
bool isWaveOver; // indicates if a wave has been disabled
int waveProgress; // number of enemies left in the wave
int money; // amount of money player has
int score; // points awarded to player
Map map; // the map that the player selected from the menu screen
List<Timer> gameTimers; // all the timers in the model
List<Turret> currentTurrets; // list of turrets currently on the screen
Timer nextWaveTimer; // timer to start the next wave
Spawner spawner; // a class that spawns enemies

LoadGame() // loads the game to the saved state
NewGame() // creates a new game
NextWave() // tells the spawner to spawn the next wave
Pause() // stops all timers running in the game
SaveGame() // saves the state of the game

## Spawner
Handles the spawning of enemy waves.
List<Enemy> enemies // list of the enemies on screen
Timer spawnRate // spawns an enemy every tick

Spawn() // spawns an enemy

## Map
It contains the data for the map.
Image map; // the image of the specified map
List<int[]> Coords; // x and y coords of turns in the path
public int mapID; // 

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
Image image;
int rewardMoney;
int rewardScore;
double health;
double speed;
string type;
double pathProgress;
double posX;
double posY;
Timer updatePosTimer;

abstract Initialize() // sets the values of the enemy
UpdatePos()
CheckCoords(List<int[]> path)
Pause(Timer timer)
TakeDamage(double amt)

## Aircraft
An Enemy subclass for "air" units. These, when spawned, follow the overall path direction and move across or down the screen. It can be "basic" or "advanced".

Initialize() // sets the values of the enemy

## Boss
An Enemy subclass for "boss" units. It can be of type "air" or "ground" and follow the path accordingly.

Initialize() // sets the values of the enemy

## Infantry
An Enemy subclass for "ground" units. These, when spawned, follow the path and move along the map. It can be "basic" or "advanced".

Initialize() // sets the values of the enemy

## Vehicle
An Enemy subclass for "ground" units. These, when spawned, follow the path and move along the map. It can be "basic" or "advanced".

Initialize() // sets the values of the enemy