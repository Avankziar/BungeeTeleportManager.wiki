# Preface
More complex sub-mechanics are explained here.

# Config
```
Language: ENG #Language Included are GER and ENG, for all other languages see at Languages
Prefix: '&7[&dBungeeTeleportManager&7] &r'
Bungee: true
ServerName: hub //The name of the spigot server, as it is called on Bungeecord.

//From here the PermissionLevels start. More about this in Permissionlevel below.
UseGlobalPermissionLevel: true
UseServerPermissionLevel: true
UseWorldPermissionLevel: true
ServerClusterActive: false
ServerCluster: economyrange
ServerClusterList:
- hub
- hubTwo
WorldClusterActive: false
WorldClusterList:
- hubCluster
- farmworldCluster
hubCluster:
- hubWorld
- hubNether
farmworldCluster:
- farmworld_1
- farmworld_2

//Mysql and so
mysql:
  Status: false
  host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
  TableNameI: btmHomes
  TableNameII: btmPortals
  TableNameIII: btmBack
  TableNameIV: btmRespawnPoints
  TableNameV: btmWarps
  TableNameVI: btmTeleportIgnored
  TableNameVII: btmSavePoints

//Here you can set which mechanics and their associated commands should be used. Portal and respawnpoint are without function
Use:
  Home: true
  Portal: false
  RandomTeleport: true
  RespawnPoint: true
  SavePoint: true
  Teleport: true
  Warp: true

//The number of seconds for which the player cannot interact with anything after the server join.
TPJoinCooldown: 5

//Here you can set all effects that should be given to the player during teleportation.
GiveEffects:
  BACK:
    Before: true
    After: true
  DEATHBACK:
    Before: true
    After: true
  CUSTOM:
    Before: true
    After: true
  HOME:
    Before: true
    After: true
  SAVEPOINT:
    Before: true
    After: true
  TELEPORT:
    After: true
  WARP:
    Before: true
    After: true
Effectlist:
  BACK:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  DEATHBACK:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  CUSTOM:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  HOME:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  RANDOMTELEPORT:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  SAVEPOINT:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  TELEPORT:
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  WARP:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1

//The number in seconds when a Tpa request should run.
CancelInviteRun: 15

//The number in seconds how long you have to wait to be able to enter /back again.
BackCooldown: 5

//The number in seconds how fast to accept Tpa.
TpAcceptCooldown: 3

//The setting whether the deathback should be deleted after use.
DeleteDeathBackAfterUsing: true

//Here are all delays in milliseconds that occur before the teleport.
MinimumTimeBefore:
  Back: 2000
  DeathBack: 2000
  Custom: 2000
  Home: 2000
  RandomTeleport: 2000
  SavePoint: 2000
  Teleport: 2000
  Warp: 2000

//All Economy Things
useVault: true
CostPer:
  BackRequest: 100.0
  HomeTeleport: 100.0
  HomeCreate: 1000.0
  RandomTeleport: 100.0
  TeleportRequest: 100.0
  WarpCreate: 9142.0
MustConfirmWarpWhereYouPayForIt: true

// Still without function
NotifyPlayerWhenUseHome: false
NotifyPlayerWhenUseTPA: true

//Banned lists. More on this below.
//If false, then the server will NOT upload the Forbidden lists on Bungeecord!
UploadForbiddenAreList: true
ForbiddenServerHome:
- hub
- hubTwo
ForbiddenWorldHome:
- hubsworld
- hubsnethder
ForbiddenServerRandomTeleport:
- hub
- hubTwo
ForbiddenWorldRandomTeleport:
- hubsworld
- hubsnether
ForbiddenServerTeleport:
- hub
- hubTwo
ForbiddenWorldTeleport:
- hubsworld
- hubsnether
ForbiddenServerWarp:
- hubsworld
- hubsnethher
ForbiddenWorldWarp:
- hubsworld
- hubsnethder
//Extra Boolean to define if Back and Deathback in forbidden worlds/servers are updated at all. Does NOT apply to SavePoints.
Can:
  UpdateBackInForbiddenAreas: true
  UpdateDeathbackInForbiddenAreas: true

//RandomTeleport. More on this below.
RandomTeleport:
  UseSimpleTarget: true
  SimpleTarget: ServerTarget;WorldTarget@500;50;500[]-500;255;-500
  ComplexTarget:
  - WorldOne>>ServerTarget;WorldTarget@500;50;500[]-500;255;-500
  - WorldTwo>>ServerTarget;WorldTarget@500;50;500()50

//Do not touchy!
Identifier:
  Click: click
  Hover: hover
Seperator:
  BetweenFunction: '~'
  WhithinFuction: '@'
  Space: +
  HoverNewLine: ~!~
```

