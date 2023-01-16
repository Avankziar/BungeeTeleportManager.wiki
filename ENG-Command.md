# Preface
All commands and command related permissions are changeable! All what follows are the default settings!<br>
<b>Tip: If only one permission should be forgiven for a permission group, to make everything a bit easier, you can set this in commands.yml for all commands. So you save work. Just drag the yml over to the other servers.</b>

# Meaning of characters
Commands always use characters to describe states. Here follows therefore a list to the understanding.
* [] = argument is optional
* <> = argument must be used
* [<> <> []] = argument row is optional, however if used argument 1 and 2 are obligatory, argument 3 is further optional
* <[] <>> [] [] = argument row is mandatory, however if 2 arguments are specified, the 1 argument is no longer optional.

# Back
|usage|description|
|---------|---------|
|/back|Teleports the player to his back.

# Custom
The mechanic has no commands, at least not directly from BTM. Here are the commands from the external plugins important to know.

# Deathback
|usage|description|
|---------|---------|
|/deathback|Teleports the player to his deathback.

# Deathzone
|Usage | Description |
|--------- | --------- |
|/deathzonecreate &lt; Deathzoneame &gt; | Creates a deathzone. |
|/deathzoneremove &lt; Deathzoneame &gt; | Deletes the deathzone. |
|/deathzonesetcategory &lt; deathzone name &gt; &lt; Category &gt; &lt; Subcategory &gt; | Sets the category and subcategory. |
|/deathzonesetname &lt; deathzone name & gt; & lt; New Name &gt; | Set a new name for the Deathzone. |
|/deathzonesetpriority &lt; deathzone name &gt; &lt; Priority &gt; | Set a priority for the death zone. |
|/deathzonesetdeathzonepath &lt; death zone name &gt; &lt; configpath &gt; | Set the config path for the Deathzoneflowchart. |
|/deathzoneinfo &lt; Deathzoneame &gt; | Shows all information about the deathzone. |
|/deathzonelist [page] [shortcut: value] ... | Lists all deathzones. Possible abbreviations are: server / world / category / subcategory |
|/deathzonesimulatedeath | Simulates the death of the player with log entries, what exactly is done. |
|/deathzonemode | Toggles the mode to set the corner points of the death zone. |

# Entity transport
|Usage | Description |
|--------- | --------- |
|/entitytransport [abbreviation: target] | Teleports the borrowed or viewed entity to the home, player or warp (h / pl / w) |
|/entitytransportsetaccess &lt; playername &gt; | Gives or denies the player permission to send entities to his whereabouts. |
|/entitytransportaccesslist [player name] | Shows all players with an Entitytransport permission for this player. |
|/entitytransportsetowner &lt; player name &gt; | Transfers the ownership of the entity to the specified player. |
|/entitytransportbuytickets &lt; number &gt; [Player Name] | Purchases entity transport tickets for a price x. |

# Firstspawn
|Usage|Description|
|---------|---------|
|/firstspawn & lt; Servername & gt; | Teleports to the FirstSpawn of the specified server. |
|/firstspawnset | Creates a FirstSpawn on the server where you are. |
|/firstspawnremove & lt; Servername & gt; | Deletes the FirstSpawn of the server. |
|/firstspawninfo | Shows all FirstSpawn of all servers. |

# Home
|Usage|Description|
|---------|---------|
|/home [homename] [playername]|Teleports the player to the home. Addition, when specifying a player name, the player's home is targeted. With no arguments, the prioritized home is used.|
|/sethome &lt;homename&gt; [Prioritized(boolean)]|Creates or resets the home. Optionally, it makes this home the main home|
|/homecreate <homename>[prioritized(boolean)]|Creates or resets the home. Optionally, it makes this home the main home|
|/delhome <homename>|Deletes the home.|
|/homeremove &lt;Homename&gt;|Deletes the home.|
|/homes [page number] [player name]|Shows all of the player's homes, sorted by server and world.<br>Addition, the page number allows for a page view.<br>Addition 2, when specifying the player name, it shows all homes of the player.|
|/homelist [page number] [server or world]|Displays all homes. Filterable by server or world name|
|/homesdeleteserverworld &lt;Server&gt; <World>|Deletes all homes on the specified server and world. (Example: farm world resets!)|
|/homesetpriority &lt;Homename&gt;|Prioritizes the specified home.|

