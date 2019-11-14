# Class Diagram

![](https://github.com/TheCombOvers/TowerDefense/blob/master/IMG_3374.jpg)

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
Abstract Parent class that contains the core methods and variables for the turrets. <br>
Image image; //  <br>
int cost; //  <br>
double damage; //  <br>
string type; //  <br>
Timer fireRate; //  <br>
int xPos; //  <br>
int yPos; //  <br>

abstract Initialize() //  <br>
Attack(Enemy e) //  <br>
DetectEnemy(List<Enemy> enemies) //  <br>

## Flak
Turret subclass that can only attack "air" enemies. //  <br>
  <br>
Initialize() // sets the values of the turret

## Laser
Turret subclass that can attack "air" and "ground" enemies. //  <br>
  <br>
Initialize() // sets the values of the turret

## MachineGun
Turret subclass that can only attack "ground" enemies. //  <br>
  <br>
Initialize() // sets the values of the turret

## Mortar
Turret subclass that can only attack "ground" enemies. Does "splash" damage. //  <br>
  <br>
Initialize() // sets the values of the turret

## Stun
Turret subclass that can attack "air" and "ground" enemies. Does the "stun" effect. //  <br>
  <br>
Initialize() // sets the values of the turret

## Tesla
Turret subclass that can only attack "ground" enemies. It can damage multiple enemies at once. //  <br>
  <br>
Initialize() // sets the values of the turret

## Enemy
Abstract Parent class that contains the core methods and variables for the enemies. //  <br>
Image image; //  <br>
int rewardMoney; //  <br>
int rewardScore; //  <br>
double health; //  <br>
double speed; //  <br>
string type; //  <br>
double pathProgress; //  <br>
double posX; //  <br>
double posY; //  <br>
Timer updatePosTimer; //  <br>

abstract Initialize() // sets the values of the enemy <br>
UpdatePos() //  <br>
CheckCoords(List<int[]> path) //  <br>
Pause(Timer timer) //  <br>
TakeDamage(double amt) //  <br>

## Aircraft
An Enemy subclass for "air" units. These, when spawned, follow the overall path direction and move across or down the screen. It can be "basic" or "advanced".
  <br>
Initialize() // sets the values of the enemy

## Boss
An Enemy subclass for "boss" units. It can be of type "air" or "ground" and follow the path accordingly.
  <br>
Initialize() // sets the values of the enemy

## Infantry
An Enemy subclass for "ground" units. These, when spawned, follow the path and move along the map. It can be "basic" or "advanced".
  <br>
Initialize() // sets the values of the enemy

## Vehicle
An Enemy subclass for "ground" units. These, when spawned, follow the path and move along the map. It can be "basic" or "advanced".
  <br>
Initialize() // sets the values of the enemy