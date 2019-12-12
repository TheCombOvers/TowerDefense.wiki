# Class Diagram

![](https://github.com/TheCombOvers/TowerDefense/blob/master/ClassDiagram.png)

## Game
Overseer of the game model. It holds the key variables and methods that are essential to the game. <br>
int difficulty; // number of waves required to win the game <br>
int currentWave; // the wave the player is currently on. used for game gui.<br>
bool isWaveOver; // boolean to see if the wave is finished<br>
static bool cheatMode; // boolean to determine if the player loses lives and starting money amount<br>
int waveProgress; // the wave the player is on. used for game logic.<br>
static int money; // player's money<br>
int score; // player's score<br>
static int lives; // player's lives<br>
bool gameOver; // boolean to determine if game is over.<br>
static Map map; // Map object used to determine the gui map and virtual path<br>
List<Turret> currentTurrets = new List<Turret>(); // list of turrets  currently on the screen<br>
List<Enemy> currentEnemies = new List<Enemy>();  // list of enemies currently on the field<br>
Spawner spawner; // spawner object used to create enemy instances.<br>
Action<Enemy> addEnemy; // delegate used by spawner to add an enemy virtually and to gui<br>
Action<Enemy, bool> removeEnemy; // delegate used by spawner to remove an enemy virtually and from gui<br>
 <br>
LoadGame() // loads the game to the saved state <br>
UpdateModel() // updates all the turrets and enemies <br>
TakeLife() // decrements lives <br>
NextWave() // tells the spawner to spawn the next wave <br>
SaveGame() // saves the state of the game <br>

## Spawner
Handles the spawning of enemy waves. <br>
static List<Enemy> enemies = new List<Enemy>(); // list of the spawned enemies<br>
static Action<Enemy, bool> Remove; // the gui delegate to remove enemies<br>
static int[] count; // the number of units to spawn separated into two types<br>
static string[] types; // the two types of units to spawn<br>
static event EventHandler<Enemy> DisplayWave; // gui event to spawn enemies<br>

Spawn() // spawns an enemy <br>
GenerateEnemy() // returns an enemy object and decrements the count<br>
int[] DetermineWaveNumbers(int wave) // evaluates the count values based off the wave and returns an array with the count<br>
string[] DetermineWave(int wave, int[] count) // evaluates the types values based off the wave and returns an array with the types<br>
RemoveEnemy(Enemy enemy, bool isKill) // calls the gui remove delegate <br>

## Map
It contains the data for the map.
enum Direction { RIGHT, LEFT, UP, DOWN }; // stores the direction for the path intersection <br>
static List<List<Intersection>> pathways = new List<List<Intersection>>(); // list of map paths <br>
static List<Intersection> coords; // the selected path <br>
int mapID; // the selection of map <br>

## Turret
Abstract Parent class that contains the core methods and variables for the turrets. <br>
int cost; // the cost of the turret<br>
double damage; // the damage value of the turret<br>
double range; // the range value of the turret<br>
string type; // the type of the turret<br>
double fireRate; // the firerate value of the turret<br>
double fireTime; // the reload time of the turret<br>
bool firstShot = true; // the starting shot boolean of the turret<br>
double xPos; // the x position of the turret<br>
double yPos; // the y position of the turret<br>
int imageID; // the image index for the type of turret<br>
int imageIndex; // the index of the turret's gui twin<br>
int upgradeLvl = 1; // the current upgrade level of the turret<br>
int upCost; // the upgrade cost of the turret<br>
static event EventHandler<int> RotateTurret; // the gui rotate turret event<br>
static event EventHandler<string> PlaySound; // the gui sound event for turret firing<br>
static Action<string, int, bool> ChangeImage; // the gui event that animates turret firing <br>

Attack(Enemy e) // searches for an enemy in range and points to it. plays sound and animates muzzle flash when firing. <br><br>
DetectEnemy(List<Enemy> enemies) // calculates the distance between the turret and the enemies. if the enemy is within range and furthest along the path, then it returns that enemy. <br><br>
double CalculateDistance(double xPos, double yPos, double posX, double posY) // calculates the distance between two x and y coordinates and returns it. <br><br>
int CalculateRotation(double xPos, double yPos, double posX, double posY) // calculates the angle between two x and y coordinates and returns it. <br><br>
Upgrade() // increases the turret's damage and upgrade cost values. <br>

## Flak
Turret subclass that can only attack "air" enemies. //  <br>
  <br>
static Flak MakeFlak(double x, double y, int index) // takes the x and y coordinates of its gui counterpart as well as the gui's list index and returns a default flak object. <br>

Attack(List<Enemy> enemies) // takes a list of enemy objects, checks to see if it is in range, checks to see if it is a ground or air unit, and then deals damage to it at a set interval. Calls parent attack method. <br>

## Laser
Turret subclass that can attack "air" and "ground" enemies. //  <br>
static Laser MakeLaser(double x, double y, int index) // takes the x and y coordinates of its gui counterpart as well as the gui's list index and returns a default laserobject. <br>

Attack(List<Enemy> enemies) // takes a list of enemy objects, checks to see if it is in range, checks to see if it is a ground or air unit, and then deals damage to it at a set interval. Calls parent attack method. <br>

## MachineGun
Turret subclass that can only attack "ground" enemies. //  <br>
  <br>
static MachineGun MakeMachineGun(double x, double y, int index) // takes the x and y coordinates of its gui counterpart as well as the gui's list index and returns a default machinegun object. <br>

Attack(List<Enemy> enemies) // takes a list of enemy objects, checks to see if it is in range, checks to see if it is a ground or air unit, and then deals damage to it at a set interval. Calls parent attack method. <br>

## Mortar
Turret subclass that can only attack "ground" enemies. Does "splash" damage. //  <br>
  <br>
static Mortar MakeMortar(double x, double y, int index) // takes the x and y coordinates of its gui counterpart as well as the gui's list index and returns a default mortar object. <br>

Attack(List<Enemy> enemies) // takes a list of enemy objects, checks to see if it is in range, checks to see if it is a ground or air unit, and then deals damage to enemies within a small range at a set interval. Calls parent attack method. <br>
        

## Stun
Turret subclass that can attack "air" and "ground" enemies. Does the "stun" effect. //  <br>
  <br>
static Stun MakeStun(double x, double y, int index) // takes the x and y coordinates of its gui counterpart as well as the gui's list index and returns a default stun object.
<br>
Attack(List<Enemy> enemies) // takes a list of enemy objects, checks to see if it is in range, checks to see if it is a ground or air unit, and then deals damage to it as well as sets the enemy's stun value at a set interval. Calls parent attack method. <br>
        

## Tesla
Turret subclass that can only attack "ground" enemies. It can damage multiple enemies at once. //  <br>
  <br>
static Tesla MakeTesla(double x, double y, int index) // takes the x and y coordinates of its gui counterpart as well as the gui's list index and returns a default tesla object.
 <br>

Attack(List<Enemy> enemies) // takes a list of enemy objects, checks to see if any are in range, checks to see if they are ground or air units, and then deals damage to all of them at a set interval. Calls parent attack method. <br><br>
List<Enemy> DetectEnemies(List<Enemy> enemies) // calculates the distance between the turret and the enemies. if the enemy is within range, then it adds the enemy to a list and returns the list. <br>

## Enemy
Abstract Parent class that contains the core methods and variables for the enemies.  <br>
int rewardMoney; // amount of money given upon death <br>
int rewardScore; // amount of score given upon death <br>
double health; // the health of the enemy<br>
double speed; // the speed of the enemy<br>
int stunned; // the stun value on the enemy. defaults to 0<br>
string type; // the type of enemy<br>
int pathProgress; // the position within the map path<br>
double posX; // the x position of the enemy<br>
double posY; // the y position of the enemy<br>
int imageID; // the reference used to determine what image file to use<br>
int imageIndex; // the reference for the gui enemy list<br>
static event EventHandler<int> RotateEnemy; // gui event to rotate the enemy<br>

UpdatePos() // changes the x or y position of the enemy based off the CheckCoords direction. doesn't move if stun value is > 0.  <br><br>
CheckCoords(List<int[]> path) // checks the enemy position compared to the given map path. tells the updatePos whether to modify the x or y coord of the enemy. when the enemy position is close to the path change, it sets the speed to + or - and returns a string that says x or y. For example, if speed is negative and it returns 'x', then the sprite will move to the left. Calls game takelife method and spawner remove method if the enemy gets to the end of the path. returns a point on the path.  <br><br>
TakeDamage(double amt) // decrements enemy health by an amount  <br>

## Aircraft
An Enemy subclass for "air" units. These, when spawned, follow the overall path direction and move across or down the screen. It can be "basic" or "advanced".
  <br>
static Aircraft MakeAircraft(string type) // receives a string and returns a default aircraft object based off the string <br>

## Boss
An Enemy subclass for "boss" units. It can be of type "air" or "ground" and follow the path accordingly.
  <br>
static Boss MakeBoss(string type) // receives a string and returns a default boss object based off the string <br>


## Infantry
An Enemy subclass for "ground" units. These, when spawned, follow the path and move along the map. It can be "basic" or "advanced".
  <br>
static Infantry MakeInfantry(string type) // receives a string and returns a default infantry object based off the string <br>


## Vehicle
An Enemy subclass for "ground" units. These, when spawned, follow the path and move along the map. It can be "basic" or "advanced".
  <br>
static Vehicle MakeVehicle(string type) // receives a string and returns a default vehicle object based off the string <br>