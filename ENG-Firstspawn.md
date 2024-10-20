Firstspawn is a Mysql based system, which allows to create exactly one location per server. The Firstspawn is controlled by 3 different things.
* At the own command **/firstspawn <name>**.
* The first time you join the server. (Can be turned off)
* When reviving from the player, the firstspawn can be controlled.

Additionally, when first entering the server, the plugin can be instructed to execute certain commands (spigot like BungeeCord) for the player or through the console.

[[Commands|GER-Command#firstspawn]]

| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|Yes|
|Per Config disableable|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|Yes|
|Uses forbidden lists|Yes|
|Can use secure teleport|No|
|Uses AccessPermission|No|
|Externally Listenable Event|No|

### Advanced
In **config.yml** you can set whether players are teleported to FirstSpawn when they first enter the server. This can be defined via **Use.FirstSpawn.FirstTimePlayedPlayer.SendToFirstSpawn**.
If now commands should be executed for the player, this can be set by the following values:
* **Use.FirstSpawn.Spigot.DoCommandsAtFirstTime** => For Spigot.
**Use.FirstSpawn.BungeeCord.DoCommandsAtFirstTime** => BungeeCord

The following paths or lists define which commands are executed and how. All commands can use the replacer **%player%** to insert the player name there.