Deathzone (dt.Todeszone) ist ein Ingame definiert Raum durch zwei Eckpunkte. Es ist somit kein direkt nutzbarer Befehl um sich zu Teleportieren. Diese Mechanik ist für die Wiederbelebung/Respawn des Spielers im Falle seines Todes. Mehr dazu weiter unten.

[[Befehle|GER-Command#deathzone]]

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

# Erstellen einer Deathzone
Um eine Deathzone korrekt zu erstellen, muss man sich erst die **config_respawn** Datei anschauen. Dort findet man den *DeathFlowChart* Pfad.<br>
Dort erstellt man einen neuen Subpfad. Dieser Name *DeathFlowChart.<Name>* ist später wichtig. In diesem Subpfad kann man nun eine Reihenfolge an Dinge deklarieren. Diese Reihenfolge setzt fest, wie die spätere Deathzone agiert. Siehe weiter unten was die möglichen Variabeln sind.

## Beispiel:
Wir nehmen an, das eine DeathZone erstellt wurde:<br>
`/deathzonecreate <Name> <Configpfad> <Kategorie> <Subkategorie>` => */deathzonecreate spawn Spawn Normal Normal*<br>
`/deathzonesetpriority <Name> <Priorität>` => */deathzonesetpriority spawn 100* (Priorität wird absteigend abgearbeitet)<br>
Auch nehmen wir an, dass folgende config_respawn.yml Einstellungen angenommen wurden:<br>
`Use.BTMRespawn` => **true**<br>
`Use.PreferSimpleRespawnMechanic` => **false**
```
DeathFlowChart:
  Spawn:
  - SAVEPOINT_NEWEST
  - RESPAWN_CLOSEST
  - FIRSTSPAWN
```
In diesem Beispiel würde die DeathZone **spawn** folgendes beim Tod des Spielers durchlaufen. Sofern dieser innerhalb der Grenzen der DeathZone starb.<br>
Es wurde durch die config_respawn.yml Einstellung schon festgelegt, dass die BTM Respawn Mechanik genutzt wird sowie auch dass die DeathFlowChart genutzt werden soll. Die DeathZone *spawn* ist mit dem DeathFlowChart *Spawn* gekoppelt.<br>
Bedeutet, zuerst wird nach dem **neuesten SavePoint** geschaut.<br>
Sollte dieser nicht vorhanden sein, wird nach dem **nähsten Respawn** geschaut.<br>
Sollte auch dieser nicht vorhanden sein, wird nach dem **Servereigenen FirstSpawn** geschaut.<br>
Wir nehmen an dieser existiert. Dann wird der Spieler nach dem Wiederbeleben dorthin teleportiert.

# Erweitert
Für alle Pluginnutzer, solltet Ihr schon alles mit Deathzone, FirstSpawn und Respawn eingestellt haben, so könnt ihr den Befehl **/deathzonesimulatedeath** nutzen um eure Einstellung zu testen und somit einen simulierten Tod nachvollziehen.

## Ablauf
Wir nehmen an, ein Spieler A stirbt. BTM wird nun durch die **config_respawn.yml** gehen um herauszufinden, wie der Spieler wiederbelebt werden soll.
1. Wenn **Use.BTMRespawn** **false** ist, so wird der normale Vanilla Respawn genutzt. Wenn **true** geht es in der Liste weiter.
2. Wenn **Use.PreferSimpleRespawnMechanic** **true** ist, so wird **Use.SimpleRespawnMechanic.RespawnAt** genutzt. Das ist vereinfachte Version und hier wird auch keine Deathzone abgefragt. Heißt, dies wäre die intern Serverübergreifende einzelne Lösung.
3. **Use.PreferSimpleRespawnMechanic** **false** sein, so wird geschaut, ob am Ort des Todes eine oder mehrere Deathzone waren. Falls nicht, so wird wieder die vereinfachte Lösung herangezogen. Wenn nun jedoch eine oder mehrere Deathzone vorhanden sind, wird geschaut, welche die höchste Priorität besitzt. Sollten mehrere Deathzone die gleiche Priorität besitzen(was nicht zu empfehlen ist), dann wird die Deathzone genommen, welche die zuerst erstellte Deathzone ist.
4. Die Deathzone ist nun gefunden und geladen. Nun wird durch die Deathzone herausgefunden welcher der ConfigPfade **DeathFlowChart.<Name>** benutzt wird. Es kann eine unbegrenzte Abfolge an SavePoint, FirstSpawn oder Respawn genommen werden mit verschiedenen Funktionen, mehr weiter unten.
5. Sofern nun der Wiederbelebungspunkt geladen werden kann, wird der Spieler bei seiner Wiederbelebung dort wiederbelebt. Sollte der jeweilige Wiederbelebungsort nicht geladen werden können, so wird der nächste in der Reihe probiert. Sollten alle eingetragenen nicht funktionieren, wird Vanilla wiederbelebt.

## Mögliche Variabeln
* SAVEPOINT_NEWEST => Steuert den neuesten Savepoint des Spielers an.
* SAVEPOINT:Name => Steuert den SavePoint <Name> des Spielers an.
* FIRSTSPAWN =>  Steuert den Fristspawn des Servers an, wo sich der Spieler befindet.
* FIRSTSPAWN:Servername => Steuert den Firstspawn des Servers <Name> an.
* RESPAWN_CLOSEST => Steuert den nähesten Respawn an.
* RESPAWN_FARTHEST => Steuert den entferntesten Respawn an.
* RESPAWN_HIGHSTPRIO => Steuert den Respawn mit der höchsten Priorität an.
* RESPAWN_LOWESTPRIO => Steuert den Respawn mit der niedrigsten Priorität an.
* RESPAWN:Name => Steuert den Respawn <Name> an.