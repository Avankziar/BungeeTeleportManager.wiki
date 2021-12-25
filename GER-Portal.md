Portale sind neben Warps und Homes klassische Teleportmöglichkeiten. Anderes als Warps und Homes, wird aber kein Befehl ausgeführt um sich zu den jeweiligen Zielpunkten zu teleportieren. Deshalb bedarf es ein Wenig mehr Aufwand um Portale zu erstellen. Ich füge hinzu, dass auch Portale so geschrieben wurden, dass theoretisch Spieler Portale erstellen und einstellen können. Jedoch auf wie bei den Warps, kann man das auch nur den Admins überlassen.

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
* DefaultCooldown => Der Benutzungscooldown, welche für dieses Portal gilt, wenn kein Cooldown von der Config gilt.
* TargetTyp => Die Definition, wohin das Portal teleportieren soll.
* TargetInformation => Die Zusatzinformation, für den Zielteleport.
* PostTeleportMessage => Die Nachricht, welche man nach dem Teleport bekommt.
* AccessDenialMessage => Die Nachricht, welche man bei einer Zugriffsverweigerung bekommt. (Jedoch nicht bei allen)
* Erster Eckpunkt des Portals
* Zweiter Eckpunkt des Portals
* Eigener Ausgangspunkt => Der Punkt, wo man herauskommt, wenn das Portal das Ziel eines anderen Portals ist.

### Portal erstellen
Um ein Portal zu erstellen, nutzt man zuerst den **/portalmode** Befehl. Dieser versetzt einen in den Modus um die 2 Eckpunkte, links und rechtsklick, zu erstellen. Sollten beide gesetzt sein, kann man das Portal nun über die klickbare Nachricht erstellen. Danach sollte man alle anderen Eigenschaften des Portals bearbeiten, mehr dazu bei den Befehlen.

### Portalziel setzten
Um ein Portalziel zu setzten wird der Befehl **/portalsettarget** benutzt.<br>
Das erste Argument ist das Portal, bei dem das Ziel gesetzt wird. Das nächste Argument ist eine Auswahl möglicher Zieltypen, die sind:
* BACK
* DEATHBACK
* COMMAND
* FIRSTSPAWN
* HOME
* LOCATION
* PORTAL
* RANDOMTELEPORT
* RESPAWN
* SAVEPOINT
* WARP

Sollte man BACK, DEATHBACK und LOCATION muss kein Zusatzargument angegeben werden.<br>
Bei PORTAL, WARP, FIRSTSPAWn und RESPAWN muss ein weiteren Zusatzargument angegeben werden, welches das Ziel Portal/Warp etc. bestimmt.<br>
Bei HOME, SAVEPOINT und RANDOMTELEPORT kann ein weiteres Zusatzargument angegeben werden, falls aber nicht wird das Spielereigene priorisierte Home, den letzten SavePoint oder der Default RandomTeleport genommen.<br>
Beim COMMAND muss mindestens 1 weiteres Zusatzargument stehen, es können aber unbegrenzt viele Argumente stehen, je nach dem wie lang der Befehl ist. Bedenkt, der / darf nicht davor stehen!