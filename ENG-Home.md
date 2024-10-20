Welcome to the BungeeTeleportManager (BTM) wiki!

# Description 
BTM is intended as a plugin that takes care of all types of teleport, server internal and external (Bungeecord).<br> It differs according to the various mechanics, each of which has a different idea. More under mechanics.

# Features 
BTM offers many types of teleport, including classics such as home, warps, tp and tpa. But also things like back, deathback, first spawn, random teleport, respawn and save point.

# CommandTree 
The command tree is a separate mechanism that allows the plugin to make every command and every permission changeable. The associated yaml is commands.yml. Everything is changed there, but remember that the server needs to be started for the changes to take effect!

This mechanism also makes it possible for, for example, the names of homes and warps to be made tabbed, individually for each player. If commands are not displayed, you don't have the permission for them.

# Mechanics
All mechanics, except for Back and Deathback, and their commands can be switched off via config. This means that even OPs no longer have access to them.<br> Furthermore, all mechanics are equipped with a before and after "GiveEffect" method, which can of course also be deactivated via config.<br> All mechanics also have an adjustable delay for when you are teleported. This can be bypassed via bypass permission, but the minimum cooldown is set to 25 milliseconds, which is why it is set up so that the server has at least 1 tick to react.<br> If an economy system and vault are set, you can demand money for everything except Deathback and Tp (Tpa works!). However, confirmation is ONLY required for warps!<br> 
# Planned mechanics 
All mechanics that are still being planned are listed here.
* EntityTeleport, by interacting with an entity, the player is sent to the respective coordinates.
* GUIs for almost all mechanics