Deathzone is an ingame defined space by two corner points. It is therefore not a directly usable command to teleport. This mechanic is for the resurrection/respawn of the player in case of his death. More about this below.

| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|Yes|
|Per Config disableable|Yes|
|Gives effects before and after teleport|No|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|No|
|Access to Economy|No|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|No|
|Can use secure teleport|No|
|Uses AccessPermission|No|
|Externally Listenable Event|No|

# Creating a death zone
To create a death zone correctly, you first have to look at the **config_respawn** file. There you will find the *DeathFlowChart* path.<br>
There you create a new subpath. This name *DeathFlowChart.<Name>* is important later. In this subpath you can now declare a sequence of things. This sequence determines how the later death zone acts. See below for the possible variables.

## Example:
We assume that a DeathZone has been created:<br>
`/deathzonecreate <name> <config path> <category> <subcategory>` => */deathzonecreate spawn Spawn Normal Normal*<br>
`/deathzonesetpriority <name> <priority>` => */deathzonesetpriority spawn 100* (priority is processed in descending order)<br>
We also assume that the following config_respawn.yml settings have been adopted:<br>
`Use.BTMRespawn` => **true**<br>
`Use.PreferSimpleRespawnMechanic` => **false**
```
DeathFlowChart:
Spawn:
- SAVEPOINT_NEWEST
- RESPAWN_CLOSEST
- FIRSTSPAWN
```
In this example, the DeathZone would **spawn** the following upon death of the player. Provided that the player died within the boundaries of the DeathZone.<br>
The config_respawn.yml setting has already determined that the BTM respawn mechanics are used and that the DeathFlowChart should be used. The DeathZone *spawn* is linked to the DeathFlowChart *spawn*.<br>
This means that the **most recent save point** is looked for first.<br>
If this is not available, the **nearest respawn** is looked for.<br>
If this is not available either, the **server's own first spawn** is looked for.<br>
We assume this exists. The player is then teleported there after being revived.

# Advanced
For all plugin users, if you have already set everything with Deathzone, FirstSpawn and Respawn, you can use the command **/deathzonesimulatedeath** to test your setting and thus reproduce a simulated death.

## Procedure
We assume a player A dies. BTM will now go through the [**config_respawn.yml**, link missing] to figure out how to respawn the player.
1. if **Use.BTMRespawn** is **false** then the normal vanilla respawn is used. If **true** it continues in the list.
2. if **Use.PreferSimpleRespawnMechanic** is **true** then **Use.SimpleRespawnMechanic.RespawnAt** is used. This is simplified version and here is also no deathzone queried. Means, this would be the internally server-spreading single solution.
3. **Use.PreferSimpleRespawnMechanic** **false**, so it is looked whether at the place of death one or more Deathzone were. If not, the simplified solution is used again. However, if one or more deathzones are present, the highest priority is checked. If several deathzones have the same priority (which is not recommended), then the deathzone that was created first is used. 4.
The deathzone is now found and loaded. Now the deathzone is used to find out which of the ConfigPaths **DeathFlowChart.<Name>** is used. An unlimited sequence of SavePoint, FirstSpawn or Respawn can be taken with different functions, more below.
5. Provided the resurrection point can now be loaded, the player will be resurrected there when he resurrects. If the respective resurrection point cannot be loaded, the next one in line is tried. If all registered ones do not work, Vanilla is revived.

## Possible variables
* SAVEPOINT_NEWEST => Controls the latest savepoint of the player.
* SAVEPOINT:Name => Controls the SavePoint <name> of the player.
* FIRSTSPAWN => Controls the FirstSpawn spawn of the server where the player is located.
* FIRSTSPAWN:ServerName => Controls the firstspawn of the server <name>.
* RESPAWN_CLOSEST => Controls the closest respawn.
* RESPAWN_FARTHEST => Controls the farthest respawn.
* RESPAWN_HIGHSTPRIO => Controls the respawn with the highest priority.
* RESPAWN_LOWESTPRIO => Controls the respawn with the lowest priority.
* RESPAWN:Name => Controls the respawn <name>.