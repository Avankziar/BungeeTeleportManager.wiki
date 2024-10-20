Portale sind neben Warps und Homes klassische Teleportmöglichkeiten. Anderes als Warps und Homes, wird aber kein Befehl ausgeführt um sich zu den jeweiligen Zielpunkten zu teleportieren. Deshalb bedarf es ein wenig mehr Aufwand um Portale zu erstellen. Ich füge hinzu, dass auch Portale so geschrieben wurden, dass theoretisch Spieler Portale erstellen und einstellen können. Jedoch auf wie bei den Warps, kann man das auch nur den Admins überlassen.

[[Befehle|GER-Command#portal]]

|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Ja|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Ja|

### Erweitert
Portale beinhalten viele Einstellungsmöglichkeiten, die wie folgt sind:
* Namen
* Eigentümer => Falls kein Eigentümer vorhanden sein soll, einfach **null** (Als Wort, nicht zahl) einstellen.
* Permission
* Zugangstyp (Offen, Geschlossen)
* Mitglieder
* Gesperrte Spieler (Blacklist)
* Kategorie
* Triggerblock => Material, welches den Teleport im Portal auslöst
* Preis pro Nutzung => Preis den man beim Teleport zahlt. Maximaler Preis per Config einstellbar.
* Throwback => Die Stärke womit Spieler vom Portal weggescheudert werden, wenn er das Portal nicht benutzen darf oder es nicht korrekt eingestellt ist.
* ProtectionRadius => Schutztradius, in dem keine Entity explodieren kann sowie Wasser und Lava nicht laufen kann.
* Sound => Sound welcher gespielt werden soll beim PortalTeleport.
* SoundCategory => Die SoundCategory des Sound, welches beim PortalTeleport gespielt wird.
* DefaultCooldown => Der Benutzungscooldown, welche für dieses Portal gilt, wenn kein Cooldown von der Config gilt.
* TargetTyp => Die Definition, wohin das Portal teleportieren soll.
* TargetInformation => Die Zusatzinformation, für den Zielteleport.
* PostTeleportMessage => Die Nachricht, welche man nach dem Teleport bekommt.
* AccessDenialMessage => Die Nachricht, welche man bei einer Zugriffsverweigerung bekommt. (Jedoch nicht bei allen)
* PostTeleportExecutorCommand => Der Wert *PLAYER* oder *CONSOLE*, welche bestimmt als was der PostTeleportCommand ausgeführt wird.
* PostTeleportExecutionCommand => Der PostTeleportCommand an sich, aka der Befehl welcher ausgeführt werden soll, wenn man den Teleport abgeschlossen hat.
* Erster Eckpunkt des Portals
* Zweiter Eckpunkt des Portals
* Eigener Ausgangspunkt => Der Punkt, wo man herauskommt, wenn das Portal das Ziel eines anderen Portals ist.

### Portal erstellen
Um ein Portal zu erstellen, nutzt man zuerst den **/portalmode** Befehl. Dieser versetzt einen in den Modus um die 2 Eckpunkte, links und rechtsklick, zu erstellen. Sollten beide gesetzt sein, kann man das Portal nun über die klickbare Nachricht erstellen. Danach sollte man alle anderen Eigenschaften des Portals bearbeiten, mehr dazu bei den Befehlen.

### Portalziel setzten
Um ein Portalziel zu setzten wird der Befehl **/portalsettarget** benutzt.<br>
Das erste Argument ist das Portal, bei dem das Ziel gesetzt wird. Das nächste Argument ist eine Auswahl möglicher Zieltypen, die sind:
* BACK > Teleportiert den Spieler zu seiner Backlocation.
* DEATHBACK > Teleportiert den Spieler zu seiner DeathBacklocation. Falls er nicht vorher gestorben wird, ist dieser Teleport nicht möglich.
* COMMAND > Führt einen Befehl aus. Sollte der Befehl keine Teleport ausführen, wird der Spieler vom Portal zurückgeworfen.
* FIRSTSPAWN > Teleportiert den Spieler zu dem FirstSpawn des Server, welcher angegeben wurde. (Falls dieser vorhanden ist)
* HOME > Teleportiert den Spieler zu seinem Home, welcher angegeben wurde. (Falls dieser vorhanden ist, oder wenn keiner angegeben wurde das priorisierte Home eines jeden Spielers)
* LOCATION > Teleportiert den Spieler zu dem Ort, welcher "angegeben" wurde. Falls ein Ort auf einem Anderen Server angegeben wurde, so ist es auf dem Server, wo das Portal steht noch der /portalupdate Befehl durchzuführen, da anderenfalls das Portal diese Änderung nicht mitbekommen hat.
* PORTAL > Teleportiert den Spieler zu dem angegeben Portal, dessen eigener Austrittspunkt gewählt wird.
* RANDOMTELEPORT > Teleportiert den Spieler zu dem RandomTeleport, welcher angegeben wurde. (Falls dieser vorhanden ist).
* RESPAWN > Teleportiert den Spieler zu dem Respawn, welcher angegeben wurde. (Falls dieser vorhanden ist).
* SAVEPOINT > Teleportiert den Spieler zu dem SavePoint des Spieler, welcher angegeben wurde. (Falls dieser vorhanden ist, falls keiner angegeben wurde, wird der letzte SavePoint des Spielers genutzt.).
* WARP > Teleportiert den Spieler zu dem Warp, welcher angegeben wurde. (Falls dieser vorhanden ist).

Sollte man BACK, DEATHBACK und LOCATION  wählen muss kein Zusatzargument angegeben werden.<br>
Bei PORTAL, WARP, FIRSTSPAWn und RESPAWN muss ein weiteren Zusatzargument angegeben werden, welches das Ziel Portal/Warp etc. bestimmt.<br>
Bei HOME, SAVEPOINT und RANDOMTELEPORT kann ein weiteres Zusatzargument angegeben werden, falls aber nicht wird das Spielereigene priorisierte Home, den letzten SavePoint oder der Default RandomTeleport genommen.<br>
Beim COMMAND muss mindestens 1 weiteres Zusatzargument stehen, es können aber unbegrenzt viele Argumente stehen, je nach dem wie lang der Befehl ist. Bedenkt, der / darf nicht davor stehen! Heißt aus bspw. "/warp spawn" wird "warp spawn". (Es ist aber schlauer bei anstatt eines Warp Befehls die WARP Mechanik anzugeben.

Bedenkt, alle Änderungen eines Portals auf einem Server, wo das Portal aber NICHT steht, müssen auf dem Server wo das Portal steht per /portalupdate aktualisiert werden!

# PostTeleportMessage
Nach dem Teleport kann man dem Spieler eine Nachricht ausgeben lassen. Bei dieser Nachricht kann man mehrere Replacer nutzen, darunter:
* %player% : Spielernamen, welcher das Portal benutzt 
* %portalname% : Portalname, welches benutzt wird. 
* %price% : Preis der für das Benutzen des Portals bezahlt wurde (vorrausgesetzt man ist nicht Eigentümer, Mitglied oder hat BypassPerm 
* %cooldown% : Die Zeit, bis man wieder das Portal benutzen kann in dd.MM.yyyy-HH:mm:ss Format 
* %category% : Die Kategorie des Portals
* %permission% : Die Permission des Portals

Aber Achtung! PostTeleportMessage können nur bei den Targettypen  FIRSTSPAWN, RESPAWN, HOME, PORTAL, LOCATION, SAVEPOINT und WARP verwenden werden. BACK, DEATHBACK, COMMAND und RANDOMTELEPORT sind wegen ihrer Art der Funktion nicht an dieser Nachrichtenausgabe beteiligt.

# AccessDenialMessage
AccessDenialMessage, ist die einstellbare Nachricht, welche in verschiedenen Situationen dem Spieler gesendet werden, welcher das Portal nicht benutzen kann, sofern sie eingestellt ist.<br>
Replacer sind:
* %player% : Spielername
* %portalname% : Portalname

Gesendet wird sie wenn:
* der Spieler auf der Blackliste steht.
* der Spieler die Portalpermission nicht hat, sowie kein Eigentümer ist und/oder BypassPerm hat.
* das Portal geschlossen ist, sowie kein Eigentümer, kein Mitglied ist und/oder BypassPerm hat.
* HOME: das angesteuerte Home beim Spieler nicht existiert.
* PORTAL: für alle PORTAL Mechanik AccessDenialMessage, wird die vom ANGESTEUERTEN Portal genommen, nicht von dem, welches benutzt wird.
* PORTAL: das angesteuerte Portal der Spieler dort auf der Blacklist steht, sowie kein Eigentümer ist und/oder BypassPerm hat.
* PORTAL: der Spieler hat vom angesteuerten Portal die gesetzte Permission nicht, sowie kein Eigentümer ist und/oder BypassPerm hat.
* PORTAL: das angesteuerte Portal ist geschlossen, sowie kein Eigentümer ist und/oder BypassPerm hat.
* RANDOMTELEPORT: der angesteurte Randomteleport hat eine Permission, welches der Spieler nicht besitzt.
* RANDOMTELEPORT: wenn der Randomteleport nicht angesteurt werden konnte. (Er war nicht sicher, Welt existiert nicht etc.)
* WARP: Alle folgenden WARP AccessDenialMessage können erscheinen, solange man kein Eigentümer des Warps ist oder keine BypassPerm hat und ...
* WARP: der Spieler auf der Blackliste steht.
* WARP: der Spieler die Permission des Warp nicht besitzt.
* WARP: der Warp ist versteckt und der Spieler ist kein Mitglied des Warps.
Sie wird nicht gesendet wenn:
* der Spieler auf dem Portal in Cooldown ist.
* die ForbiddenList die Nutzung der Portale untersagt.
* der Spieler zuviele Portale hat (Er müsste erst Portale löschen)
* der Spieler nicht genug Geld für die Benutzung hat (Im Falle die Benutzung des Portal kosten Geld UND in der config.yml ist UseVault: true)
* PORTAL: das angesteuerte Portal, dessen Ausgangspunkt ist nicht gesetzt.
* SAVEPOINT: der angesteuerte SavePoint existiert nicht.
* WARP: der angesteuerte Warp existiert nicht.