# Portal
|Use|Description|
|---------|---------|
|/portalcreate &lt;Portalname&gt;|Creates a portal.|
|/portalremove &lt;portalname&gt;|Deletes the portal.|
|/portals [page number] [player name] [category]|Displays your portals page by page.|
|/portallist [page number] [category]|Displays all portals page by page.|
|/portalinfo &lt;portalname&gt;|Displays all portal information.|
|/portaldeleteserverworld &lt;Server&gt; &lt;World&gt;|Deletes all portals on a given server and world.|
|/portalsearch &lt;pagenumber&gt; &lt;xxxx:value&gt;|Searches a list of portals with the given arguments. Abbreviations are: server, world, owner(owner:null is possible), category, member|
|/portalsetname &lt;portalname&gt; &lt;newname&gt;|Sets the name of the portal.|
|/portalsetowner &lt;portalname&gt; &lt;playername/null&gt;|set the owner of the portal.|
|/portalsetpermission &lt;portalname&gt; &lt;permission/null&gt;|Sets the permission of the portal.|
|/portalsetprice &lt;Portalname&gt; &lt;Price&gt;|Sets the usage price of the portal.|
|/portaladdmember &lt;portalname&gt; &lt;playername&gt;|Adds a player to the portal as a member.|
|/portalremovemember &lt;portalname&gt; &lt;playername&gt;|Removes a player as a member from the portal.|
|/portaladdblacklist &lt;portalname&gt; &lt;playername&gt;|Puts a player on the blacklist of the portal.|
|/portalremoveblacklist &lt;portalname&gt; &lt;playername&gt;|Removes a player from the blacklist of the portal.|
|/portalsetcategory &lt;Portalname&gt; &lt;Category&gt;|Sets a category for the portal.|
|/portalsetownexitpoint &lt;portalname&gt;|Sets the teleport exit point of the portal.|
|/portalsetposition &lt;portalname&gt;|Resets the corner point of the portal.|
|/portalsetdefaultcooldown &lt;portalname&gt; &lt;timecode:value&gt;|Sets the default cooldown of the portal. (Config Cooldown is prioritized) Abbreviations are: y, year, d, day, h, hour, m, minute, s, second|
|/portalsettarget &lt;Portalname&gt; &lt;TargetType&gt; [Additional info]|Sets the target of the portal with additional info. Example: <BACK>; <HOME>; <HOME> [warehouse] etc.|
|/portalsetpostteleportmessage &lt;Portalname&gt; &lt;Message&gt;|Sets the message which will be sent after the teleport.|
|/portalsetaccessdenialmessage &lt;portalname&gt; &lt;message&gt;|Sets the message which will be sent if you are not allowed to use the portal.|
|/portalsetpostteleportexecutingcommand &lt;Portalname&gt; &lt;PLAYER/CONSOLE&gt; &lt;Command&gt;|Sets the command and sets the way the command is executed after arriving at the destination coordinates. %player% as a replacer is supported.|
|/portalsettriggerblock &lt;Portalname&gt; &lt;Material&gt;|Sets the material which serves as portal trigger. This must be a transparent block.|
|/portalsetthrowback &lt;Portalname&gt; &lt;x.x number&gt;|Sets the throwback value as decimal number. Default is 0.7|
|/portalsetprotectionradius &lt;Portalname&gt;|Sets the radius at blocks where no block can be changed by water, lava or a creeper explosion.|
|/portalsetsound &lt;Portalname&gt; &lt;Sound&gt; &lt;SoundCategory&gt;|Sets the sound that is played when you are successfully teleported through a portal.|
|/portalsetaccesstype &lt;Portalname&gt;|Toggles if a portal is public or private. (Only the owner and members are allowed to use the portal privately).|
|/portalupdate &lt;Portalname&gt;|Updates the portal on the server where the executing player is located.|
|/portalmode &lt;Portalname&gt;|Sets the player into the mode to set the vertices of a portal.|
|/portalitem|Gives an item that rotates a nether portal block. As well as nether, end and gateway block replacements.|


# RandomTeleport
|Use|Description|
|---------|---------|
|/randomteleport [name of RTP]|Teleports the player to a random location (Which are defined by config). Read more [[here|GER-RandomTeleport]].|

# respawn
|Use|Description|
|---------|---------|
|/respawn &lt;Respawnname&gt;|Teleports you to the respawn.|
|/respawncreate &lt;Respawnname&gt;|creates or resets a respawn.|
|/respawnremove &lt;Respawnname&gt;|Deletes the respawn.|
|/respawnlist [pagenumber]|Displays all respawns page-based.|

