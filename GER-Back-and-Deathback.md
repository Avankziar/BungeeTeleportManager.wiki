Die **(Death-)Back-Mechanik** besteht aus 2 Befehlen welches dem Spieler erlauben an ihrem letzten Aufenthaltsort bzw. Todesort zurückzukehren.<br>
Da es nur den letzten Ort ansteuert gibt es pro Spieler nur 1 Back und 1 Deathback und den Deathback nur, wenn vorher der Spieler gestorben ist.<br>
Dazu ist der Deathback nur im RAM des Bungeecords Servers gespeichert. Sobald dieser herunterfährt, sind alle noch ausstehenden Deathbacks gelöscht.
Dagegen ist der Back in der Datenbank gespeichert, ABER die Ausführung von beiden Back und Deathback findet ausschließlich auf dem Proxy (Bungee/Velocity) statt.

Bitte bedenkt, wenn man an einem gefährlichen Ort gestorben ist, kann es sein, dass wenn man unvorbereitet dort zurückkehrt, wieder stirbt.

[[Hier zu den Befehlen]|[GER-Command#back]]

## Back
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Teils, nur Befehle werden deaktiviert.|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Ja|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|
|Extern Callable Event|Nein|

## Deathback
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Nein|
|Per Config ausschaltbar|Nein|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Nein|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|
|Extern Callable Event|Nein|