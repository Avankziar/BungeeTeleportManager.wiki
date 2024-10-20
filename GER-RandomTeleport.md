Der RandomTeleport ist ein oder mehrere definierte Ziele in der randomteleports.yml Datei.<br>
Dabei dient der Pfadname, hier im Beispiel **default**, als Name des Randomteleports. Alle weiteren Angaben dienen zu Determinierung des Randomteleport, wie die Permission um den RTP nutzen zu können, ob man den höchsten freien Y-Wert nehmen soll, ob der höchste Y-Wert Blätter sein darf, welche Biome verboten sind, sowie letztlich wohin es geht.<br>
Beim RandomTeleport gibt es zwei Varianten, einmal das einfache Ziel und einmal das Komplexe Ziel.<br>
Beim einfachen Ziel nutzt man einfach das "SimpleTarget". Dies Teleportiert den Spieler immer nun zu dem einem angegebenen Ziel.<br>
Will man aber nun immer pro Welt unterscheiden, so nimmt man den Komplexen Weg.

[[Befehle|GER-Command#randomteleport]]

### SimpleTarget
Beim einfachen Ziel muss der "UseSimpleTarget: true" sein. Der String "farmwelt;farmwelt_one@-146.5;60;49.5[]-166.5;80;69.5" definiert dann das Ziel.
* farmwelt;farmwelt_one steht für den Server sowie die Zielwelt.
* -146.5;60;49.5[]-166.5;80;69.5 steht für einen Raum randomTeleport. Dabei sind die 2 Punkte des Raumes durch "[]" getrennt. Möchte man aber keinen Raum Randomteleport sondern einen Radius RTP, kann man "-146.5;60;49.5()15" einstellen. Die "()" stehen dabei für den Kreis mit dem Radius 15.

### ComplexTarget
Beim komplexen Ziel muss der "UseSimpleTarget: false" sein.
Nun kann man per Liste soviele Ziele deklarieren wie man möchte. Dabei ist der Name VOR dem ">>" der Weltenname, wo sich der Spieler gerade befindet.
Der Rest ist gleich gehalten wie beim SimpleTarget. Sollten für mehrere Welten, mehrere Ziele vorhanden sein, wird per Zufall eine von den möglichen Zielen ausgewählt.

## RandomTeleport
|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Nein|
|Mysql-Basierend|Nein|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Nein|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Ja (Wird immer angewand)|
|Nutzt AccessPermission|Nein|
|Extern Listenable Event|Nein|