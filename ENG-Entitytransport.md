Entity transport is currently the only way to "teleport" entities across servers in BTM. Strictly speaking, this is not quite true. The entity is copied to more than 99% of its values and this is then sent to the destination server. While the original is deleted, a new entity with the same values is created at the destination. What all is transferred can be seen in the code [here](https://github.com/Avankziar/BungeeTeleportManager/blob/master/src/main/java/me/avankziar/spigot/btm/object/serialization/LivingEntitySerialization.java). And yes, inventories are also transferred. However, only living entities (except players) can be transported through this teleport.

[[Commands|ENG-Command#entitytransport]]

| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|No|
|Per Config disableable|Yes|
|Gives effects before and after teleport|No|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|No|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses forbidden lists|Yes|
|Can use secure teleport|No|
|Uses AccessPermission|No|
|Externally Listenable Event|No|

## Extended
### Owner status
Since you can't simply transport away every entity, there is the possibility of the owner status. This is achieved by renaming the entity (after installing the plugin) with a NameTag. This will tag the executing player as the owner for this entity. The owner status can be transferred afterwards by commands. To do this, the entity must be kept on a leash or be closest to the player.

### Transport
Um Entitys überhaupt transportieren zu können, muss neben dem Befehlspermission auch die Permission für alle EntityTypen besessen werden. (Gegebenenfalls auch der Eigentümerstatus muss stimmen, bzw. solange kein Eigentümer des Entitys existiert und das Entity kein CustomDisplayname hat, können alle Entitys transportiert werden) Sollte dann die ForbiddenList nicht aktiv sein, kann man alle Entitys transportieren, die man an der Leine hat (Jeweils nur ein nach dem anderen) oder welches am nächsten am Spieler ist.<br>
Der Befehl **/entitytransport** hat nun "nur" ein Argument. Alles vor dem : definiert welche Art von Ziel es ist.<br>
* h => Home
* pl => Spieler
* w => Warp

Der eigene Home ist immer ansteuerbar. Der Spieler muss dagegen dem ausführenden Spieler den Transport zu ihm erlaubt haben.<br>
Beim Warp darf der ausführende Spieler nicht auf dessen Blacklist stehen. Sollte er nicht der Eigentümer des Warps sein (oder Admin), wird die Permission des Warps abgefragt, falls vorhanden. Falls nicht vorhanden wird noch gecheckt ob der Warp versteckt ist. Falls er es ist muss man Mitglied sein. Danach wird das Entity transportiert. Bedenkt jedoch, dass das Entity "eigentlich" erst erscheint/geladen wird, wenn der Chunk geladen ist, bzw. ein Spieler sich auf dem Server befindet!