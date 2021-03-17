# Vorwort
Hier werden komplexeren Teilmechaniken erklärt.

# Config
```
Language: ENG #Sprache Mitgeliefert werden GER und ENG, für alle weiteren siehe bei Sprachen
Prefix: '&7[&dBungeeTeleportManager&7] &r'
Bungee: true
ServerName: hub //Der Name des Spigotservers, wie er auf Bungeecord heißt.

//Ab hier beginnen die PermissionLevel. Mehr dazu bei Permissionlevel weiter unten.
UseGlobalPermissionLevel: true
UseServerPermissionLevel: true
UseWorldPermissionLevel: true
ServerClusterActive: false
ServerCluster: economyrange
ServerClusterList:
- hub
- hubTwo
WorldClusterActive: false
WorldClusterList:
- hubCluster
- farmweltCluster
hubCluster:
- hubWorld
- hubNether
farmweltCluster:
- farmworld_1
- farmworld_2

//Mysql und so
Mysql:
  Status: false
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
  TableNameI: btmHomes
  TableNameII: btmPortals
  TableNameIII: btmBack
  TableNameIV: btmRespawnPoints
  TableNameV: btmWarps
  TableNameVI: btmTeleportIgnored
  TableNameVII: btmSavePoints

//Hier kann man einstellen, welche Mechanik und dere zugehörige Befehle genutzt werden sollen. Portal und Respawnpoint sind ohne Funktion
Use:
  Back: true
  Deathback: true
  Home: true
  Portal: false
  RandomTeleport: true
  RespawnPoint: true
  SavePoint: true
  Teleport: true
  Warp: true

//Die Sekundenzahl, wielange der Spieler nach dem Serverjoin mit nichts interagieren kann.
TPJoinCooldown: 5

//Hier können alle Effekte eingestellt werden, die beim Teleportieren dem Spieler geben werden soll.
GiveEffects:
  BACK:
    Before: true
    After: true
  DEATHBACK:
    Before: true
    After: true
  CUSTOM:
    Before: true
    After: true
  HOME:
    Before: true
    After: true
  SAVEPOINT:
    Before: true
    After: true
  TELEPORT:
    After: true
  WARP:
    Before: true
    After: true
Effectlist:
  BACK:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  DEATHBACK:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  CUSTOM:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  HOME:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  RANDOMTELEPORT:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  SAVEPOINT:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  TELEPORT:
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
  WARP:
    Before:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1
    After:
    - FIRE_RESISTANCE;40;1
    - DAMAGE_RESISTANCE;40;1

//Die Zahl in Sekunden, wann eine Tpa Anfrage ablaufen soll.
CancelInviteRun: 15

//Die Zahl in Sekunden, wie lange man warten muss um wieder /back eingeben zu können.
BackCooldown: 5

//Die Zahl in Sekunden, wie schnell man Tpa akzeptieren kann.
TpAcceptCooldown: 3

//Die Einstellung, ob der Deathback nach dem Benutzten gelöscht werden soll.
DeleteDeathBackAfterUsing: true

//Hier sind alle Verzögerungen in Millisekunden, die vor dem Teleport auftreten.
MinimumTimeBefore:
  Back: 2000
  DeathBack: 2000
  Custom: 2000
  Home: 2000
  RandomTeleport: 2000
  SavePoint: 2000
  Teleport: 2000
  Warp: 2000

//Alle Economy Dinge
useVault: true
CostPer:
  BackRequest: 100.0
  HomeTeleport: 100.0
  HomeCreate: 1000.0
  RandomTeleport: 100.0
  TeleportRequest: 100.0
  WarpCreate: 9142.0
MustConfirmWarpWhereYouPayForIt: true

//Noch ohne funktion
NotifyPlayerWhenUseHome: false
NotifyPlayerWhenUseTPA: true

//Verbotene Listen. Mehr dazu unten.
//Wenn false, dann lädt der Server die Verbotenen listen auf Bungeecord NICHT hoch!
UploadForbiddenAreList: true
ForbiddenServerHome:
- hub
- hubTwo
ForbiddenWorldHome:
- hubsworld
- hubsnethder
ForbiddenServerRandomTeleport:
- hub
- hubTwo
ForbiddenWorldRandomTeleport:
- hubsworld
- hubsnether
ForbiddenServerTeleport:
- hub
- hubTwo
ForbiddenWorldTeleport:
- hubsworld
- hubsnether
ForbiddenServerWarp:
- hubsworld
- hubsnethder
ForbiddenWorldWarp:
- hubsworld
- hubsnethder
//Extra Boolean um zu definieren ob Back und Deathback in verbotenen Welten/Server überhaupt aktualisiert werden. Gilt NICHT für SavePoints.
Can:
  UpdateBackInForbiddenAreas: true
  UpdateDeathbackInForbiddenAreas: true

//RandomTeleport. Mehr dazu unten.
RandomTeleport:
  UseSimpleTarget: true
  SimpleTarget: ServerTarget;WorldTarget@500;50;500[]-500;255;-500
  ComplexTarget:
  - WorldOne>>ServerTarget;WorldTarget@500;50;500[]-500;255;-500
  - WorldTwo>>ServerTarget;WorldTarget@500;50;500()50

//Do not touchy!
Identifier:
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
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)

# Forbidden List
Bei den Verbotenen Listen gibt es zwei unterschiedliche Aufgaben. Einmal das verhindern, das Bspw. Homes und Warps angelegt werden können auf Welt x und Server y. Zum anderen kann somit kontrolliert werden, wann das Back und Deathback gespeichert werden soll.

Was folgt sind für jede Mechanik, wie sie auf einen Server und Welt reagieren, wenn diese auf den Verbotenen Listen der jeweiligen Mechanik stehen.
|Mechanik|Beschreibung|
|--------|--------|
|Back & Deathback|Beim Back oder Deathback geht das Plugin alle anderen Mechaniken durch und schaut nach ob bei diesem der Server oder die Welt, wo such der Spieler befindet, sich auf einer Verbotenen Liste befindet. Falls ja, wird das Back bzw. Deathback nicht gespeichert/aktualisiert.|
|Custom und Savepoint|Bei diesen Mechaniken wird generell die Verbotenen Listen ignoriert. ACHTUNG! Aber bei allen Savepoint wird auch automatisch KEIN Back angelegt!|
|Home|Sollte der Server/Welt auf der Verbotenen Liste befinden, können keine Homes angelegt werden sowie werden keine Backs (beim /home) gespeichert/aktualisiert.|
|RandomTeleport|Sollte der Server/Welt auf der Verbotenen Liste befinden, kann kein /randomteleport ausgefüghrt werden. Dementsprechen werden dadurch natürlich auch keine Backs gespeichert, da der Befehl erst garnicht ausgeführt werden kann.|
|Tpa|Sollte der Server/Welt auf der Verbotenen Liste befinden, kann kein /tpa bzw. /tpahere ausgeführt werden. Dabei richtet sich das Plugin an den Zielspieler.|
|Tp|Sollte der Server/Welt auf der Verbotenen Liste befinden, werden keine Backs (beim /tp oder /tphere) gespeichert.|
|Warp|Sollte der Server/Welt auf der Verbotenen Liste befinden, können keine Warps angelegt werden sowie werden keine Backs (beim /warp) gespeichert/aktualisiert.|

# PermissionLevel
PermissionLevels gelten nur für Homes und Warps und sind in drei Level aufgeteilt: Welt, Server und Global.
Diese stehen respektiv für die Minecraft Welt, den Spigotserver und das gesamte Bungeecord-Servernetzwerk.
Wird nun /home oder /warp eingegeben und man hat nicht die BypassPermission "TooMany", läuft intern im Plugin die Abfrage auf welchen ebenen der Spieler wieviele Homes oder Warps er hat. Das Plugin fängt immer zuerst bei dem Globalen Level an (sofern es aktiviert ist).<br>
Nun wird geschaut, ob der Spieler durch die Permission "btm.count.home.global.(Zahl)" weniger oder gleich viele Homes hat wie die Permission es vorgibt.
Solange er nicht mehr Homes hat, passiert er dieses Level und kann ein Level weiter runter.

Nach dem Globalen Level kommt der ServerLevel. Hier ist das gleiche Prinzip. Der einzige Unterschied ist hier, dass man anstatt die Zahl am Ende der Permission, davor noch den Servernamen oder den ServerCluster schreiben muss. Bspw. so "btm.count.home.server.(Servernamen oder ServerClusternamen).(Zahl)". Zu den Cluster mehr weiter unten. Kurzum bedeutet das, dass beim Spieler nun alle Homes/Warps anhand des Servers gezählt werden. Sollte er auch auf diesem Level weniger oder gleich viele Homes haben, kann er zum letzten Level vordringen.

Das letzte Level ist das Weltenlevel. Auch wieder das gleiche Prinzip und wieder werden hier entweder der Weltenname oder der WeltenClustername plus die Zahl bei einer Permission gebraucht. Bspw. "btm.count.home.world.<Weltenname oder Weltenclustername". Aber Achtung! die Welten sind nicht an die Server gekoppelt, sollten also 2 Welten unterschiedlicher Server gleiche Namen besitzten, so wird das NICHT unterschieden!

## Cluster
Cluster sind nichts anderes als Gruppen. Diese Teilmechanik sorgt dafür, dass bei dem Serverlevel oder dem Weltenlevel man mehrere Server/Welten in eine Gruppe packen kann um somit diese als "einen" Server/Welt zu zählen.
Bspw. Falls man auf einem Server den Wirtschaftbereich aus Hauptserver und Farmweltserver hat, kann man dies zusammenfassen. Dadurch kann man diesen Teil effizent vom bspw. Skyblock-Teil abspalten was Home und Warp-Anzahl angeht.

# RandomTeleport
Der RandomTeleport wird immer pro Server in dessen Config definiert.
```RandomTeleport:
  UseSimpleTarget: true
  SimpleTarget: farmwelt;farmwelt_one@-146.5;60;49.5[]-166.5;80;69.5
  ComplexTarget:
  - spawn>>wirtschaft;spawn@-1070;60;-76[]-1090;74;-90
  - hub>>wirtschaft;spawn@-1083;67;-83()15
