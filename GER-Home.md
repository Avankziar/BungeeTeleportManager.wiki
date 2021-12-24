Willkommen zum Wiki von BungeeTeleportManager (BTM)!

# Beschreibung
BTM ist gedacht als Plugin welches sich um alle Varianten des Teleports, Server intern und extern (Bungeecord) kümmert.<br>
Dabei unterscheidet es nach den verschiedensten Mechaniken, die jeweils einen anderen Gedanken verfolgen. Mehr unter Mechaniken.

# Features
BTM bieten neben den normalen Homes, Tpa/Tp und Warps auch die Möglichkeit des CustomTeleports. Dies ist eine API für andere Plugins um Spieler über Server hinweg teleportieren zu können, ohne sich großartig darum kümmern zu müssen. Gleichzeitig bindet diese Möglichkeit die externen Plugins an die Back Mechanik an. Dazu kommen noch Deathback sowie noch viele weitere geplante Features.

# CommandTree
Der CommandTree ist eine seperate Mechanik, welche dem Plugin erlaubt, jeden Befehl und jede Permission änderbar zu machen. Die zugehörige Yaml ist commands.yml. Dort wird alles geändert, bedenkt aber es benötigt einen Serverstart um die Änderungen wirksam zu machen!
Diese Mechanik macht es auch möglich, dass Bspw. bei Homes und Warps die Namen tabbar gemacht werden und zwar individuell für jeden Spieler. Gleichzeitig werden auch Befehle nicht angezeigt, falls man die Permission dafür nicht besitzt.