# Languages
In total about 450 languages are supported but only English and German are included by default. If you use other languages, feel free to send me your translation and I will add it.
Here a pictorial indication, which languages are supported:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)

# Forbidden List
With the Forbidden Lists there are two different tasks. Once the prevent, that e.g. Homes and Warps can be created on world x and server y. On the other hand it can be controlled when the back and deathback should be saved.

What follows are for each mechanic, how they react to a server and world, if they are on the forbidden lists of the respective mechanic.
|mechanics|description|
|--------|--------|
|Back & Deathback|In case of a back or deathback the plugin goes through all other mechanics and checks if the server or world where the player is located is on a forbidden list. If yes, the back or deathback will not be saved/updated.
|Custom and Savepoint|For these mechanics, the Forbidden Lists are generally ignored. ATTENTION! but with all Savepoint also automatically NO Back is created!|
|Home|If the server/world is on the forbidden list, no homes can be created and no backs (at /home) will be saved/updated.
|RandomTeleport|If the server/world is on the forbidden list, no /randomteleport can be executed. Accordingly, no backs will be saved, because the command cannot be executed at all.
|Tpa|If the server/world is on the forbidden list, no /tpa or /tpahere can be executed. In this case the plugin addresses the target player.|
|Tp|If the server/world is on the forbidden list, no backs (at /tp or /tphere) will be saved.|
|Warp|If the server/world is on the forbidden list, no warps can be created and no backs (at /warp) will be saved/updated.

# PermissionLevel
PermissionLevels apply only to Homes and Warps and are divided into three levels: World, Server and Global.
These represent respectively the Minecraft world, the spigot server and the entire bungeecord server network.
If /home or /warp is entered and you do not have the bypass mission "TooMany", the plugin will internally query on which levels the player has how many homes or warps. The plugin always starts first at the Global Level (if it is activated).<br>
Now the plugin checks if the player has less or the same amount of homes as the permission "btm.count.home.global.(number)".
As long as he doesn't have more homes, he passes this level and can go down one level.

After the global level comes the server level. Here is the same principle. The only difference is that instead of the number at the end of the permission, you have to write the server name or the server cluster in front of it. For example "btm.count.home.server.(server name or server cluster name).(number)". More about the clusters below. In short, this means that all homes/warps of the player are now counted by the server. If he has less or the same number of homes even on this level, he can advance to the last level.

The last level is the world level. Again the same principle and again either the world name or the world cluster name plus the number are used for a permission. For example "btm.count.home.world.<worldname or worldclustername". But attention! the worlds are not linked to the servers, so if 2 worlds of different servers have the same name, it will NOT be distinguished!

## Cluster
Clusters are nothing else than groups. This partial mechanic provides for the fact that with the server level or the world level one can pack several servers/worlds into a group around thus these as "one" server/world to count.
For example, if you have the economy section of the main server and the farm world server on one server, you can combine them. This way you can split this part efficiently from the Skyblock part concerning Home and Warp count.