```

Beim RandomTeleport gibt es zwei Varianten, einmal das einfache Ziel und einmal das Komplexe Ziel.
Beim einfachen Ziel nutzt man einfach das "SimpleTarget". Dies Teleportiert den Spieler immer nun zu dem einem angegebenen Ziel.
Will man aber nun immer pro Welt unterscheiden, so nimmt man den Komplexen Weg.

## SimpleTarget
Beim einfachen Ziel muss der "UseSimpleTarget: true" sein. Der String "farmwelt;farmwelt_one@-146.5;60;49.5[]-166.5;80;69.5" definiert dann das Ziel.
* farmwelt;farmwelt_one steht für den Server sowie die Zielwelt.
* -146.5;60;49.5[]-166.5;80;69.5 steht für einen Raum randomTeleport. Dabei sind die 2 Punkte des Raumes durch "[]" getrennt. Möchte man aber keinen Raum Randomteleport sondern einen Radius randomteleport, kann man "-146.5;60;49.5()15" einstellen. Die "()" stehen dabei für den Kreis mit dem Radius 15.

## ComplexTarget
Beim komplexen Ziel muss der "UseSimpleTarget: false" sein.
Nun kann man per Liste soviele Ziele deklarieren wie man möchte. Dabei ist der Name VOR dem ">>" der Weltenname, wo sich der Spieler gerade befindet.
Der Rest ist gleich gehalten wie beim SimpleTarget.

# Warp
Warp nehmen einen speziellen Platz im Plugin ein. Denn einerseits sind sie sehr variabel einstellbar, andererseits sind sie für Spielernutzung geschrieben worden. Natürlich kann es auch nur für Admins benutztbar sein, aber der Fokus war auf die Spieler gesetzt.<br>
Deshalb haben Warp neben dem Namen und der Location auch einen Eigentümer, eine setztbare Permission (eher was für Admins), ein setztbares Passwort, ein setztbaren Preis (welcher dem Spieler abgezogen wird, welcher /warp benutzt), dazu können sie versteckt werden, haben eine Mitgliederliste und eine Blackliste (Gesperrte Spieler).<br>
Deshalb gibt es viele verschiedene Zustände, was wann eintrifft und was nicht.<br>
Zu Beginn gibt es nur zwei valide Zustände. Entweder man ist der Eigentümer des Warps oder per Bypass Permission ein Admin. Trifft einem von beidem zu, kann man den Warp per Befehle komplett verändern. Namen, Permissions etc.

Beim eigentlichen Warp kommt nun mehr zum Tragen. Dabei gibt es folgende Rollen:
* Admin bzw. Owner, diese sind gleichgestellt
* Mitglied
* Blacklist
* Normaler Spieler (Kein Mitglied)

Sofern man Admin oder Owner ist, wird alles übersprungen. Bedeutet, keinen Permission- oder Passwortabgleich, Kosten werden nicht abgezogen etc.
Ist man auf der Blackliste (Auch als Owner), kann man den Warp nicht mehr nutzten. Außer man hat die Bypasspermission für Blacklisten oder kann den Warp Blacklisten ändern.
Nun zu den eigenlichen Abläufen:
|Zustand|Rolle|Beschreibung|
|-----|-----|-----|
|Warp ist ohne Permission, Passwort, Kosten, nicht Versteckt|Mitglied|Man wird Teleportiert|
||Kein Mitglied|Man wird Teleportiert|
|Warp ist mit Permission, aber ohne Passwort, Kosten, nicht Versteckt|Mitglied|Sofern man nicht die Permission hat, kann man nicht teleportiert werden.|
||Kein Mitglied|Sofern man nicht die Permission hat, kann man nicht teleportiert werden.|
|Warp ist ohne Permission, mit Passwort, aber ohne Kosten, nicht Versteckt|Mitglied|Man braucht kein Passwort angeben. Durch den Mitgliedstatus wird man einfach Teleportiert.|
||Kein Mitglied|Sofern man das Passwort nicht kennt, bzw. nicht korrekt eingibt, kann man sich nicht Teleportieren.|
|Warp ist ohne Permission, ohne Passwort, aber mit Kosten, nicht Versteckt|Mitglied|Man kann sich einfach Teleportieren. Es werden keine Kosten abgezogen.|
||Kein Mitglied|Man muss vor dem Teleport bezahlen, sowie falls die Config das bei "MustConfirmWarpWhereYouPayForIt" true ist, muss der Spieler zusätztlich noch "bestätigen" bzw. "confirm" als Argument hinzufügen.|
|Warp ist ohne Permission, ohne Passwort, ohne Kosten, aber Versteckt|Mitglied|Kann sich teleportieren.|
||Kein Mitglied|Kann sich nicht teleportieren. Sowie der Warp wird nicht als Tabvorschlag angezeigt.|

Bedenkt aber, man muss in der Config Vault an haben, sonst wird der Preis ignoriert.

# BTM-Events & Hooks
Das Plugin verbindet sich automatisch mit Vault. Dazu, wenn das Plugin AdvanceEconomyPlus installiert ist, werden die Beträger, welches bei Erstellung von Homes und Warp sowie deren Benutzung anfallen in dem beiden Logs eingetragen.

Dazu besitzt das Plugin auch eine Api. dazu ruft ihr einfach eins der zwei Events auf, welches das Plugin zu Verfügung stellt. Beide Events werden vom Plugin selbst abgehört und auch Serverübergreifend teleportiert.

Beide Events agieren mit der EventPrority.HIGHEST, also als letztes. Somit könnt ihr diese auch abfagen, falls gewollt. Jedoch werden plugin interne Teleportationen zu Homes und Warps noch nicht in Events bearbeitet.
```
Bukkit.getPluginManager().callEvent(new PlayerTeleportToPlayerEvent(player, toPlayerUUID, toPlayername));
Bukkit.getPluginManager().callEvent(new PlayerTeleportToPositionEvent(player, server, location, preMessage, postMessage));
```

# Yaml Click- and HoverEvents
In den config.yml sind verschiedene Seperatoren und Erkennungszeichen vorhanden. Diese könnt ihr natürlich verwändern, jedoch beziehe ich mich hier auf die Defaults.

ClickEvent:
Ein Click Event, ist wenn man auf ein Wort oder Satz mit der Maus klick und dann entweder eine Webseite aufgerufen wird, ein Befehl ausgeführt wird oder etwas in deine ChatZeile vorgeschlagen wird. Die Aktionen kannst du hier nach lesen.

Bei Default sie ein ClickEvent so aus:<br>
`§c/dsgvolink~click@RUN_COMMAND@/dsgvolink`<br>
Der Seperator zwischen den Funktionen ist das ~ Symbol.<br>
Der Seperator in den Funktion ist das @ Symbol.<br>
Das §c/dsgvolink ist dabei das angezeigte Wort im Chat.<br>
`click@RUN_COMMAND@/dsgvolink` ist das eigentliche ClickEvent.<br>
Das click ist das Erkennungswort für das ClickEvent.<br>
Das RUN_COMMAND ist die Aktion, welche das ClickEvent machen soll. In diesem Fall soll ein ein Befehl direkt ausführen.<br>
Der letzte Teil /dsgvolink ist das was als Befehl ausgeführt werden soll.

HoverEvent:<br>
Ein Hover Event ist ein Text welcher über der Chat Nachricht angezeigt wird, wenn man mit der Maus über das Wort oder den Satz "hovert". Die Aktionen kannst du hier nach lesen. Jedoch wird nur das SHOW_TEXT unterstützt.

Bei Default sieht ein HoverEvent so aus:<br>
`§c/dsgvolink~hover@SHOW_TEXT@Hover.Message.LineTwo`<br>
Der Seperator zwischen den Funktionen ist das ~ Symbol.<br>
Der Seperator in den Funktion ist das @ Symbol.<br>
Das §c/dsgvolink ist dabei das angezeigte Wort im Chat.<br>
Das hover ist das Erkennungswort für das HoverEvent.<br>
Das SHOW_TEXT ist die Aktion des Hovers.<br>
Der Hover.Message.LineTwo ist der Datei-Pfad welche HoverMessage angezeigt werden soll. Ist dieser Pfad fehlerhaft, wird es ein Nullpointer Fehler in der Konsole werfen.

HoverEvent Neue Linie:<br>
Man kann in Hover Nachrichten neue Linie mit einem bestimmten Seperator erreichen.

Bei Default sieht das so aus:<br>
&eKlicke hier um den Befehl &c/dsgvolink &edirekt auszuführen.~!~&eDieses leitet dich dann zu den DSGVO Richtlinien weiter.<br>
Dabei bedeutet das Kombinationssymbol ~!~ eine Neue Linie. Aber Achtung, eine neue Linie, kann derzeit nur in einem HoverEvent erzeugt werden.