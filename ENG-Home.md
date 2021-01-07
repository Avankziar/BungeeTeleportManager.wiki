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
|Per Config disableable|No|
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
A rather abstract mechanic. This is the API for external plugins. For example, if a PlotPlugin offers a Plothome, this can be realized at BTM through the Custom mechanic. Internally this is done by two callable BTM events. More about this here! (Link is still missing)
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
One of the standard mechanics in teleport. Homes are used to give players individual teleport options that ONLY they can use. The number of homes is controlled by the permission level. More about this here. (Link is still missing)
|Description
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|Yes|
|Mysql-based|Yes|
|Per Config disableable|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs