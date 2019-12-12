# Class Diagram

![](https://github.com/TheCombOvers/TowerDefense/blob/master/ClassDiagram.png)

## Game
Overseer of the game model. It holds the key variables and methods that are essential to the game. <br>
int difficulty; // number of waves required to win the game
int currentWave; // the wave the player is currently on. used for game gui.
bool isWaveOver; // boolean to see if the wave is finished
static bool cheatMode; // boolean to determine if the player loses lives and starting money amount
int waveProgress; // the wave the player is on. used for game logic.
static int money; // player's money
int score; // player's score
static int lives; // player's lives
bool gameOver; // boolean to determine if game is over.
static Map map; // Map object used to determine the gui map and virtual path
List<Turret> currentTurrets = new List<Turret>(); // list of turrets  currently on the screen
List<Enemy> currentEnemies = new List<Enemy>();  // list of enemies currently on the field
Spawner spawner; // spawner object used to create enemy instances.
Action<Enemy> addEnemy; // delegate used by spawner to add an enemy virtually and to gui
Action<Enemy, bool> removeEnemy; // delegate used by spawner to remove an enemy virtually and from gui
 <br>
LoadGame() // loads the game to the saved state <br>
UpdateModel() // updates all the turrets and enemies <br>
TakeLife() // decrements lives <br>
NextWave() // tells the spawner to spawn the next wave <br>
SaveGame() // saves the state of the game <br>

## Spawner
Handles the spawning of enemy waves. <br>
List<Enemy> enemies // list of the enemies on screen <br>
double spawnRate // spawns an enemy every tick <br>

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
double fireRate; //  <br>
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
double updatePosRate; //  <br>

abstract Initialize() // sets the values of the enemy <br>
UpdatePos() //  <br>
CheckCoords(List<int[]> path) //  <br>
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