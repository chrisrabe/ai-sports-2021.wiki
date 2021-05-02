# Finals Tracker

## Abstract
Optimises the game_state tracking helpers for the finals. Significant optimisations.

## Default Properties
Properties that come with the game_state by default

|Property|Type|Description|
|:----|:----|:----|
|agentState|dict|Information about the agents|
|entities|array|Items and objects within the game map|
|world|dict|Information about the size of the game map|
|connection|dict|Information about your agent's connection with game server|

## Initial game state updates
All game state updates done on `update` in finals_tracker.

### Tracked player properties
|Property|Type|Description|
|:----|:----|:----|
|player_id|str|ID of the player|
|player_inv_bombs|number|Current ammo of the player|
|player_pos|tuple[int,int]|Coordinates of the player within the game map|
|player_health|int|Health of the current player|
|player_diameter|int|Diameter radius of the player|
|player_is_invulnerable|bool|True if the player has invulnerability|
|player_on_bomb|bool|True if player is standing on a bomb|

### Tracked enemy properties

|Property|Type|Description|
|:----|:----|:----|
|enemy_id|str|ID of the enemy|
|enemy_inv_bombs|number|Current ammo of the enemy|
|enemy_pos|tuple[int,int]|Coordinates of the enemy within the game map|
|enemy_health|int|Health of the current enemy|
|enemy_diameter|int|Diameter radius of the enemy|
|enemy_is_invulnerable|bool|True if the enemy has invulnerability|
|enemy_on_bomb|bool|True if the enemy is standing on the bomb|
|enemy_near_bomb|bool|True if the enemy is standing next (orthogonal) to a bomb|

## Tracked pickup properties
|Property|Type|Description|
|:----|:----|:----|
|ammo_list|array[Entity]|Array of of the ammo|
|powerup_list|array[Entity]|Array of the powerup|
|pickup_list|array[Entity]|Array of any pickable item|

## Tracked bomb information

|Property|Type|Description|
|:----|:----|:----|
|own_active_bombs|array[Bomb]|Array of player's bombs on the map|
|hazard_zones|array[(x,y)]|Array of tiles. Represents future blast areas. Includes all blast areas of enemy and player's bomb with only 2 ticks left|
|detonation_zones|array[(x,y)]|Represents future blast areas for our bombs. Used for checking valid detonation.|
|all_hazard_zones|array[(x,y)]|Array of tiles. Represents all future blast areas - ignores who owns it.|

## Tracked map information

|Property|Type|Description|
|:----|:----|:----|
|wall_blocks|array[Entity]|Array of metal tiles that are metal or blast|
|destroyable_blocks|array[Entity]|Array of wood and ore blocks|
|blast_blocks|array[Entity]|Array of blast blocks|

## Zoning game state updates

## Special Properties
|Property|Type|Description|
|:----|:----|:----|
|detonation_target|(x,y)|Coordinates that will be manually detonated in the next tick. Used in client|
|tick|number|Current tick number of the game|
|tell_enemy_gtfo|bool|True if the player had been staring at the enemy for too long|
|clear_path_to_enemy|bool|True if the player can navigate to the enemy|