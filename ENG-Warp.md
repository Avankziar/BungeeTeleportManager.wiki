Warps are part of the classic teleport mechanics. Unlike homes, which only provide individual teleport points for the players themselves, warps are publicly usable teleport points. However, they are written with the background of allowing normal players to set warps as well. Meaning, warps have membership lists, blacklists, cost per warp teleport, passwords, can have an owner (but doesn't have to), can have permissions, and can be "hidden". To describe everything in detail, see below.

[[Commands|ENG-Command#warp]]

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
|Uses forbidden lists|Yes|
|Can use secure teleport|Yes|
|Uses AccessPermission|Yes|
|External Listenable Event|Yes|

## Advanced
Warp can take a wide range of values, which makes it quite complicated when what arrives and what doesn't.
To begin with, there are only two valid states. Either you are the owner of the warp or by bypass permission you are an admin. If one of both is true, you can change the warp completely by commands. Names, permissions etc.

With the actual warp now more comes into play. There are the following roles:
* Admin or Owner, these are equal
* Member
* Blacklist
* Normal player (no member)

If you are admin or owner, everything is skipped. Means, no permission or password matching, costs are not deducted, etc.
If you are blacklisted (even as owner), you can't use the warp anymore. Unless you have the bypasspermission for blacklists or can change the warp blacklists. But attention! As soon as the warp PortalAccess is set to **ONLY**, no player can access this warp by command!
Now to the actual procedures:
|State|Role|Description|
|-----|-----|-----|
|Warp is without permission, password, cost, not hidden|Member|You will be teleported|
||No member|You will be teleported|
|Warp is with permission, but without password, cost, not hidden|Member|If you don't have the permission, you can't be teleported|
||No member|If you don't have the permission, you can't be teleported.
|Warp is without permission, with password, but without costs, not hidden|Member|You don't need to enter a password. By being a member you will be teleported easily.
||No member|If you don't know the password, or don't enter it correctly, you can't teleport.|
|Warp is without permission, without password, but with costs, not hidden|Member|You can simply teleport. There are no costs deducted.
||No Member|You have to pay before teleporting, as well as if the config is true for "MustConfirmWarpWhereYouPayForIt", the player has to add "confirm" as argument.
|Warp is without permission, without password, without cost, but Hidden|Member|Can teleport.|
||No member|Cannot teleport. As well as the warp will not be displayed as a tab suggestion.|

Keep in mind though, you must have Vault on in the config, otherwise the price will be ignored.