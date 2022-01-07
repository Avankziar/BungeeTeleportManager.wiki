Die **(Death-)Back-Mechanik** besteht aus 2 Befehlen welches dem Spieler erlauben an ihrem letzten Aufenthaltsort bzw. Todesort zurückzukehren.<br>
Da es nur den letzten Ort ansteuert gibt es pro Spieler nur 1 Back und 1 Deathback und den Deathback nur, wenn vorher der Spieler gestorben ist.<br>
Dazu ist der Deathback nur im RAM des Bungeecords Servers gespeichert. Sobald dieser herunterfährt, sind alle noch ausstehenden Deathbacks gelöscht.

Bitte bedenkt, wenn man an einem gefährlichen Ort gestorben ist, kann es sein, dass wenn man unvorbereitet dort zurückkehrt, wieder stirbt.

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

## Deathback
| description||
| ------------- | ------------- |
|Uses PermissionLevel and Cluster|No|
|Mysql-based|No|
|Per Config disableable|No|
|Gives effects before and after teleport|Yes|
|Adjustable command cooldown|No|
|Adjustable time delay before teleport|Yes|
|Access to Economy|No|
|Requires confirmation on possible costs|No|
|Uses Forbidden Lists|Yes|
|Uses AccessPermission|No|
|External Listenable Event|No|
|External Callable Event|No|