# Config
```
Language: ENG #Language Included are GER and ENG, for all other languages see at Languages
Prefix: '&7[&dBungeeTeleportManager&7] &r'
Bungee: true
ServerName: hub #server name as registered in the bungeecord
Mysql:
  Status: true
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
EnableCommands: #Whether the commands of the mechanics should be active.
  Back: true
  Deathback: true
  Deathzone: true
  EntityTransport: true
  FirstSpawn: true
  Home: true
  Portal: true
  RandomTeleport: true
  Respawn: true
  SavePoint: true
  TPA: true
  Teleport: true
  Warp: true
Enable: #Submechanics
  AccessPermission: false
  InterfaceHub:
    Providing:
      Teleport: true
    Consuming:
      Vanish: true
SilentTp: #Silent Teleport
  DoVanish: true
  VanishCommand: vanish
TPJoinCooldown: 5
Effects: #Effects given per mechanic before and after.
  BACK:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1 #Format => name of the effect, potion duration in ticks (20 ticks = 1 second), effect level.
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  DEATHBACK:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  CUSTOM:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  HOME:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  PORTAL:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  RANDOMTELEPORT:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  RESPAWN:
    Give:
      After: true
      Before: true
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  SAVEPOINT:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  TELEPORT:
    Give:
      After: true
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  WARP:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
CancelInviteRun: 15 #Number in seconds when a /tpa or /tpahere is canceled.
BackCooldown: 5 #number in seconds, how long one may not enter the command again after /back.
TpAcceptCooldown: 3 #number in seconds, how often one may enter a /tpaccept.
MinimumTimeBefore: #Time before teleport, if you do NOT have the bypass perm.
  Back: 1000
  Deathback: 1000
  Custom: 1000
  FirstSpawn: 1000
  Home: 1000
  RandomTeleport: 1000
  SavePoint: 1000
  Teleport: 1000
  Warp: 1000
UseVault: false #Activates or deactivates all economy actions
CostPer:
  Use: #Cost per use
    Back: 100.0
    EntityTransport: 100.0
    Home: 100.0
    PortalServerAllowedMaximum: 10000.0
    RandomTeleport: 100.0
    Teleport: 100.0
    WarpServerAllowedMaximum: 10000.0
  Create: #Cost to create
    Home: 1000.0
    Portal: 9142.0
    Warp: 9142.0
  NotifyAfterWithdraw: #Defines whether to notify when money is withdrawn.
    Back: false
    Home: false
    RandomTeleport: false
    Teleport: false
    Warp: false
MustConfirmWarpWhereYouPayForIt: true #When warping, the player must agree if it costs something.
Use:
  CountPerm: #See [here](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-PermissionLevel)
    Home: HIGHEST
    Portal: ADDUP
    Warp: HIGHEST
  FirstSpawn: #See [here](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-Firstspawn)
    FirstTimePlayedPlayer:
      SendToFirstSpawn: true
    Spigot:
      DoCommandsAtFirstTime: true
      CommandAtFirstTime:
        AsPlayer:
        - dummy
        - dummy
        AsConsole:
        - dummy
        - dummy
    BungeeCord:
      DoCommandsAtFirstTime: true
      CommandAtFirstTime:
        AsPlayer:
        - dummy
        - dummy
        AsConsole:
        - dummy
        - dummy
  EntityTransport: #Whether some kind of ticket system is used in the EntityTransport mechanism.
    TicketMechanic: false
  SafeTeleport: #Whether safe teleports should be used with the following mechanics. More computing power and time needed!
    Home: false
    SavePoint: false
    Warp: false
EntityTransport: #How many tickets are needed per entity.
  DefaultTicketPerEntity: 1
  TicketList:
  - COW;2
  - SHEEP:3
  - SKELETON:25
Home:
  Homes:
    UseServer: true
    UseWorld: true
  UsePreTeleportMessage: true
  UsePostTeleportMessage: true
Portal:
  LoadPortalInRAM: true #Whether portals should be loaded into RAM. With false, you can't enter portals anymore!
  BackgroundTask:
    RepeatAfterSeconds: 3600 #How often portals should be updated.
  CooldownAfterUse: #Cooldown system for portals. Aka how long portals have cooldown on average for owner or member or player with the following perms.
  - Owner;0y-0d-0h-0m-5s-5ms
  - Member;0y-0d-0h-0m-5s-5ms
  - Perm;0y-0d-0h-0m-5s-5ms;btm.portalcooldown.staff
  - Perm;0y-0d-0h-10m-0s-0ms;btm.portalcooldown.user
Warp:
  UsePreTeleportMessage: true
  UsePostTeleportMessage: true
Identifier: #Do not touchy!
  Click: click
  Hover: hover
Seperator:
  BetweenFunction: '~'
  WhithinFuction: '@'
  Space: +
  HoverNewLine: ~!~
```

# Languages
In total about 450 languages are supported but only English and German are included by default. If you use other languages, feel free to send me your translation and I will add it.
Here a pictorial indication, which languages are supported:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)
Everything in the language files, can be changed of course.