# Class Diagram

![](https://bju-my.sharepoint.com/personal/ayerk481_students_bju_edu/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fayerk481%5Fstudents%5Fbju%5Fedu%2FDocuments%2FIMG%5F3374%2Ejpg&parent=%2Fpersonal%2Fayerk481%5Fstudents%5Fbju%5Fedu%2FDocuments)

## Game
Overseer of the game model. It holds the key variables and methods that are essential to the game. <br>
int waveTotal; // number of waves required to win the game <br>
int currentWave; // wave player is currently on <br>
bool isWaveOver; // indicates if a wave has been disabled <br>
int waveProgress; // number of enemies left in the wave <br>
int money; // amount of money player has <br>
int score; // points awarded to player <br>
Map map; // the map that the player selected from the menu screen <br>
List<Timer> gameTimers; // all the timers in the model <br>
List<Turret> currentTurrets; // list of turrets currently on the screen <br>
Timer nextWaveTimer; // timer to start the next wave <br>
Spawner spawner; // a class that spawns enemies <br>
 <br>
LoadGame() // loads the game to the saved state <br>
NewGame() // creates a new game <br>
NextWave() // tells the spawner to spawn the next wave <br>
Pause() // stops all timers running in the game <br>
SaveGame() // saves the state of the game <br>

## Spawner
Handles the spawning of enemy waves. <br>
List<Enemy> enemies // list of the enemies on screen <br>
Timer spawnRate // spawns an enemy every tick <br>

Spawn() // spawns an enemy <br>

## Map
It contains the data for the map.
Image map; // the image of the specified map <br>
List<int[]> Coords; // x and y coords of turns in the path <br>
public int mapID; //  <br>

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