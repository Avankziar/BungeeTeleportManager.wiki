Callable Events (dt. aufrufbare Events) sind von BTM zur Verfügung gestellte Events, welche von anderen Plugins aufgerufen werden können um darüber BTM zu "sagen" dass Spieler x nach Server y mit Location z, bzw. nach Spieler A soll.<br>
Die Callable Events gehören zu der **Custom Mechanik**.
Es gibt zurzeit 2 aufrufbare Events:<br>
* **main.java.me.avankziar.spigot.btm.events.callable.PlayerTeleportToPlayerEvent.class** zum Teleport zu einem Spieler.
* **main.java.me.avankziar.spigot.btm.events.callable.PlayerTeleportToPositionEvent.class** zum Teleport zu einem bestimmtem Ort.

Sobald man eines dieser Events aufgerufen wird, hört BTM dies ab und kümmert sich um den Rest. In den Events kann man noch definieren, 
