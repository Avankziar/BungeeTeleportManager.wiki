Welcome to the Wiki of BungeeTeleportManager (BTM)!

# Description
BTM is meant as a plugin which takes care of all variants of teleport, server internal and external (bungeecord).<br>
Thereby it distinguishes after the most different mechanics, which pursue in each case another thought. More under Mechanics.

# Features
BTM offer beside the normal Homes, Tpa/Tp and Warps also the possibility of the CustomTeleport. This is an API for other plugins to teleport players across servers without having to worry much about it. At the same time this possibility binds the external plugins to the back mechanics. In addition, there is Deathback as well as many other planned features.

# CommandTree
The CommandTree is a separate mechanism that allows the plugin to make every command and permission changeable. The corresponding yml is commands.yml. Everything will be changed there, but keep in mind that it needs a server start to make the changes effective!
This mechanic also makes it possible that e.g. for homes and warps the names are made tabable individually for each player. At the same time commands will not be shown if you don't have the permission for them.

# Mechanics
All mechanics, except Back and Deathback, and their commands can be disabled by config. Means, even OPs have no access to them.<br>
Furthermore all mechanics are equipped with a before and after "GiveEffect" method, which can be deactivated by Config of course.
Also all mechanics have an adjustable delay, when one is teleported. Per Bypass Permission this can be bypassed, however the minimum Cooldown is set to 25 milliseconds, this is therefore set up so that the server has at least 1 tick to be able to react.<br>.
If an economy system and Vault are set, you can claim money for all but Deathback and Tp (Tpa works!). However, ONLY for warps a confirmation is requested!<br>
Another setting option are PermissionsLevel as well as their clusters. More about this here (link is still missing)<br>
Finally there are the forbidden lists. See for it here! (Link is still missing)<br>
To go to the beginning of the config, click here! (Link is still missing)<br>

## Back
This mechanic is the ability to return to your last location from where you last teleported. So it is a direct support from the server for the players. Each player can have only one back.
|Description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|Yes|
|Per Config disableable|Partial, only Commands are deactivated|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|Yes|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|Yes|

## Deathback
Deathback is the ability to have the player return to their death spot after death. Please note, if no effects are set, the player may die again when using the command (Lava). Each player has only one deathback, which is only stored internally on the bungeecord server. Means, as soon as the server is restarted it is deleted.
|Description
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|No|
|Per Config disableable|No|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|No|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|Yes|

## Custom
A rather abstract mechanic. This is the API for external plugins. For example, if a PlotPlugin offers a Plothome, this can be realized at BTM through the Custom mechanic. Internally this is done by two callable BTM events. [More about this here!](https://github.com/Avankziar/BungeeTeleportManager/wiki/ENG-How-To#btm-events--hooks))
| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|Yes/No<br>External plugin dependent|
|Per Config disableable|No|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|No|
|Access to Economy|No|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|No|

## Home
One of the standard teleport mechanics. Homes are used to give players individual teleport options that ONLY they can use. The number of homes is controlled by the permission level. [More about this here!](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-How-To#permissionlevel)
|Description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|Yes|
|Mysql-based|Yes|
|Per Config disableable|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|Yes|

## RandomTeleport
The RandomTeleport is a Config set per server or world. One or more target locations can be specified there. More about this at How To.
|Description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-Based|No|
|Can be disabled by config|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|Yes|

## Savepoint
Savepoints are individual teleport points provided by the server. These are to be understood as literal savepoints, which can be set for jumpn runs or similar by command block. Savepoints can be overwritten or deleted.
|Description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|Yes|
|Per Config disableable|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|No|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|No|

## Teleport Request
Also known as "Tpa" are teleport requests from player to player. Thereby one distinguishes from player A to B, where A has requested. As well as the reverse case player B to A, where again A has requested.<br>
The most important here is however that the requested player must accept this also, before the Teleport can take place.<br>.
While the tpas are not mysql based, there is a table for TeleportsIgnore. Means, players can enter there other players around thus directly with the inquiry automatically reject.
|Description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|No|
|Can be disabled by config|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses forbidden lists|Yes|

## Teleport
Also known as forced teleport or the actual standard teleport. Because unlike the Tpa, no one has to accept anything here. As soon as the command is sent, teleportation takes place. But also different from the Tpa, but also a specific location can be controlled by the specifications of server, world, x, y, z etc..
| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|No|
|Can be disabled by config|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|No|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|Yes|

# Warp
Warps join the classic teleport mechanics. Unlike homes, which only provide individual teleport points for the players themselves, warps are publicly usable teleport points. However, they are written with the background of allowing normal players to set warps as well. Meaning, warps have membership lists, blacklists, cost per warp teleport, passwords, can have an owner (but doesn't have to be), can have permissions, and can be "hidden". To describe everything in detail, see here! (link is still missing)
| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|Yes|
|Mysql-based|Yes|
|Per Config disableable|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|Yes|
|Uses Forbidden Lists|Yes|

# Planned mechanics
Here all mechanics are listed, which are still in planning.
* Firstspawn
* Respawn
* Deathzone
* Deathplan
* Bedspawn
* EntityTeleport
* EntityTransport
* Portals (WildPortals, something like rtp, but with portals)