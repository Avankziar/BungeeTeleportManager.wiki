# Preface
All commands and command related permissions are changeable! All what follows are the default settings!<br>
<b>Tip: If only one permission should be forgiven for a permission group, to make everything a bit easier, you can set this in commands.yml for all commands. So you save work. Just drag the yml over to the other servers.</b>

# Meaning of characters
Commands always Usage characters to describe states. Here follows therefore a list to the understanding.
* [] = argument is optional
* <> = argument must be Usaged
* [<> <> []] = argument row is optional, however if Usaged argument 1 and 2 are obligatory, argument 3 is further optional
* <[] <>> [] [] = argument row is mandatory, however if 2 arguments are specified, the 1 argument is no longer optional.

# Back
|Usage|description|
|---------|---------|
|`/back`|Teleports the player to his back.|

# Custom
The mechanic has no commands, at least not directly from BTM. Here are the commands from the external plugins important to know.

# Deathback
|Usage|description|
|---------|---------|
|`/deathback`|Teleports the player to his deathback.|

# Deathzone
|Usage|Description |
|---------|--------- |
|`/deathzonecreate <Deathzoneame> <Deathzonepath> <Category> <SubCategory>`|Creates a deathzone. |
|`/deathzoneremove <Deathzoneame>`|Deletes the deathzone. |
|`/deathzonesetcategory <deathzone name> <Category> <Subcategory>`|Sets the category and subcategory. |
|`/deathzonesetname <deathzone name> <New Name>`|Set a new name for the Deathzone. |
|`/deathzonesetpriority <deathzone name> <Priority>`|Set a priority for the death zone. |
|`/deathzonesetdeathzonepath <death zone name> <configpath>`|Set the config path for the Deathzoneflowchart. |
|`/deathzoneinfo <Deathzoneame>`|Shows all information about the deathzone. |
|`/deathzonelist [page] [shortcut: value] ...`|Lists all deathzones. Possible abbreviations are: server / world / category / subcategory |
|`/deathzonesimulatedeath`|Simulates the death of the player with log entries, what exactly is done. |
|`/deathzonemode`|Toggles the mode to set the corner points of the death zone. |

# Entity transport
|Usage|Description |
|---------|--------- |
|`/entitytransport [abbreviation: target]`|Teleports the borrowed or viewed entity to the home, player or warp (h / pl / w) |
|`/entitytransportsetaccess <playername>`|Gives or denies the player permission to send entities to his whereabouts. |
|`/entitytransportaccesslist [playername]`|Shows all players with an Entitytransport permission for this player. |
|`/entitytransportsetowner <playername>`|Transfers the ownership of the entity to the specified player. |
|`/entitytransportbuytickets <number> [Player Name]`|Purchases entity transport tickets for a price x. |

# Firstspawn
|Usage|Description|
|---------|---------|
|`/firstspawn <Servername>`|Teleports to the FirstSpawn of the specified server. |
|`/firstspawnset`|Creates a FirstSpawn on the server where you are. |
|`/firstspawnremove <Servername>`|Deletes the FirstSpawn of the server. |
|`/firstspawninfo`|Shows all FirstSpawn of all servers. |

# Home
|Usage|Description|
|---------|---------|
|`/home [homename] [playername]`|Teleports the player to the home. <br>Addition, when specifying a player name, the player's home is targeted. <br>With no arguments, the prioritized home is Usaged.|
|`/sethome <homename> [Prioritized(boolean)]`|Creates or resets the home. Optionally, it makes this home the main home|
|`/homecreate <homename> [prioritized(boolean)]`|Creates or resets the home. Optionally, it makes this home the main home|
|`/delhome <homename>`|Deletes the home.|
|`/homeremove <Homename>`|Deletes the home.|
|`/homes [page number] [playername]`|Shows all of the player's homes, sorted by server and world.<br>Addition, the page number allows for a page view.<br>Addition 2, when specifying the player name, it shows all homes of the player.|
|`/homelist [page number] [server or world]`|Displays all homes. Filterable by server or world name|
|`/homesdeleteserverworld <Server> <World>`|Deletes all homes on the specified server and world. (Example: farm world resets!)|
|`/homesetpriority <Homename>`|Prioritizes the specified home.|

