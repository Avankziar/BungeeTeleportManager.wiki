Also known as "Tpa" are teleport requests from player to player. A distinction is made between player A to B, where A has made the request. As well as the reverse case player B to A, where again A has requested.<br>
The most important thing here is that the requested player has to accept this before the teleport can take place.<br>
The Tpas are not Mysql based, but there is a table for TeleportsIgnore. Means, players can enter other players there to automatically reject directly at the request.

[[Commands|ENG-Command#tpa]]

|Description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|No|
|Can be disabled by config|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses forbidden lists|Yes|
|Can use secure teleport|No|
|Uses AccessPermission|Yes|
|Externally Listenable Event|Yes|