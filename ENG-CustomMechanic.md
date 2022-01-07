The custom mechanics is divided into two parts, simply callable events and listenable events.

Callable events are events provided by BTM, which can be called by other plugins to "tell" BTM that player x should go to server y with location z, or to player A. The events can be called by other plugins.<br>
There are currently 2 callable events:<br>
* **main.java.me.avankziar.spigot.btm.events.callable.PlayerTeleportToPlayerEvent.class** to teleport to a player.
* **main.java.me.avankziar.spigot.btm.events.callable.PlayerTeleportToPositionEvent.class** to teleport to a specific location.

Listenable events are events provided by BTM, which BTM itself calls and other plugins can then listen to in order to do something there.
Meanwhile there are 7 such events, which are:
1. **main.java.me.avankziar.spigot.btm.events.listenable.miscellaneous.EntityTeleportToPlayerEvent**
2. **main.java.me.avankziar.spigot.btm.events.listenable.miscellaneous.EntityTeleportToPositionEvent**
3. **main.java.me.avankziar.spigot.btm.events.listenable.playertoplayer.TpAPreRequestEvent**
4. **main.java.me.avankziar.spigot.btm.events.listenable.playertoplayer.TpPreTeleportEvent**.
5. **main.java.me.avankziar.spigot.btm.events.listenable.playertoposition.HomePreTeleportEvent**
6. **main.java.me.avankziar.spigot.btm.events.listenable.playertoposition.PortalPreTeleportEvent**
7. **main.java.me.avankziar.spigot.btm.events.listenable.playertoposition.WarpPreTeleportEvent**

These events are called in the respective mechanics.

|Beschreibung||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|Yes/No External / plugin dependent|
|Per Config disableable|No|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|No|
|Access to Economy|No|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|