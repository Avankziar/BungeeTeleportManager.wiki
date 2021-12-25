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
1. Wenn **Use.BTMRespawn** **false** ist, so wird der normale Vanilla Respawn genutzt. Wenn **true** geht es in der Liste weiter.
2. Wenn **Use.PreferSimpleRespawnMechanic** **true** ist, so wird **Use.SimpleRespawnMechanic.RespawnAt** genutzt. Das ist vereinfachte Version und hier wird auch keine Deathzone abgefragt. Heißt, dies wäre die intern Serverübergreifende einzelne Lösung.
3. **Use.PreferSimpleRespawnMechanic** **false** sein, so wird geschaut, ob am Ort des Todes eine oder mehrere Deathzone waren. Falls nicht, so wird wieder die vereinfachte Lösung herangezogen. Wenn nun jedoch eine oder mehrere Deathzone vorhanden sind, wird geschaut, welche die höchste Priorität besitzt. Sollten mehrere Deathzone die gleiche Priorität besitzen(was nicht zu empfehlen ist), dann wird die Deathzone genommen, welche die zuerst erstellte Deathzone ist.