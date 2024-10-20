Die Warps reihen sich in die klassischen Teleportmechaniken ein. Anderes als die Homes, welche nur individuelle Teleportpunkte für die Spieler selbst bereit stellen, sind Warps öffentlich nutzbare Teleportpunkte. Sie sind jedoch mit dem Hintergrund geschrieben worden, damit auch normale Spieler sich Warps setzten können. Bedeutet, Warps besitzten Mitgliedslisten, Blacklisten, Kosten pro Warpteleport, Passwörter, können einen Eigentümer haben (muss aber nicht sein), können aber auch mit Permissions belegt werden sowie können sie als "versteckt" werden. Um alles im Detail zu beschreiben, siehe weiter unten.

[[Befehle|GER-Command#warp]]

|Beschreibung||
| ------------- | ------------- |
|Nutzt PermissionLevel und Cluster|Ja|
|Mysql-Basierend|Ja|
|Per Config ausschaltbar|Ja|
|Gibt Effekte Vor und nach Teleport|Ja|
|Einstellbarer Befehlscooldown|Nein|
|Einstellbarer Zeitverzug vor dem Teleport|Ja|
|Zugriff auf Economy|Ja|
|Benötigt Bestätigung bei möglichen Kosten|Ja|
|Nutzt Verbotene Listen|Ja|
|Kann einen sicheren Teleport benutzen|Ja|
|Nutzt AccessPermission|Ja|
|Extern Listenable Event|Ja|

## Erweitert
Warp können eine große Palette an Werten einnehmen, was es recht kompliziert macht, wann was eintrifft und was nicht.<br>
Zu Beginn gibt es nur zwei valide Zustände. Entweder man ist der Eigentümer des Warps oder per Bypass Permission ein Admin. Trifft einem von beidem zu, kann man den Warp per Befehle komplett verändern. Namen, Permissions etc.

Beim eigentlichen Warp kommt nun mehr zum Tragen. Dabei gibt es folgende Rollen:
* Admin bzw. Owner, diese sind gleichgestellt
* Mitglied
* Blacklist
* Normaler Spieler (Kein Mitglied)

Sofern man Admin oder Owner ist, wird alles übersprungen. Bedeutet, keinen Permission- oder Passwortabgleich, Kosten werden nicht abgezogen etc.
Ist man auf der Blackliste (Auch als Owner), kann man den Warp nicht mehr nutzten. Außer man hat die Bypasspermission für Blacklisten oder kann den Warp Blacklisten ändern. Aber Achtung! Sobald der Warp den PortalAccess (Portalzugriff) auf **ONLY** steht, kann kein Spieler diesen Warp per Befehl ansteuern!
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

Bedenkt aber, man muss in der Config Vault/IFH an haben, sonst wird der Preis ignoriert.