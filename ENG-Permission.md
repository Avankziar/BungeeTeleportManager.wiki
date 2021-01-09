# Preface
Through the Commandtree, you can roughly divide the permission into 2 categories. A permission of commands and the bypasspermissions.<br>
The permission of commands are self-explanatory. They give access to the command, thus remain only the Bypasspermission those in the course are explained.

# Tip
If you want to use several permissions for only one group, you can change the necessary permissions so that they all have the same name.
This will save you a lot of work in setting permissions.

# BypassPermission
Attention! The permissions listed here are the default permissions. But you can change every permission in the commands.yml!
Also note that certain permissions end with a "." (dot). These permissions expect a number at the end. E.g. there are these to define how many homes a player may have.

All permission paths in commands.yml start with "Bypass."

|path|permission|description|
|----------|----------|----------|
|Back.Cost|btm.bypass.back.cost|Bypasses the /back.cost|
|Back.Delay|btm.bypass.back.delay|Bypasses the config delay for /back.|
|DeathBack.Delay|btm.bypass.deathback.delay|Bypasses the config delay for /deathback.|
|Custom.Delay|btm.bypass.custom.delay|Overrides the config delay for custom teleports from external plugins.
|Home.Other|btm.cmd.staff.home.home.other|Lets the player teleport to Homes other players.|
|Home.HomesOther|btm.cmd.staff.home.homes.other|Lets the player view the homes of other players.|
|Home.Admin|btm.bypass.home.admin|Lets the player sort the /homelist by a server or world.
|Home.Toomany|btm.bypass.home.toomany|Lets the player teleport to his homes, even if he already has too many homes.|
|Home.Cost|btm.bypass.home.cost|Bypasses the costs for /sethome and /home.|
|Home.Forbidden|btm.bypass.home.forbidden|Lets the player set a home there despite the forbidden lists.
|Home.Delay|btm.bypass.home.delay|Bypasses the config delay for /home.|
|Home.Count.World|btm.count.home.world.|Sets with a number at the end, the maximum homes on the PermissionLevel "World"|.
|Home.Count.Server|btm.count.home.server.|Sets with a number at the end, the Maximum Homes on the PermissionLevel "Server".
|Home.Count.Global|btm.count.home.global.|Sets with a number at the end, the Maximum Homes on the PermissionLevel "Global".
|RandomTeleport.Cost|btm.bypass.randomteleport.cost|Bypasses the cost at /randomteleport.|
|RandomTeleport.Delay|btm.bypass.randomteleport.delay|Bypasses the config delay for /randomteleport.|
|SavePoint.Other|btm.bypass.savepoint.other|Lets the player teleport to the SavePoint of another|
|SavePoint.SavePointsOther|btm.bypass.savepoint.savepointsother|Lets the player see the SavePoints of other players|.
|SavePoint.Delay|btm.bypass.savepoint.delay|Bypasses the config delay of /savepoint|
|Tp.Tpatoggle|btm.bypass.tp.tpatoggle|Bypasses the automatic request blocking of /tpa and /tpahere|
|Tp.Cost|btm.bypass.tp.cost|Bypasses the cost of /tpa and /tpahere|
|Tp.Forbidden|btm.bypass.tp.forbidden|Lets players run /tpa and /tpahere| despite forbidden lists.
|Tp.Silent|btm.bypass.tp.silent|Sends the player the message if another player teleports to you.|
|Tp.Delay|btm.bypass.tp.delay|Bypasses config delay on /tpa and /tpahere|
|Warp.Other|btm.bypass.warp.warp.other|Lets the player warp other players to warps. (Without their consent)|
|Warp.WarpsOther|btm.bypass.warp.warps.other|Lets the player see the warps of other players.|
|Warp.Count.World|btm.count.warp.world.|Sets with a number at the end, the maximum warps on the permission level "world"|.
|Warp.Count.Server|btm.count.warp.server.|Sets with a number at the end, the maximum warps on the PermissionLevel "Server".
|Warp.Count.Global|btm.count.warp.global.|Sets with a number at the end, the maximum warps on the PermissionLevel "Global".
|Warp.Admin|btm.bypass.warp.admin|If the Perm is present, you can change any warp and bypass all warp permission/password/owner queries|
|Warp.Blacklist|btm.bypass.warp.blacklist|Lets the player warp to warps where he is blacklisted|.
|Warp.Toomany|btm.bypass.warp.toomany|Lets the player warp even though he has too many warps.|
|Warp.Cost|btm.bypass.warp.cost|Bypasses the cost of /warpcreate and /warp|
|Warp.Forbidden|btm.bypass.warp.forbidden|Lets the player create warps on forbidden servers and worlds|.
|Warp.Delay|btm.bypass.warp.delay|Bypasses the config delay for /warp.|