# Portal
|Usage|Description|
|---------|---------|
|`/portalcreate <Portalname>`|Creates a portal.|
|`/portalremove <portalname>`|Deletes the portal.|
|`/portals [page number] [player name] [category]`|Displays your portals page by page.|
|`/portallist [page number] [category]`|Displays all portals page by page.|
|`/portalinfo <portalname>`|Displays all portal information.|
|`/portaldeleteserverworld <Server> <World>`|Deletes all portals on a given server and world.|
|`/portalsearch <pagenumber> <xxxx:value>`|Searches a list of portals with the given arguments. Abbreviations are: server, world, owner(owner:null is possible), category, member|
|`/portalsetname <portalname> <newname>`|Sets the name of the portal.|
|`/portalsetowner <portalname> <playername/null>`|set the owner of the portal.|
|`/portalsetpermission <portalname> <permission/null>`|Sets the permission of the portal.|
|`/portalsetprice <Portalname> <Price>`|Sets the Usage price of the portal.|
|`/portaladdmember <portalname> <playername>`|Adds a player to the portal as a member.|
|`/portalremovemember <portalname> <playername>`|Removes a player as a member from the portal.|
|`/portaladdblacklist <portalname> <playername>`|Puts a player on the blacklist of the portal.|
|`/portalremoveblacklist <portalname> <playername>`|Removes a player from the blacklist of the portal.|
|`/portalsetcategory <Portalname> <Category>`|Sets a category for the portal.|
|`/portalsetownexitpoint <portalname>`|Sets the teleport exit point of the portal.|
|`/portalsetposition <portalname>`|Resets the corner point of the portal.|
|`/portalsetdefaultcooldown <portalname> <timecode:value>`|Sets the default cooldown of the portal. (Config Cooldown is prioritized) Abbreviations are: y, year, d, day, h, hour, m, minute, s, second|
|`/portalsettarget <Portalname> <TargetType> [Additional info]`|Sets the target of the portal with additional info. Example: <BACK>; <HOME>; <HOME> [warehoUsage] etc.|
|`/portalsetpostteleportmessage <Portalname> <Message>`|Sets the message which will be sent after the teleport.|
|`/portalsetaccessdenialmessage <portalname> <message>`|Sets the message which will be sent if you are not allowed to Usage the portal.|
|`/portalsetpostteleportexecutingcommand <Portalname> <PLAYER/CONSOLE> <Command>`|Sets the command and sets the way the command is executed after arriving at the destination coordinates. %player% as a replacer is supported.|
|`/portalsettriggerblock <Portalname> <Material>`|Sets the material which serves as portal trigger. This must be a transparent block.|
|`/portalsetthrowback <Portalname> <x.x number>`|Sets the throwback value as decimal number. Default is 0.7|
|`/portalsetprotectionradius <Portalname>`|Sets the radius at blocks where no block can be changed by water, lava or a creeper explosion.|
|`/portalsetsound <Portalname> <Sound> <SoundCategory>`|Sets the sound that is played when you are successfully teleported through a portal.|
|`/portalsetaccesstype <Portalname>`|Toggles if a portal is public or private. (Only the owner and members are allowed to Usage the portal privately).|
|`/portalupdate <Portalname>`|Updates the portal on the server where the executing player is located.|
|`/portalmode <Portalname>`|Sets the player into the mode to set the vertices of a portal.|
|`/portalitem`|Gives an item that rotates a nether portal block. As well as nether, end and gateway block replacements.|


# RandomTeleport
|Usage|Description|
|---------|---------|
|`/randomteleport [name of RTP]`|Teleports the player to a random location (Which are defined by config). Read more [[here|GER-RandomTeleport]].|

# respawn
|Usage|Description|
|---------|---------|
|`/respawn <Respawnname>`|Teleports you to the respawn.|
|`/respawncreate <Respawnname>`|creates or resets a respawn.|
|`/respawnremove <Respawnname>`|Deletes the respawn.|
|`/respawnlist [pagenumber]`|Displays all respawns page-based.|

