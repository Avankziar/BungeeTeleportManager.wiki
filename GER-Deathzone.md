Deathzone (dt.Todeszone) ist ein Ingame definiert Raum durch zwei Eckpunkte. Es ist somit kein direkt nutzbarer Befehl um sich zu Teleportieren. Diese Mechanik ist für die Wiederbelebung/Respawn des Spielers im Falle seines Todes. Mehr dazu weiter unten.

|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Nein|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Nein|
|Zugriff auf Economy|Nein|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Nein|
|Kann einen sicheren Teleport benutzen|Nein|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|

## Erweitert
Für alle Pluginnutzer, solltet Ihr schon alles mit Deathzone, FirstSpawn und Respawn eingestellt haben, so könnt ihr den Befehl **/deathzonesimulatedeath** nutzen um eure Einstellung zu testen und somit einen simulierten Tod nachvollziehen.

### Ablauf
Wir nehmen an, ein Spieler A stirbt. BTM wird nun durch die [**config_respawn.yml**, link fehlt] gehen um herauszufinden, wie der Spieler wiederbelebt werden soll. 