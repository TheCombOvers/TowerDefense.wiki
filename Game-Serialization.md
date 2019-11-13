# Game Serialization
The file for storing the level information will have each of these types of information (unless otherwise specified)
* The map ID for the map that they were playing on (MAPID)
* What wave they were on (WAVENUM)
* If that wave was in progress or about to start (ISWAVEOVER)
* How many enemies are left (WAVEPROG)
* The players current score and money (SCORE, MONEY)
* The enemies currently spawned in the game (The entries between ENEMIES and TURRETS)
* With the enemies type (TYPE), x coordinates, (XPOS), y coordinates (YPOS), and their health (HEALTH)
* If there are no enemies then ENEMIES and that section will be omitted
* The Turrets the player currently has on the field (Between TURRETS and END) 
* If there are no turrets then TURRETS and the that section will be omited
* With their type (TYPE), x grid coordinates, (XGRIDPOS), y grid coordinates (YGRIDPOS)
* 
The generic example is as follows:

NG	; int, int, int, int, int, int, string 
	MAPID,WAVENUM,WAVEPROG,SCORE,MONEY,WAVETOT,ISWAVEOVER	
        ; Second line will always have this information and be one line
	ENEMIES                 ; third line will always be ENEMIES if there are any	
	; string, int, int, int	
	TYPE,XPOS,YPOS, HEALTH	; Next line will always be the beginning of the enemies when there are enemies
	TYPE,XPOS,YPOS, HEALTH					
	TYPE,XPOS,YPOS, HEALTH					
	TYPE,XPOS,YPOS, HEALTH
	TURRETS                 ; Then The next line will be Turrets
	; string, int, int      ; If there are no turrets it will be END
	TYPE,XGRIDPOS,YGRIDPOS 	
	TYPE,XGRIDPOS,YGRIDPOS	
	TYPE,XGRIDPOS,YGRIDPOS
	TYPE,XGRIDPOS,YGRIDPOS
END
Example:
NG	
	1,5,3,700,200,20,false						
	ENEMIES						
	infantry,2,4,13						
	vehicle,6,2,13														
	TURRETS
	mortar,2,3	
	stun,7,5	
	tesla,3,5
END
	