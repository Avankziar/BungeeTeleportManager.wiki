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

# Planned mechanics
Here all mechanics are listed, which are still in planning.
* EntityTeleport