# RandomTeleport
The RandomTeleport is always defined per server in its config.
RandomTeleport:
  UseSimpleTarget: true
  SimpleTarget: farmwelt;farmwelt_one@-146.5;60;49.5[]-166.5;80;69.5
  ComplexTarget:
  - spawn>>wirtschaft;spawn@-1070;60;-76[]-1090;74;-90
  - hub>>wirtschaft;spawn@-1083;67;-83()15`

With the RandomTeleport there are two variants, once the simple target and once the complex target.
With the simple target you simply use the "SimpleTarget". This always teleports the player to the given target.
But if you always want to distinguish per world, you take the complex way.

## SimpleTarget
For the simple target the "UseSimpleTarget: true" must be. The string "farmwelt;farmwelt_one@-146.5;60;49.5[]-166.5;80;69.5" then defines the target.
* farmwelt;farmwelt_one stands for the server as well as the target world.
* -146.5;60;49.5[]-166.5;80;69.5 stands for a room randomTeleport. The 2 points of the room are separated by "[]". If you don't want a room randomteleport but a radius randomteleport, you can set "-146.5;60;49.5()15". The "()" stands for the circle with the radius 15.

## ComplexTarget
For the complex target the "UseSimpleTarget: false" must be.
Now you can declare as many targets as you want by list. The name BEFORE the ">>" is the world name, where the player is currently located.
The rest is the same as for SimpleTarget.

# Warp
Warp take a special place in the plugin. Because on the one hand they are very variable adjustable, on the other hand they are written for player use. Of course, it can also be usable only for admins, but the focus was set on the players.<br>.
That's why warp have beside the name and the location also an owner, a setable permission (more for admins), a setable password, a setable price (which is deducted from the player who uses /warp), in addition they can be hidden, have a member list and a blacklist (banned players).<br>
Therefore there are many different states, what arrives when and what does not.<br>
At the beginning there are only two valid states. Either one is the owner of the warp or by bypass permission an admin. If one of both applies, one can change the Warp by commands completely. Names, permissions etc.

With the actual warp now more comes into play. There are the following roles:
* Admin or Owner, these are equal
* Member
* Blacklist
* Normal player (no member)

If you are admin or owner, everything is skipped. Means, no permission or password matching, costs are not deducted, etc.
If you are blacklisted (even as owner), you can not use the warp anymore. Unless you have the bypasspermission for blacklists or can change the warp blacklists.
Now to the actual procedures:
|state|role|description|
|-----|-----|-----|
|Warp is without permission, password, cost, not hidden|Member|You will be teleported|
||No member|You will be teleported|
|Warp is with permission, but without password, cost, not hidden|Member|If you don't have the permission, you can't be teleported|
||No member|If you don't have the permission, you can't be teleported.
|Warp is without permission, with password, but without costs, not hidden|Member|You don't need to enter a password. By being a member you will be teleported easily.
||No member|If you don't know the password, or don't enter it correctly, you can't teleport.|
|Warp is without permission, without password, but with costs, not hidden|Member|You can simply teleport. There are no costs deducted.
||No Member|You have to pay before teleporting, as well as if the config is true for "MustConfirmWarpWhereYouPayForIt", the player has to add "confirm" or "bestätigen" as an argument.
|Warp is without permission, without password, without cost, but Hidden|Member|Can teleport.|
||No member|Cannot teleport. As well as the warp will not be displayed as a tab suggestion.|

Keep in mind though, you must have Vault on in the config, otherwise the price will be ignored.

# BTM-Events & Hooks
The plugin automatically connects to Vault. For this purpose, if the AdvanceEconomyPlus plugin is installed, the costs incurred when creating Homes and Warp and using them are entered in the two logs.

The plugin also has an api for this purpose. Simply call one of the two events that the plugin provides. Both events are listened to by the plugin itself and are also teleported across servers.

Both events act with the EventPrority.HIGHEST, so it is the last one. So you can cancel them if you want to. But plugin internal teleportations to homes and warps are not yet processed in events.
```
Bukkit.getPluginManager().callEvent(new PlayerTeleportToPlayerEvent(player, toPlayerUUID, toPlayername));
Bukkit.getPluginManager().callEvent(new PlayerTeleportToPositionEvent(player, server, location,preMmessage, postMessage));
```

# Yaml Click- and HoverEvents
In the config.yml there are different separators and identifiers. Of course you can use them, but here I refer to the defaults.

ClickEvent:
A Click Event, is when you click on a word or phrase with your mouse and then either a web page is called, a command is executed or something is suggested in your chat line. You can read about the actions here.

By default a ClickEvent looks like this:<br>
`§c/dsgvolink~click@RUN_COMMAND@/dsgvolink`<br>
The separator between the functions is the ~ symbol.<br>
The separator in the function is the @ symbol.<br>
The §c/dsgvolink is the displayed word in the chat.<br>
`click@RUN_COMMAND@/dsgvolink` is the actual click event.<br>
The click is the recognition word for the ClickEvent.<br>
The RUN_COMMAND is the action that the ClickEvent should do. In this case a command should be executed directly.<br>
The last part /dsgvolink is what is to be executed as a command.<br>

HoverEvent:<br>
A hover event is a text which is displayed over the chat message when you hover the mouse over the word or phrase. You can read about the actions here. But only the SHOW_TEXT is supported.

By default a HoverEvent looks like this:<br>
`§c/dsgvolink~hover@SHOW_TEXT@Hover.Message.LineTwo`<br>
The separator between the functions is the ~ symbol.<br>
The separator in the function is the @ symbol.<br>
The §c/dsgvolink is the displayed word in the chat.<br>
The hover is the recognition word for the HoverEvent.<br>
The SHOW_TEXT is the action of the hover.<br>
The Hover.Message.LineTwo is the file path which HoverMessage should be displayed. If this path is incorrect, it will throw a null pointer error in the console.

HoverEvent New Line:<br>
You can reach in hover messages new line with a certain separator.

By default it looks like this:<br>
&eClick here to execute the command &c/dsgvolink &edirectly.~!~&eThis will redirect you to the DSGVO guidelines.<br>
The combination symbol ~!~ means a new line. But beware, a new line can currently only be created in a HoverEvent.