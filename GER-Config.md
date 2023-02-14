# Config
```
Language: ENG #Sprache Mitgeliefert werden GER und ENG, für alle weiteren siehe bei Sprachen
Prefix: '&7[&dBungeeTeleportManager&7] &r'
Bungee: true
ServerName: hub #Servername, wie er im Bungeecord registriert ist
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
EnableCommands: #Ob die Befehle der Mechaniken aktiv sein sollen.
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
Enable: #Submechaniken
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
Effects: #Effekte, welche pro Mechanik vorher und nachher vergeben werden.
  BACK:
    Give:
      Before: true
      After: true
    Before:
    - FIRE_RESISTANCE;40;1 #Format => Name des Effekts, Trankdauer in Ticks (20 Ticks = 1 Sekunde), Effektstufe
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
CancelInviteRun: 15 #Anzahl in Sekunden wann eine /tpa oder /tpahere abgebrochen wird.
BackCooldown: 5 # Anzahl in Sekunden, wie lange man nach /back den Befehl nicht nochmal eingeben darf.
TpAcceptCooldown: 3 #Anzahl in Sekunten, wie oft man einen /tpaccept eingeben darf.
MinimumTimeBefore: #Zeit vor dem Teleport, wenn man NICHT die Bypass Perm hat.
  Back: 1000
  Deathback: 1000
  Custom: 1000
  FirstSpawn: 1000
  Home: 1000
  RandomTeleport: 1000
  SavePoint: 1000
  Teleport: 1000
  Warp: 1000
UseVault: false #Aktiviert oder deaktivert alle Economy Aktionen
CostPer:
  Use: #Kosten pro Nutzung
    Back: 100.0
    EntityTransport: 100.0
    Home: 100.0
    PortalServerAllowedMaximum: 10000.0
    RandomTeleport: 100.0
    Teleport: 100.0
    WarpServerAllowedMaximum: 10000.0
  Create: #Kosten beim Erstellen
    Home: 1000.0
    Portal: 9142.0
    Warp: 9142.0
  NotifyAfterWithdraw: #Definiert, ob man benachrichtig werden soll, wenn Geld abgezogen wird.
    Back: false
    Home: false
    RandomTeleport: false
    Teleport: false
    Warp: false
MustConfirmWarpWhereYouPayForIt: true #Ob beim Warp der Spieler zustimmen muss, wenn es etwas kostet.
Use:
  CountPerm: #Siehe [hier](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-PermissionLevel)
    Home: HIGHEST
    Portal: ADDUP
    Warp: HIGHEST
  FirstSpawn: #Siehe [hier](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-Firstspawn)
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
  EntityTransport: #Ob beim EntityTransport Mechanik eine Art Ticketsystem benutzt wird.
    TicketMechanic: false
  SafeTeleport: #Ob sichere Teleports bei den folgenden Mechaniken benutzt werden soll. Mehr Rechenleistung und Zeit nötig!
    Home: false
    SavePoint: false
    Warp: false
EntityTransport: #Wieviel Ticket pro Entity gebraucht werden.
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
  LoadPortalInRAM: true #Ob Portale in den RAM geladen werden soll. Mit false, kann man keine Portale mehr betreten!
  BackgroundTask:
    RepeatAfterSeconds: 3600 #Wie häufig Portale aktualisiert werden sollen.
  CooldownAfterUse: #Cooldown System für Portale. Aka wie lange Portale im Schnitt für Owner oder Member oder Spieler mit folgenden Perms Cooldown haben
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

# Sprachen
Insgesamt werden etwa 450 Sprachen unterstützt aber nur Deutsch und Englisch sind von Haus aus dabei. Wenn Ihr andere Sprachen nutzt, so könnt ihr mir gerne eure Übersetztung zukommen lassen, dann pflege ich sie ein.
Hier eine bildliche Angabe, welche Sprachen unterstützt werden:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)<br>
Alles in den Sprachdateien, kann natürlicherweise geändert werden.