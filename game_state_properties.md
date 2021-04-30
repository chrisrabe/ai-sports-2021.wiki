# Game State Properties

## Abstract
Lookup table for all game state properties, data types and description

## Default Properties
Properties that come with the game_state by default

|Property|Type|Description|
|:----|:----|:----|
|agentState|dict|Information about the agents|
|entities|array|Items and objects within the game map|
|world|dict|Information about the size of the game map|
|connection|dict|Information about your agent's connection with game server|


## Tracked player properties
|Property|Type|Description|
|:----|:----|:----|
|player_id|str|ID of the player|
|player_inv_bombs|number|Current ammo of the player|
|player_pos|tuple[int,int]|Coordinates of the player within the game map|
|player_health|int|Health of the current player|
|player_diameter|int|Diameter radius of the player|
|player_is_invulnerable|bool|True if the player has invulnerability|
|player_on_bomb|bool|True if player is standing on a bomb|

## Tracked enemy properties

|Property|Type|Description|
|:----|:----|:----|
|enemy_id|str|ID of the enemy|
|enemy_inv_bombs|number|Current ammo of the enemy|
|enemy_pos|tuple[int,int]|Coordinates of the enemy within the game map|
|enemy_health|int|Health of the current enemy|
|enemy_diameter|int|Diameter radius of the enemy|
|enemy_is_invulnerable|bool|True if the enemy has invulnerability|
|enemy_on_bomb|bool|True if the enemy is standing on the bomb|
|enemy_obj|ValueMapObject|Object representing the enemy to use in the value map|
|enemy_near_bomb|bool|True if the enemy is standing next (orthogonal) to a bomb|
|enemy_immediate_trapped|bool| True if the enemy is trapped between entites AND the player is one of those entities|
|enemy_onestep_trapped|bool| True if the enemy will be hit by a bomb placed at player location AND enemy cannot escape in next move|
## Tracked pickup properties

|Property|Type|Description|
|:----|:----|:----|
|ammo_list|array[tuple[int,int]]|Array of (x,y) coordinates of the ammo|
|powerup_list|array[tuple[int,int]]|Array of (x,y) coordinates of the powerup|
|pickup_list|array[tuple[int,int]]|Array of (x,y) coordinates of the any pickable item|
|dangerous_pickups|array[tuple[int,int]]|Array of (x,y) coordinates of any pickups that have < 2 tiles open to them|

## Tracked bomb information

|Property|Type|Description|
|:----|:----|:----|
|own_active_bombs|array[Bomb]|Array of player's bombs on the map|
|enemy_active_bombs|array[Bomb]|Array of enemy's bombs on the map|
|all_active_bombs|array[Bomb]|Array of all active bombs in the map|
|hazard_zones|array[(x,y)]|Array of tiles. Represents future blast areas. Includes all blast areas of enemy and player's bomb with only 2 ticks left|
|detonation_zones|array[(x,y)]|Represents future blast areas for our bombs. Used for checking valid detonation.|
|safe_zones|array[(x,y)]|Represents all the safe tiles from the blast zones|
|all_hazard_zones|array[(x,y)]|Array of tiles. Represents all future blast areas - ignores who owns it.|

## Tracked map information

|Property|Type|Description|
|:----|:----|:----|
|blast_blocks|array[Entity]|Array of blast tiles in the map|
|ore_blocks|array[Entity]|Array of ore tiles in the map|
|wood_blocks|array[Entity]|Array of wood tiles in the map|
|metal_blocks|array[Entity]|Array of metal tiles in the map|
|wall_blocks|array[Entity]|Array of metal tiles that are ore, wood, metal or blast|
|destroyable_blocks|array[Entity]|Array of wood and ore blocks|
|non_wall_blocks|array[ValueMapObject]|Array of non-wall-blocks like ammo, empty tiles, agents and powerup|
|pinch_points|array[(x,y)]|Represents areas where player or enemy can be trapped in. E.g. hallways or potential trapping tiles|

## Special Properties
|Property|Type|Description|
|:----|:----|:----|
|detonation_target|(x,y)|Coordinates that will be manually detonated in the next tick. Used in client|
|tick|number|Current tick number of the game|
|tell_enemy_gtfo|bool|True if the player had been staring at the enemy for too long|
|clear_path_to_enemy|bool|True if the player can navigate to the enemy|

## Custom data types
```
Bomb {
   coord: (x, y)
   expires: number,
   blast_diameter: number
}
```

```
ValueMapObject {
   loc: (x, y)
   type: string
}
```