# SavePoint
If you want to execute this command via commandblock, I can highly recommend the plugin [CommandHook](https://www.spigotmc.org/resources/commandhook.61415/). This will allow you to replace the **playername** value with @p or @a etc.

|usage|description|
|---------|---------|
|/savepoint [SavePoinName] [PlayerName]|Teleports the player to his last savepoint or to the specified savepoint. Addition, if you specify the player name, you teleport to the player's SavePoint.|
|/savepoints [page number] [player name]|Displays the own savepoints or the savepoints of the specified player.|
|/savepointlist [page number]|Displays all savepoints.|
|/savepointcreate &lt;Player&gt; &lt;Savepointname&gt; [&lt;Server&gt; &lt;World&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt; &lt;Yaw&gt; &lt;Pitch&gt;]| Creates the savepoint for the player. Is console compatible.
|/savepointdelete &lt;Player&gt; [Savepointname]|Deletes all savepoints of a player or only the specified savepoint of the player.|
|/savepointdeleteall &lt;Server&gt; &lt;World|Deletes all savepoints on server x and world y.|

# Tpa
|Use|Description|
|---------|---------|
|/tpa &lt;player name&gt;|Sends a teleport request to the player. (Requesting player to requested player)|
|/tpahere &lt;playername&gt;|Sends a teleport request to the player (requesting player to requesting player)|
|/tpaccept &lt;player name&gt;|Accepts the teleport request. Will be displayed via clickable chat.
|/tpdeny &lt;player name&gt;|Rejects the teleport request. Displayed via clickable chat.
|/tpaquit|Deletes all pending teleport requests|
|/tpatoggle|Blocks all teleport requests or allows them again.|
|/tpaignore &lt;player name&gt;|Places the player on the personal teleport request owner list. All future requests from this player, will be automatically denied|
|/tpaignorelist|Lists all players on the teleport request assignor list. |

# Tp
|usage|description|
|---------|---------|
|/tp &lt;player name&gt;|Teleports the executing player to the specified player.|
|/tphere &lt;playername&gt;|Teleports the specified player to you.|
|/tpall|Teleports all players to one.|
|/tppos &lt;&lt;[Server] [World]&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt; [Yaw] [Pitch]>|Teleports the specified player to the specified coordinates.|
|/tpsilent &lt;player name&gt;|Silently teleports the executing player to the specified player. Depending on the setup, the executing player will be put into the vanish.|

# Warp
|usage|description|
|------------|------------|
|/warp &lt;warpname&gt; [confirm]|Teleports the player to warp. Addendum if there is a cost, the player must confirm the warp teleport|.
|/warp &lt;warpname&gt; &lt;password&gt; [confirm]|Teleports the player to the warp. If the warp has a password and you are not a member, owner or admin, it must be specified. Addition if there is a cost, the player must confirm the warp teleport.
|/warpcreate &lt;warpname&gt;|creates the warp.|
|/warpremove &lt;warpname&gt;|Deletes the warp.|
|/warps [page number] [player name]|Displays all player warps, sorted by server and world.|
|/warplist [page number] [category]|Displays all warps, sorted by server and world. Additional, you can also sort by category.
|/warpinfo &lt;Warpname&gt;|Displays all information of the warp. Not all information is visible for everyone.
|/warpsetname &lt;warpname&gt; &lt;newwarpname>|Changes the warp name.|
|/warpsetposition &lt;warpname&gt;|Resets the position of the warp.|
|/warpsetowner &lt;warpname&gt; &lt;playername Or null&gt;|Sets a new owner. Addition, if "null" is written, the owner is removed. Defacto the warp becomes the property of the server.
|/warpsetpermission &lt;Warpname&gt; &lt;Permission Or null&gt;|Sets a permission for the warp. Addition, if "null" is written, the permission is removed.
|/warpsetpasswort &lt;Warpname&gt; &lt;Password Or null&gt;|Sets a password to the warp.|
|/warpsetprice &lt;Warpname&gt; &lt;Price&gt;|Sets a price for teleporting to this warp.|
|/warphidden &lt;Warpname&gt;|Sets the warp to hidden.|
|/warpaddmember &lt;Warpname&gt; &lt;Playername&gt;|Adds a player as a member to the warp.|
|/warpremovemember &lt;warpname&gt; &lt;playername&gt;|Removes a player as a member.|
|/warpaddblacklist &lt;Warpname&gt; &lt;Playername&gt;|Adds a player to the blacklist.|
|/warpremoveblacklist &lt;warpname&gt; &lt;playername&gt;|Removes a player from the blacklist.|
|/warpsetcategory &lt;Warpname&gt; &lt;Category&gt;|Sets the category of the warp.|
|/warpsdeleteserverworld &lt;Server&gt; &lt;World&gt;|Deletes all warps on the server and the world. (Both must apply to delete the warp)|
|/warpsetportalaccess &lt;warpname&gt; &lt;value&gt;|Sets the access of the warp. Allowed values are: ONLY, IRRELEVANT, FORBIDDEN|
|/warpsetpostteleportexecutingcommand &lt;Portalname&gt; &lt;PLAYER/CONSOLE&gt; &lt;Command&gt;|Sets the command and sets the way the command is executed after arriving at the destination coordinates. %player% as a replacer is supported.|