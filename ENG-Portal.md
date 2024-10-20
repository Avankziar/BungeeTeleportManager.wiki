Besides warps and homes, portals are classic teleport options. Unlike warps and homes, however, no command is executed to teleport to the respective destination points. Therefore, it takes a little more effort to create portals. I'll add that portals are also written so that theoretically players can create and set portals. However, on like warps, this can also be left to admins only.

[[Commands|ENG-Command#portal]]

| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|Yes|
|Mysql-based|Yes|
|Per Config disableable|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses forbidden lists|Yes|
|Can use secure teleport|No|
|Uses AccessPermission|No|
|Externally Listenable Event|Yes|

### Advanced
Portals contain many setting options, which are as follows:
* Names
* Owner => If there should be no owner, simply set **null** (As word, not number).
* Permission
* Access type (Open, Closed)
* Members
* Banned players (Blacklist)
* Category
* Triggerblock => material, which triggers the teleport in the portal
* Price per use => Price you pay when teleporting. Maximum price can be set by config.
* Throwback => The strength with which players are thrown away from the portal, if he is not allowed to use the portal or it is not set correctly.
* ProtectionRadius => Protection radius, in which no entity can explode and water and lava cannot run.
* Sound => Sound that should be played during the portal teleport.
* SoundCategory => The SoundCategory of the sound that is played during the portal teleport.
* DefaultCooldown => The usage cooldown that applies to this portal if no cooldown is specified by the config.
* TargetTyp => The definition of where the portal should teleport.
* TargetInformation => The additional information for the target teleport.
* PostTeleportMessage => The message that you get after the teleport.
* AccessDenialMessage => The message that you get when access is denied. (But not for all)
* PostTeleportExecutorCommand => The value *PLAYER* or *CONSOLE* that determines what the PostTeleportCommand is executed as.
* PostTeleportExecutionCommand => The PostTeleportCommand itself, aka the command that should be executed when the teleport is completed.
* First corner point of the portal
* Second corner point of the portal
* Own starting point => The point where you come out if the portal is the destination of another portal.

### Create portal
To create a portal, first use the **/portalmode** command. This puts you in the mode to create the 2 corner points, left and right click. If both are set, you can now create the portal using the clickable message. After that you should edit all other properties of the portal, more about this in the commands.

### Set portal target
To set a portal target the command **/portalsettarget** is used.<br>
The first argument is the portal where the target will be set. The next argument is a selection of possible target types, which are:
* BACK > Teleports the player to his back location.
* DEATHBACK > Teleports the player to his death backlocation. If he does not die first, this teleport is not possible.
* COMMAND > Executes a command. If the command does not execute a teleport, the player will be thrown back from the portal.
* FIRSTSPAWN > Teleports the player to the FirstSpawn of the server that was specified. (If this is available)
* HOME > Teleports the player to his Home, which was specified. (If it exists, or if none is specified, the prioritized home of each player).
* LOCATION > Teleports the player to the location that was "specified". If a location was specified on another server, the /portalupdate command must be executed on the server where the portal is located, otherwise the portal will not have noticed the change.
* PORTAL > Teleports the player to the specified portal, whose own exit point is chosen.
* RANDOMTELEPORT > Teleports the player to the random teleport that was specified. (If this is available).
* RESPAWN > Teleports the player to the respawn specified. (If this is present).
* SAVEPOINT > Teleportiert den Spieler zu dem SavePoint des Spieler, welcher angegeben wurde. (Falls dieser vorhanden ist, falls keiner angegeben wurde, wird der letzte SavePoint des Spielers genutzt.).
* WARP > Teleportiert den Spieler zu dem Warp, welcher angegeben wurde. (If this is available).

If BACK, DEATHBACK and LOCATION are selected, no additional argument must be specified.<br>
For PORTAL, WARP, FIRSTSPAWn and RESPAWN another additional argument must be specified, which determines the destination portal/warp etc..<br>
For HOME, SAVEPOINT and RANDOMTELEPORT another additional argument can be given, but if not the player's own prioritized Home, the last SavePoint or the default RandomTeleport is taken.<br>
COMMAND must have at least 1 additional argument, but there can be an unlimited number of arguments, depending on how long the command is. Remember, the / must not be in front of it! Means for example "/warp spawn" becomes "warp spawn". (But it is smarter to use the WARP mechanics instead of a warp command.

Remember, all changes of a portal on a server, where the portal is NOT located, must be updated on the server where the portal is located via /portalupdate!

# PostTeleportMessage
After the teleport you can send a message to the player. With this message you can use several replacers, among them:
* %player% : player name which uses the portal 
* %portalname% : portal name which is used. 
* %price% : price paid for using the portal (provided you are not owner, member or have BypassPerm 
* %cooldown% : The time until you can use the portal again in dd.MM.yyyy-HH:mm:ss format. 
* %category% : The category of the portal
* %permission% : The permission of the portal

But attention. PostTeleportMessage can only be used with the target types FIRSTSPAWN, RESPAWN, HOME, PORTAL, LOCATION, SAVEPOINT and WARP. BACK, DEATHBACK, COMMAND and RANDOMTELEPORT are not involved in this message output due to their nature of function.

# AccessDenialMessage
AccessDenialMessage, is the adjustable message which will be sent in different situations to the player who cannot use the portal if it is set.
Replacers are:
* %player% : player name
* %portalname% : portal name

It is sent when:
* the player is blacklisted.
* the player does not have the portal mission, and is not an owner and/or has BypassPerm.
* the portal is closed, as well as no owner, no member is and/or BypassPerm has.
* HOME: the accessed Home does not exist for the player.
* PORTAL: for all PORTAL mechanics AccessDenialMessage, the one taken from the CONTROLLED portal, not from the one being used.
* PORTAL: the controlled portal the player there is blacklisted, as well as not being an owner and/or having BypassPerm.
* PORTAL: the player does not have the set permission from the controlled portal, as well as is no owner and/or has BypassPerm.
* PORTAL: the controlled portal is closed, as well as no owner is and/or has BypassPerm.
* RANDOMTELEPORT: the accessed random teleport has a permission that the player does not have.
* RANDOMTELEPORT: if the random teleport could not be gated. (It was not safe, world does not exist, etc.).
* WARP: All the following WARP AccessDenialMessage can appear as long as you don't own the warp or you don't have a BypassPerm and ...
* WARP: the player is blacklisted.
* WARP: the player does not own the permission of the warp.
* WARP: the warp is hidden and the player is not a member of the warp.
It will not be sent if:
* the player is in Cooldown on the portal.
* the ForbiddenList prohibits the use of the portals.
* the player has too many portals (he would have to delete portals first)
* the player doesn't have enough money to use it (In case the use of the portal costs money AND in the config.yml is UseVault: true)
* PORTAL: the accessed portal, its starting point is not set.
* SAVEPOINT: the controlled SavePoint does not exist.
* WARP: the controlled warp does not exist.