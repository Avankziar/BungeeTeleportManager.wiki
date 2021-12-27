# Preface
Through the Commandtree, you can roughly divide the permission into 2 categories. A permission of commands and the bypasspermissions.<br>
The permission of commands are self-explanatory. They give access to the command, thus remain only the Bypasspermission those in the course are explained.

# Tip
If you want to use several permissions for only one group, you can change the necessary permissions so that they all have the same name.
This will save you a lot of work in setting permissions.

# BypassPermission
Caution! The permissions listed here are the standard permissions. Remember, you can change every permission in the commands.yml!
Also note that certain permissions are marked with a "." (Period) end. These permission then expect a number at the end. For example, do they exist to define how many homes a player is allowed to have.

All permission paths in commands.yml start with "Bypass."

If & lt; Mechanics & gt; in the ** Permission **, the mechanics are meant in lower case: <br>
back, deathback, deathzone, custom, entitytransport, firstspawn, home, portal, randomteleport, respawn, savepoint, tpa, teleport, warp <br>
With a & lt; number & gt; means whole numbers (1 or 2 or 42). <br>
With & lt; EnityType & gt; all [entity types] (https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) in Minecraft are meant in lower case. <br>
With & lt; Server & gt; are servers or server clusters of the PermissionLevelSystem.
With & lt; World & gt; we mean worlds or world clusters of the Permission Level System.

|path|permission|description|
|----------|----------|----------|
|Cost|btm.bypass.cost.&lt;Mechanics&gt;|Bypasses the cost for the respective mechanics.|
|Delay|btm.bypass.delay.&lt;Mechanics&gt;|Bypasses the teleport delay for the respective mechanic.|
|Forbidden.Create|btm.bypass.forbidden.create.&lt;Mechanics&gt;|Bypasses the prohibition to set e.g. homes in the respective mechanic, if this would be in the forbiddenlist.|
|Forbidden.Use|btm.bypass.forbidden.use.&lt;Mechanics&gt;|Bypasses the prohibition to use e.g. homes in the respective mechanics, if this would be in the forbiddenlist.
||||
|EntityTransport.Admin|btm.bypass.entitytransport.admin|Overrides all entitytransport permission bypasses not mentioned further. E.g. owner status query|
|EntityTransport.AccessList|btm.bypass.entitytransport.accesslist|Lets you see the access lists of other players|.
|EntityTransport.Serialization|btm.bypass.entitytransport.serialization.&lt;EnityType&gt;|Grants the right to transport the specified entity (unless other permissions are missing etc.).
||||
|Home.Other|btm.cmd.staff.home.home.other|Lets the player teleport to homes of other players.
|Home.HomesOther|btm.cmd.staff.home.homes.other|Lets the player view the homes of other players.|
|Home.Admin|btm.bypass.home.admin|Lets the player sort the /homelist by a server or world.
|Home.Toomany|btm.bypass.home.toomany|Lets the player teleport to his homes, even if he already has too many homes.|
|Home.Count.World|btm.count.home.world.&lt;World&gt;.&lt;number&gt;|Sets with a number at the end, the maximum homes on the permission level "World"|
|Home.Count.Server|btm.count.home.server.&lt;Server&gt;.&lt;Number&gt;|Sets with a number at the end, the Maximum Homes on the PermissionLevel "Server"|
|Home.Count.Global|btm.count.home.global.&lt;Number&gt;|Sets with a number at the end, the Maximum Homes on the PermissionLevel "Global"|
||||
|Portal.Other|btm.bypass.portal.portals.other|To see the portals of the other players when using the **/portals** command.
|Portal.Admin|btm.bypass.portal.admin|If the Perm is present, you can change any portal and bypass all portal permission/owner queries, as well as view all info about a portal.|
|Portal.Placer|btm.bypass.portal.placer|Required to change the **/portalitem** blocks to netherportals, endportals and endgateway blocks by the **/portalitem** blockreplacers.|
|Portal.Blacklist|btm.bypass.portal.blacklist|Lets the player use portals even though he is blacklisted.|
|Portal.Toomany|btm.bypass.portal.toomany|Lets the player use portals even though he has too many portals.|
|Portal.Count.World|btm.count.portal.world.&lt;World&gt;.&lt;number&gt;|Sets with a number at the end, the maximum portals on the PermissionLevel "World"|
|Portal.Count.Server|btm.count.portal.server.&lt;Server&gt;.&lt;Number&gt;|Sets with a number at the end, the Maximum Portals on the PermissionLevel "Server"|
|Portal.Count.Global|btm.count.portal.global.&lt;Number&gt;|Sets with a number at the end, the Maximum Portals on the PermissionLevel "Global"|
||||
|SavePoint.Other|btm.bypass.savepoint.other|Lets the player teleport to the SavePoint of another|
|SavePoint.SavePointsOther|btm.bypass.savepoint.savepointsother|Lets the player see the SavePoints of other players|.
||||
|Tp.Tpatoggle|btm.bypass.tp.tpatoggle|Bypasses the automatic request blocking of /tpa and /tpahere|
|Tp.Silent|btm.bypass.tp.silent|Sends the player the message if another player teleports to you|.
||||
|Warp.Other|btm.bypass.warp.warp.other|Lets the player warp other players to warps. (Without their consent)|
|Warp.WarpsOther|btm.bypass.warp.warps.other|Lets the player see the warps of other players.|
|Warp.Admin|btm.bypass.warp.admin|If the perm is present, one can change any warp as well as bypass all warp permission/password/owner queries|
|Warp.Blacklist|btm.bypass.warp.blacklist|Lets the player warp to warps where he is blacklisted|.
|Warp.Toomany|btm.bypass.warp.toomany|Lets the player warp even though he has too many warps.|
|Warp.Count.World|btm.count.warp.world.&lt;World&gt;.&lt;number&gt;|Sets with a number at the end, the maximum warps on the PermissionLevel "World"|
|Warp.Count.Server|btm.count.warp.server.&lt;Server&gt;.&lt;Number&gt;|Sets with a number at the end, the Maximum Warps on the PermissionLevel "Server"|
|Warp.Count.Global|btm.count.warp.global.&lt;Number&gt;|Sets with a number at the end, the maximum warps on the PermissionLevel "Global"|