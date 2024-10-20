Firstspawn ist ein Mysql basierte System, welches pro Server genau einen Ort anlegbar macht. Der Firstspawn wird bei 3 verschiedenen Dingen angesteuert.
* Bei dem eigenen Befehl **/firstspawn <Name>**
* Beim ersten Mal joinen auf dem Server. (Ausschaltbar)
* Beim Wiederbeleben vom Spieler, kann der Firstspawn angesteuert werden.

Zusätzlich kann beim ersten Betreten auf dem Server, das Plugin angewiesen werden, dass für den Spieler bestimmte Befehle (Spigot wie BungeeCord) für den Spieler oder durch die Konsole ausgeführt werden.

[[Befehle|GER-Command#firstspawn]]

|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Ja|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

### Erweitert
In der **config.yml** kann eingestellt werden, ob Spieler beim ersten Betreten auf dem Server zum FirstSpawn teleportiert werden. Dies kann per **Use.FirstSpawn.FirstTimePlayedPlayer.SendToFirstSpawn** definiert werden.<br>
Falls nun Befehle für den Spieler ausgeführt werden sollen, kann das durch folgende Werte eingestellt werden:<br>
* **Use.FirstSpawn.Spigot.DoCommandsAtFirstTime** => Für Spigot
* **Use.FirstSpawn.BungeeCord.DoCommandsAtFirstTime** => BungeeCord

Die nachfolgenden Pfade bzw. Listen, definieren welche Befehle wie ausgeführt werden. Alle Befehle können den Replacer **%player%** nutzen um dort den Spielernamen einzufügen.