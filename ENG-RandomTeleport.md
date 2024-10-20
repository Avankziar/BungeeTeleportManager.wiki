The RandomTeleport is one or more defined targets in the randomteleports.yml file.<br>
The path name, here in the example **default**, serves as name of the randomteleport. All further specifications serve to determine the randomteleport, like the permission to use the RTP, whether one should take the highest free Y-value, whether the highest Y-value may be leaves, which biomes are forbidden, as well as finally where it goes.<br>
With the RandomTeleport there are two variants, once the simple target and once the complex target.<br>
With the simple target you simply use the "SimpleTarget". This always teleports the player to the given target.<br>
But if you want to always differentiate per world, you take the complex way.

[[Commands|ENG-Command#randomteleport]]

### SimpleTarget
For the simple target the "UseSimpleTarget: true" must be. The string "farmwelt;farmwelt_one@-146.5;60;49.5[]-166.5;80;69.5" then defines the target.
* farmwelt;farmwelt_one stands for the server as well as the target world.
* -146.5;60;49.5[]-166.5;80;69.5 stands for a room randomTeleport. The 2 points of the room are separated by "[]". If you don't want a room random teleport but a radius RTP, you can set "-146.5;60;49.5()15". The "()" stands for the circle with radius 15.

### ComplexTarget
For the complex target, the "UseSimpleTarget: false" must be set.<br>
Now you can declare as many targets as you want per list. The name BEFORE the ">>" is the world name where the player is currently located.
The rest is the same as for SimpleTarget. If there are several targets for several worlds, one of the possible targets will be chosen at random.

## RandomTeleport
| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|No|
|Per Config disableable|Yes|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|Yes|
|Requires confirmation on possible costs|No|
|Uses forbidden lists|Yes|
|Can use secure teleport|Yes (Always used)|
|Uses AccessPermission|No|
|Externally Listenable Event|No|