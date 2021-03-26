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

# Deathback
|usage|description|
|---------|---------|
|/deathback|Teleports the player to his deathback.

# Custom
The mechanic has no commands, at least not directly from BTM. Here are the commands from the external plugins important to know.

# Home
|Use|Description|
|---------|---------|
|/home &lt;Homename&gt; [Player name]|Teleports the player to the home. Addition, if a player name is specified, the home of the player is targeted|
|/sethome &lt;Homename&gt;|Creates or resets the home.
|/homecreate &lt;Homename&gt;|Creates or resets the home.|
|/delhome &lt;Homename&gt;|Deletes the home.|
|/homeremove &lt;Homename&gt;|Deletes the home.|
|/homes [page number] [player name]|Displays all homes, sorted by server and world, of the player.<br>Additional, the page number allows a page view.<br>Additional 2, if the player name is specified, it shows all homes of the player.|
|/homelist [page number] [server or world]|Displays all homes. Filterable by server or world name|
|/homesdeleteserverworld &lt;Server&gt; &lt;World&gt;|Deletes all homes on the specified server and world. (Example: farm world resets!)|

# RandomTeleport
|Use|Description|
|---------|---------|
|/randomteleport|Teleports the player to a random location (Which are defined by config)|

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