# SavePoint
If you want to execute this command via commandblock, I can highly recommend the plugin [CommandHook](https://www.spigotmc.org/resources/commandhook.61415/). This will allow you to replace the **playername** value with @p or @a etc.

|Usageage|description|
|---------|---------|
|`/savepoint [SavePoinName] [PlayerName]`|Teleports the player to his last savepoint or to the specified savepoint. Addition, if you specify the player name, you teleport to the player's SavePoint.|
|`/savepoints [page number] [player name]`|Displays the own savepoints or the savepoints of the specified player.|
|`/savepointlist [page number]`|Displays all savepoints.|
|`/savepointcreate <Player> <Savepointname> [<Server> <World> <x> <y> <z> <Yaw> <Pitch>]`| Creates the savepoint for the player. Is console compatible.
|`/savepointdelete <Player> [Savepointname]`|Deletes all savepoints of a player or only the specified savepoint of the player.|
|`/savepointdeleteall <Server> <World>`|Deletes all savepoints on server x and world y.|

# Tpa
|Usageage|Description|
|---------|---------|
|`/tpa <playername>`|Sends a teleport request to the player. (Requesting player to requested player)|
|`/tpahere <playername>`|Sends a teleport request to the player (requesting player to requesting player)|
|`/tpaccept <playername>`|Accepts the teleport request. Will be displayed via clickable chat.
|`/tpdeny <playername>`|Rejects the teleport request. Displayed via clickable chat.
|`/tpaquit`|Deletes all pending teleport requests|
|`/tpatoggle`|Blocks all teleport requests or allows them again.|
|`/tpaignore <playername>`|Places the player on the personal teleport request owner list. All future requests from this player, will be automatically denied|
|`/tpaignorelist`|Lists all players on the teleport request assignor list. |

# Tp
|Usage|description|
|---------|---------|
|`/tp <playername>`|Teleports the executing player to the specified player.|
|`/tphere <playername>`|Teleports the specified player to you.|
|`/tpall`|No function... Teleports all players to one.|
|`/tppos <<[Server] [World]> <x> <y> <z> [Yaw] [Pitch]>`|Teleports the specified player to the specified coordinates.|
|`/tpsilent <playername>`|Silently teleports the executing player to the specified player. Depending on the setup, the executing player will be put into the vanish.|

# Warp
|Usage|description|
|------------|------------|
|`/warp <warpname> [confirm]`|Teleports the player to warp. Addendum if there is a cost, the player must confirm the warp teleport|.
|`/warp <warpname> <password> [confirm]`|Teleports the player to the warp. If the warp has a password and you are not a member, owner or admin, it must be specified. Addition if there is a cost, the player must confirm the warp teleport.
|`/warpcreate <warpname>`|creates the warp.|
|`/warpremove <warpname>`|Deletes the warp.|
|`/warps [page number] [player name]`|Displays all player warps, sorted by server and world.|
|`/warplist [page number] [category]`|Displays all warps, sorted by server and world. Additional, you can also sort by category.
|`/warpinfo <Warpname>`|Displays all information of the warp. Not all information is visible for everyone.
|`/warpsetname <warpname> <newwarpname>`|Changes the warp name.|
|`/warpsetposition <warpname>`|Resets the position of the warp.|
|`/warpsetowner <warpname> <playername Or null>`|Sets a new owner. Addition, if "null" is written, the owner is removed. Defacto the warp becomes the property of the server.
|`/warpsetpermission <Warpname> <Permission Or null>`|Sets a permission for the warp. Addition, if "null" is written, the permission is removed.
|`/warpsetpasswort <Warpname> <Password Or null>`|Sets a password to the warp.|
|`/warpsetprice <Warpname> <Price>`|Sets a price for teleporting to this warp.|
|`/warphidden <Warpname>`|Sets the warp to hidden.|
|`/warpaddmember <Warpname> <Playername>`|Adds a player as a member to the warp.|
|`/warpremovemember <warpname> <playername>`|Removes a player as a member.|
|`/warpaddblacklist <Warpname> <Playername>`|Adds a player to the blacklist.|
|`/warpremoveblacklist <warpname> <playername>`|Removes a player from the blacklist.|
|`/warpsetcategory <Warpname> <Category>`|Sets the category of the warp.|
|`/warpsdeleteserverworld <Server> <World>`|Deletes all warps on the server and the world. (Both must apply to delete the warp)|
|`/warpsetportalaccess <warpname> <value>`|Sets the access of the warp. Allowed values are: ONLY, IRRELEVANT, FORBIDDEN|
|`/warpsetpostteleportexecutingcommand <Portalname> <PLAYER/CONSOLE> <Command>`|Sets the command and sets the way the command is executed after arriving at the destination coordinates. %player% as a replacer is supported.|