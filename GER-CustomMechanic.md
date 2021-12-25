Die Custom Mechanik ist zwei Teile aufgeteilt, einfach callable Events und listenable Events.

Callable Events (dt. aufrufbare Events) sind von BTM zur Verfügung gestellte Events, welche von anderen Plugins aufgerufen werden können um darüber BTM zu "sagen" dass Spieler x nach Server y mit Location z, bzw. nach Spieler A soll.<br>
Es gibt zurzeit 2 aufrufbare Events:<br>
* **main.java.me.avankziar.spigot.btm.events.callable.PlayerTeleportToPlayerEvent.class** zum Teleport zu einem Spieler.
* **main.java.me.avankziar.spigot.btm.events.callable.PlayerTeleportToPositionEvent.class** zum Teleport zu einem bestimmtem Ort.

Listenable Events (dt.zuhörbare Events) sind von BTM zur Verfügung gestellte Events, welche BTM selbst aufruft und andere Plugins dann zuhören können um dort etwas zu tun.
Derweil gibt es 7 solcher Events, welche sind:
* **main.java.me.avankziar.spigot.btm.events.listenable.miscellaneous.EntityTeleportToPlayerEvent**
* **main.java.me.avankziar.spigot.btm.events.listenable.miscellaneous.**
* ****
* ****
* ****
* ****
* ****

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
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|