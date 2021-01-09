# Vorwort
Hier werden komplexeren Teilmechaniken erklärt.

# Config
Die config.yml ist die Haupteinstellungsdatei für das Plugin. Hier nun eine Erklärung zu allem in der Config.<br>

***

>//Hier ist die Sprachangabe. GER für Deutsch und ENG für Englisch. Für alle anderen Sprachen siehe bei Sprachen.<br>
>Language: GER<br>
>Prefix: '&7[&dBungeeTeleportManager&7] &r'<br>
>Bungee: true<br>

>//Das hier ist der Servername des Spigotserver, wie er auf Bungeecord heißt.<br>
>ServerName: wirtschaft

>//Hier werden die PermissionLevel eingestellt. Mehr dazu bei PermissionLevels.<br>
>UseGlobalPermissionLevel: false<br>
>UseServerPermissionLevel: true<br>
>UseWorldPermissionLevel: false<br>
>ServerClusterActive: false<br>
>ServerCluster: wirtschaftsbereich<br>
>ServerClusterList:<br>
>- hub<br>
>- hub_nether<br>
>WorldClusterActive: false<br>
>WorldClusterList:<br>
>- hubCluster<br>
>- farmweltCluster<br>
>hubCluster:<br>
>- hubWorld<br>
>- hubNether<br>

>//Mysql Einstellungen<br>
>Mysql:<br>
>  Status: false<br>
>  Host: 127.0.0.1<br>
>  Port: 3306<br>
>  DatabaseName: database<br>
>  SSLEnabled: false<br>
>  AutoReconnect: true<br>
>  VerifyServerCertificate: false<br>
>  User: admin<br>
>  Password: not_1234567<br>
>  TableNameI: btmHomes<br>
>  TableNameII: btmPortals<br>
>  TableNameIII: btmBack<br>
>  TableNameIV: btmRespawnPoints<br>
>  TableNameV: btmWarps<br>
>  TableNameVI: btmTeleportIgnored<br>
>  TableNameVII: btmSavePoints<br>

#Hier wird deklariert, welche Mechanik und deren Befehle aktiviert werden soll<br>
Use:<br>
  Home: true<br>
  Portal: false<br>
  RandomTeleport: true<br>
  RespawnPoint: true<br>
  SavePoint: true<br>
  Teleport: true<br>
  Warp: true<br>

//Diese Cooldown in Sekunden, gibt an, wielange der Spieler beim Joinen auf einem Server mit nichts interagieren kann.<br>
TPJoinCooldown: 5

//Effekte, welche beim teleport dem Spieler gegeben werden sollen.<br>
GiveEffects:<br>
  BACK:<br>
    Before: true<br>
    After: true<br>
  DEATHBACK:<br>
    Before: true<br>
    After: true<br>
  CUSTOM:<br>
    Before: true<br>
    After: true<br>
  HOME:<br>
    Before: true<br>
    After: true<br>
  SAVEPOINT:<br>
    Before: true<br>
    After: true<br>
  TELEPORT:<br>
    After: true<br>
  WARP:<br>
    Before: true<br>
    After: true<br>
Effectlist:<br>
  BACK:<br>
    Before:<br>
//40 sind die Ticks. 20 Ticks sind eine Sekunde<br>
//1 ist die Stufe des Effekts.<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
    After:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
  DEATHBACK:<br>
    Before:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
    After:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
  CUSTOM:<br>
    Before:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
    After:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
  HOME:<br>
    Before:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
    After:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
  RANDOMTELEPORT:<br>
    Before:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
    After:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
  SAVEPOINT:<br>
    Before:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
    After:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
  TELEPORT:<br>
    After:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
  WARP:<br>
    Before:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>
    After:<br>
    - FIRE_RESISTANCE;40;1<br>
    - DAMAGE_RESISTANCE;40;1<br>

//Bestimmt, wann eine Tpa automatisch abgelehnt wird.<br>
CancelInviteRun: 30

//Wie lange der Cooldown in Sekunden ist, bevor man wieder /back eingeben kann.<br>
BackCooldown: 5

//Wie lange man warten muss und wieder eine Tpa akzeptieren zu können.<br>
TpAcceptCooldown: 3<br>
DeleteDeathBackAfterUsing: true

//Dies ist die Verzögerung beim Teleport in Millisekunden.<br>
MinimumTimeBefore:<br>
  Back: 1000<br>
  DeathBack: 1000<br>
  Home: 1000<br>
  Custom: 1000<br>
  RandomTeleport: 1000<br>
  SavePoint: 1000<br>
  Teleport: 1000<br>
  Warp: 1000<br>

//Die Economyeinstellungen, wieviel was kosten soll.<br>
useVault: true<br>
CostPer:<br>
  BackRequest: 0.0<br>
  HomeTeleport: 0.0<br>
  HomeCreate: 0.0<br>
  RandomTeleport: 0.0<br>
  TeleportRequest: 0.0<br>
  WarpCreate: 0.0v
MustConfirmWarpWhereYouPayForIt: true<br>

//Hier alles zu den Verbotenen Listen. Mehr dazu weiter unten.<br>
UploadForbiddenAreList: true<br>
ForbiddenServerHome:<br>
- hub<br>
- hubTwo<br>
ForbiddenWorldHome:<br>
- hubsworld<br>
- hubsnethder<br>
ForbiddenServerRandomTeleport:<br>
- hub<br>
- hubTwo<br>
ForbiddenWorldRandomTeleport:<br>
- hubsworld<br>
- hubsnether<br>
ForbiddenServerTeleport:<br>
- hub<br><br>
- hubTwo<br><br>
ForbiddenWorldTeleport:<br>
- hubsworld<br>
- hubsnether<br>
ForbiddenServerWarp:<br>
- hubsworld<br>
- hubsnethder<br>
ForbiddenWorldWarp:<br>
- hubsworld<br>
- hubsnethder<br>
Can:<br>
  UpdateBackInForbiddenAreas: true<br>
  UpdateDeathbackInForbiddenAreas: true<br>

//Hier alles zum Randomteleport<br>
RandomTeleport:<br>
  UseSimpleTarget: true<br>
  SimpleTarget: farmwelt;spawn_farmwelt_one@-146.5;60;49.5[]-166.5;80;69.5<br>
  ComplexTarget:<br>
  - spawn>>wirtschaft;spawn@-1070;60;-76[]-1090;74;-90<br>
  - spawn>>wirtschaft;spawn@-1083;67;-83()15<br>
Identifier:<br>
  Click: click<br>
  Hover: hover<br>
Seperator:<br>
  BetweenFunction: '~'<br>
  WhithinFuction: '@'<br>
  Space: +<br>
  HoverNewLine: ~!~<br>
MinimumTimeBeforeRandom:<br>
  Teleport: 2000<br>


***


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
`RandomTeleport:
  UseSimpleTarget: true
  SimpleTarget: farmwelt;farmwelt_one@-146.5;60;49.5[]-166.5;80;69.5
  ComplexTarget:
  - spawn>>wirtschaft;spawn@-1070;60;-76[]-1090;74;-90
  - hub>>wirtschaft;spawn@-1083;67;-83()15`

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