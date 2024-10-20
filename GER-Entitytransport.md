Der Entitytransport ist momentan die einzige Möglichkeit in BTM Entitys über Server hinweg zu "teleportieren". Streng genommen stimmt das nicht ganz. Das Entity wird zu mehr als 99% aller seiner Werte kopiert und dies dann zum Zielserver geschickt. Während das Original gelöscht wird, wird am Zielort ein neues Entity mit den gleichen Werten erstellt. Was alles übernommen wird, kann man [hier](https://github.com/Avankziar/BungeeTeleportManager/blob/master/src/main/java/me/avankziar/spigot/btm/object/serialization/LivingEntitySerialization.java) im Code nachschauen. Und ja, auch Inventare werden übertragen. Jedoch können nur lebende Entitys (außer Spieler) durch diesen Teleport transportiert werden.

[[Befehle|GER-Command#entitytransport]]

|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Nein|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Nein|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|nein|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

## Erweitert
### Eigentümerstatus
Da man nicht einfach so jedes Entity wegtransportieren sollen kann, gibt es die Möglichkeit des Eigentümerstatus. Diese wird erreicht, indem man (nach der Installation des Plugin) mit einem NameTag das Entity umbenennt. Dadurch wird für dieses Entity der ausführende Spieler als Eigentümer getagt. Der Eigentümerstatus kann im Nachhinein durch Befehle übertragen werden. Dazu muss das Entity an dere Leine gehalten werden oder es muss dem Spieler am nächsten stehen.

### Transport
Um Entitys überhaupt transportieren zu können, muss neben dem Befehlspermission auch die Permission für alle EntityTypen besessen werden. (Gegebenenfalls auch der Eigentümerstatus muss stimmen, bzw. solange kein Eigentümer des Entitys existiert und das Entity kein CustomDisplayname hat, können alle Entitys transportiert werden) Sollte dann die ForbiddenList nicht aktiv sein, kann man alle Entitys transportieren, die man an der Leine hat (Jeweils nur ein nach dem anderen) oder welches am nächsten am Spieler ist.<br>
Der Befehl **/entitytransport** hat nun "nur" ein Argument. Alles vor dem : definiert welche Art von Ziel es ist.<br>
* h => Home
* pl => Spieler
* w => Warp

Der eigene Home ist immer ansteuerbar. Der Spieler muss dagegen dem ausführenden Spieler den Transport zu ihm erlaubt haben.<br>
Beim Warp darf der ausführende Spieler nicht auf dessen Blacklist stehen. Sollte er nicht der Eigentümer des Warps sein (oder Admin), wird die Permission des Warps abgefragt, falls vorhanden. Falls nicht vorhanden wird noch gecheckt ob der Warp versteckt ist. Falls er es ist muss man Mitglied sein. Danach wird das Entity transportiert. Bedenkt jedoch, dass das Entity "eigentlich" erst erscheint/geladen wird, wenn der Chunk geladen ist, bzw. ein Spieler sich auf dem Server befindet!