Willkommen zum Wiki von BungeeTeleportManager (BTM)!

# Beschreibung
BTM ist gedacht als Plugin welches sich um alle Varianten des Teleports, Server intern und extern (Bungeecord) kümmert.<br>
Dabei unterscheidet es nach den verschiedensten Mechaniken, die jeweils einen anderen Gedanken verfolgen. Mehr unter Mechaniken.

# Features
BTM bieten neben den normalen Homes, Tpa/Tp und Warps auch die Möglichkeit des CustomTeleports. Dies ist eine API für andere Plugins um Spieler über Server hinweg teleportieren zu können, ohne sich großartig darum kümmern zu müssen. Gleichzeitig bindet diese Möglichkeit die externen Plugins an die Back Mechanik an. Dazu kommen noch Deathback sowie noch viele weitere geplante Features.

# Mechaniken
Alle Mechaniken, außer Back und Deathback, sowie deren Befehle können per Config ausgeschaltet werden. Bedeutet, selbst OPs haben keinen Zugriff mehr darauf.<br>
Desweiteren sind alle Mechaniken mit einem Vorher und Nachher "GiveEffect" Methode ausgestattet, welche aber per Config natürlich auch deaktiviert werden kann.<br>
Auch haben alle Mechaniken einen einstellbaren Delay, wann man teleportiert wird. Per Bypass Permission kann dies umgangen werden, jedoch ist der Minimum Cooldown auf 25 Millisekunden eingestellt, dies ist deshalb so eingerichtet, dass der Server mindestens 1 Tick hat um reagieren zu können.<br>
Falls ein Economy-System und Vault eingestellt sind, kann man für alle außer Deathback und Tp (Tpa geht!) Geld fordern. Jedoch wird NUR bei Warps eine Bestätigung eingefordert!<br>
Eine weitere Einstellmöglichkeit sind PermissionsLevel sowie deren Cluster. Mehr dazu hier (Link fehlt noch)<br>
Zuletzt gibt es noch die Verbotenen Listen. Siehe dafür hier! (Link fehlt noch)<br>
Um zum Anfang der Config zu gehen, klicke hier! (Link fehlt noch)<br>

## Back
Diese Mechanik ist die Möglichkeit an seinem letzten Ort zurück zu kehren, von wo aus man sich zuletzt teleportiert hat. Somit ist es eine direkter Support vom Server für die Spieler. Jeder Spieler kann nur ein Back haben.
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Nein|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Ja|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|

# Geplante Mechaniken
