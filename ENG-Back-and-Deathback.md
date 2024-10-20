The (Death-)Back-Mechanic consists of 2 commands which allow the player to return to their last location or place of death.<br>
Because it only goes to the last place there is only 1 back and 1 deathback per player and the deathback only if the player died before.<br>
In addition the Deathback is stored only in the RAM of the Bungeecords server. As soon as this shuts down, all pending deathbacks are deleted.
In contrast, the back is stored in the database, BUT the execution of both back and deathback takes place exclusively on the proxy (Bungee/Velocity).

Please keep in mind, if you died in a dangerous place, it may be that if you return there unprepared, you will die again.

[[Commands|ENG-Command#back]]

## Back
| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|Yes|
|Per Config disable|Partly, only commands are disabled|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|Yes|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|Yes|
|Uses AccessPermission|No|
|External Listenable Event|No|
|External Callable Event|No|

## Deathback
| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|No|
|Per Config disableable|No|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|No|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|Yes|
|Uses AccessPermission|No|
|External Listenable Event|No|
|External Callable Event|No|