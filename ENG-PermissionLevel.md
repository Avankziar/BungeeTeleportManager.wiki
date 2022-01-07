# Description
PermissionLevel is a submechanic to define where which players have how many homes for example and where they apply.<br>
Config settings and certain "count" permission are used for this.<br>
Split in the config_permissionlevel.yml and the commands.yml.

# Config PermissionLevel
In this file mostly everything is defined to determine who has where how many homes, portals and warps. It is divided into 3 levels.
1. **Global**: Stands for the entire proxy.
2. **Server**: Stands for the single server or server groups (further called server cluster), which is entered in the normal config.yml under "ServerName".
3. **World**: Stands for the single world or world groups (further called worldcluster).
If you don't want to use one or special levels, just set this to **false** for the mechanics. If you want to do without the matching of homes, portals and warps completely and allow all players an unlimited number, you set everything to **false**.
4. **ClusterActive**: Defines if you want to take only the single server/world where the player is located later or if you want to use groups of servers/worlds.
5. **Server.Cluster**: Defines what the group of servers should be called where this server will automatically be located in. (Attention! The config.yml value **ServerName** is always to be named after the name, how the server is registered in the BungeeCord. Please pay attention to upper and lower case! This is not a name where you can make up anything!)
6. **Server.ClusterList**: Defines all servers that are in the same group. Also gives a good overview of the group.

For the worlds, it differs from the servers only so much that here in the server itself you can still create a lister all WorldCluster. Aka a list with a list. Means that you can add multiple paths when you add multiple WorldClusters.

# Permission of the PermissionLevel
For config_permissionlevel.yml to work, a permission must be assigned for each active level. These can be found in the commands.yml. The default permissions are:
1. **btm.count.portal.global.** for the global level. (here for the portals, for portals, home and warp there are 3 permissions each)
2. **btm.count.home.server.** for the server and server cluster level (here for the homes)
3. **btm.count.warp.world.** for the world and world cluster level. (Here for the warps)

As you probably noticed, these permissions end with a dot at the end. This has to do with the fact that something is expected at the end of the permission.<br>
For the global level ALWAYS a number or an asterisk is expected. This number, which is ALWAYS expected at the end of the other permission, defines how many homes etc the player is allowed to have in this level. More about this below.
For the server and world level you have to define one more thing before the number. This is the server/world or the server cluster/world cluster itself. This is for the server to check that if the player is on a certain server or world, it can distinguish this.
So the actual specification for the permission is as follows:
1. **btm.count.portal.global.&lt;Number or *&gt;**<br>
2. **btm.count.home.server.&lt;Server or ServerCluster&gt;.&lt;Number or *&gt;**<br>
3. **btm.count.warp.world.&lt;World or WorldCluster&gt;.&lt;Number or *&gt;**<br>

# Internal flow of permission levels
When creating as well as using homes, portals and warps, it is checked if the player respectively has not too many homes, portals or warps per level.
Let's assume that all levels of homes are active. During the query, the system first goes to the global level.<br>
Now it comes to determining how the system should evaluate the set number of Homes. For this the system goes to config.yml and looks at the following:
**Use.CountPerm.Home**.<br>
There can be one of two values there:
1. **HIGHEST**, means that the permission which is counted in the same level (And same server/world or cluster) has the highest number.
2. **ADDUP**, means that the permissions which are counted in the same level (And same server/world or cluster) are counted together to form the number.
This separation has the background, that one can decide, if one can build a modularity in a for example VIP system. So you can combine for example the 5 Homes Packet with the 10 Homes Packet etc. (Purely hypothetical) Or just not, as the adjuster prefers.

No matter which counting method is used, the system counts down from 500, if no * was assigned. If the system finds a permission for the player, it will define how many homes the player is allowed to have. As long as he has the same number of homes or less in all active levels, he can teleport to his homes. If this is no longer the case (for example, because a VIP package has expired, etc.), teleportation is prevented and the player is told that he must delete as many homes as necessary until he has the maximum number of homes allowed again.

This is now checked for all active levels of the mechanics Homes, Portals and Warps.<br>
This somewhat complicated process has the advantage that servers can set themselves very individually to achieve what they want.