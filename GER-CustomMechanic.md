Die Custom Mechanik ist zwei Teile aufgeteilt, einfach callable Events und listenable Events.

Callable Events (dt. aufrufbare Events) sind von BTM zur Verfügung gestellte Events, welche von anderen Plugins aufgerufen werden können um darüber BTM zu "sagen" dass Spieler x nach Server y mit Location z, bzw. nach Spieler A soll.<br>
Es gibt zurzeit 2 aufrufbare Events:<br>
* **main.java.me.avankziar.spigot.btm.events.callable.PlayerTeleportToPlayerEvent.class** zum Teleport zu einem Spieler.
* **main.java.me.avankziar.spigot.btm.events.callable.PlayerTeleportToPositionEvent.class** zum Teleport zu einem bestimmtem Ort.

Listenable Events (dt.zuhörbare Events) sind von BTM zur Verfügung gestellte Events, welche BTM selbst aufruft und andere Plugins dann zuhören können um dort etwas zu tun.
Derweil gibt es 7 solcher Events, welche sind:
1. **main.java.me.avankziar.spigot.btm.events.listenable.miscellaneous.EntityTeleportToPlayerEvent**
2. **main.java.me.avankziar.spigot.btm.events.listenable.miscellaneous.EntityTeleportToPositionEvent**
3. **main.java.me.avankziar.spigot.btm.events.listenable.playertoplayer.TpAPreRequestEvent**
4. **main.java.me.avankziar.spigot.btm.events.listenable.playertoplayer.TpPreTeleportEvent**
5. **main.java.me.avankziar.spigot.btm.events.listenable.playertoposition.HomePreTeleportEvent**
6. **main.java.me.avankziar.spigot.btm.events.listenable.playertoposition.PortalPreTeleportEvent**
7. **main.java.me.avankziar.spigot.btm.events.listenable.playertoposition.WarpPreTeleportEvent**

Diese Events werden in der jeweiligen Mechanik aufgerufen.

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