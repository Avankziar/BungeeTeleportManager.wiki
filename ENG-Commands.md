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