# Mechaniken
Alle Mechaniken, außer Back und Deathback, sowie deren Befehle können per Config ausgeschaltet werden. Bedeutet, selbst OPs haben keinen Zugriff mehr darauf.<br>
Desweiteren sind alle Mechaniken mit einem Vorher und Nachher "GiveEffect" Methode ausgestattet, welche aber per Config natürlich auch deaktiviert werden kann.<br>
Auch haben alle Mechaniken einen einstellbaren Delay, wann man teleportiert wird. Per Bypass Permission kann dies umgangen werden, jedoch ist der Minimum Cooldown auf 25 Millisekunden eingestellt, dies ist deshalb so eingerichtet, dass der Server mindestens 1 Tick hat um reagieren zu können.<br>
Falls ein Economy-System und Vault eingestellt sind, kann man für alle außer Deathback und Tp (Tpa geht!) Geld fordern. Jedoch wird NUR bei Warps eine Bestätigung eingefordert!<br>
Eine weitere Einstellmöglichkeit sind PermissionsLevel sowie deren Cluster. [Mehr dazu hier!](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-How-To#permissionlevel)<br>
Zuletzt gibt es noch die Verbotenen Listen. [Siehe dafür hier!](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-How-To#forbidden-list)<br>
Um zum Anfang der Config zu gehen, [klicke hier!](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-How-To#config)<br>

## Back
Diese Mechanik ist die Möglichkeit an seinem letzten Ort zurück zu kehren, von wo aus man sich zuletzt teleportiert hat. Somit ist es eine direkter Support vom Server für die Spieler. Jeder Spieler kann nur ein Back haben.
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Teils, nur Befehle werden deaktiviert.|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Ja|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

## Deathback
Deathback ist die Möglichkeit den Spieler nach seinem Tod an seine Todesstelle zurückkehren zu lassen. Bitte beachtet, falls keine Effekte eingestellt sind, kann es sein, dass der Spieler wieder stribt bei Nutzung des Befehls (unteranderm Lava). Jeder Spieler hat nur ein Deathback, welches nur auf dem Bungeecord Server intern gespeichert wird. Bedeutet, sobald der Server neustarte ist der gelöscht.
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Nein|
|Per Config ausschaltbar|Nein|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Nein|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

## Custom
Eine eher abstakte Mechanik. Diese ist die API für externe Plugins. Bspw. falls ein PlotPlugin einen Plothome anbietet, so kann dies an BTM durch die Custom Mechanik verwirklicht werden. Intern wird dies über zwei aufrufbare BTM-Events gemacht. [Mehr dazu hier!](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-How-To#btm-events--hooks)
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Ja/Nein<br>Externe Plugin abhängig|
|Per Config ausschaltbar|Nein|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Nein|
|Zugriff auf Economy|Nein|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Nein|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

## Home
Einer der Standart Mechaniken beim Teleport. Die Homes sind dafür da, Spieler individuelle Teleportmöglichkeiten zu geben, die jedoch NUR sie selbst nutzten können. Die Anzahl der Homes wird über die Permissionslevel geregelt. [Mehr dazu hier!](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-How-To#permissionlevel)
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Ja|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Ja|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

## RandomTeleport
Der RandomTeleport ist ein pro Server bzw. Welt eingestellte Config. Dort können ein bis mehrere ZielLocations angegeben werden. Mehr dazu bei How To.
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Nein|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

## Savepoint
Die Savepoints sind vom Server bereitgestellte individuelle Teleportpunkte. Diese sind als wortwörtliche Speicherpunkte zu verstehen, die für Jumpn Runs oder ähnliches per Commandblock eingestellt werde können. Savepoints können überschrieben sowie gezielt gelöscht werden.
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Nein|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Nein|
|Kann einen sicheren Teleport benutzen|Ja|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

## Teleport Request
Auch bekannt unter "Tpa" sind Teleportanfragen von Spieler an Spieler. Dabei unterscheidet man von Spieler A zu B, wobei A angefragt hat. Sowie den umgekehrten Fall Spieler B zu A, wobei auch wieder A angefragt hat.<br>
Das wichtigste hier ist jedoch, dass der angefragte Spieler dies auch akzeptieren muss, bevor der Teleport stattfindet kann.<br>
Zwar sind die Tpas nicht Mysql basierend, jedoch gibt es eine Tabelle für TeleportsIgnore. Bedeutet, Spieler können dort andere Spieler eintragen um somit direkt bei der Anfrage automatisch abzulehnen.
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Nein|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Ja|
|Extern Listenable Event|Ja|

## Teleport
Auch bekannt als gezwungener Teleport bzw. der eigentliche Standartteleport. Denn anderes als beim Tpa, muss hier keiner etwas akzeptieren. Sobald der Befehl gesendet ist, wird teleportiert. Aber auch anderes als beim Tpa, kann aber auch eine spezifische Location durch die Angaben von Server, Welt, x, y, z etc. angesteuert werden.
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Nein|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Nein|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Ja|
|Extern Listenable Event|Ja|

# Warp
Die Warps reihen sich in die klassischen Teleportmechaniken ein. Anderes als die Homes, welche nur individuelle Teleportpunkte für die Spieler selbst bereit stellen, sind Warps öffentlich nutzbare Teleportpunkte. Sie sind jedoch mit dem Hintergrund geschrieben worden, damit auch normale Spieler sich Warps setzten können. Bedeutet, Warps besitzten Mitgliedslisten, Blacklisten, Kosten pro Warpteleport, Passwörter, können einen Eigentümer haben (muss aber nicht sein), können aber auch mit Permissions belegt werden sowie können sie als "versteckt" werden. Um alles im Detail zu beschreiben, [siehe hier!](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-How-To#warp)
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Ja|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Ja|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Ja|
|Nutzt AccessPermission|Ja|
|Extern Listenable Event|Ja|

# Geplante Mechaniken
Hier werden alle Mechaniken aufgelistet, welche noch in Planung sind.
* Firstspawn
* Respawn
* Deathzone
* Deathplan
* Bedspawn
* EntityTeleport, per Interaktion mit einem Entity, wird der Spieler zu dem jeweiligen Koordinaten geschickt.
* EntityTransport, alle Entitys, die mit dem Spieler per Boot(Das Boot ist auch ein Entity) oder Leihne verbunden sind, werden mitteleportiert.
* Portale (WildPortals, sowas wie rtp, aber mit Portalen)
* GUIs für fast alle Mechaniken