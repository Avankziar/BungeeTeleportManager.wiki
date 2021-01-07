# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] <>> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.

# Back
|Benutzung|Beschreibung|
|---------|---------|
|/back|Teleportiert den Spieler zu seinem Back.|

# Deathback
|Benutzung|Beschreibung|
|---------|---------|
|/deathback|Teleportiert den Spieelr zu seinem Deathback.|

# Custom

# Home
|Benutzung|Beschreibung|
|---------|---------|
|/home <Homename> [Spielername]|Teleportiert den Spieler zu dem Home. Zusatzt, bei Angabe eines Spielernamens wird das Home des Spielers anvisiert|
|/sethome <Homename>|Erstellt oder setzt das Home neu.|
|/homecreate <Homename>|Erstellt oder setzt das Home neu.|
|/delhome <Homename>|Löscht das Home.|
|/homeremove <Homename>|Löscht das Home.|
|/homes [Seitenzahl] [Spielername]|Zeigt alle Homes, sortiert nach Server und Welt, des Spielers an.<br>Zusatz, die Seitenzahl ermöglicht eine Seitenansicht.<br>Zusatz 2, bei Angabe des Spielernamens, zeigt es alle Home des Spielers an.|
|/homeliste [Seitenzahl] [Server Oder Welt]|Zeigt alle Homes an. Filterbar nach Server oder Weltnamen|
|/homesdeleteserverworld <Server> <Welt>|Löscht alle Homes auf dem spezifizierten Server und Welt. (Beispiel: Farmweltresets!)|

# Tpa
|Benutzung|Beschreibung|
|---------|---------|
|/tpa <Spielername>|Sendet eine Teleportanfrage an den Spieler. (Anfragender Spieler zu angefragtem Spieler)|
|/tpahere <Spielername>|Sendet eine Teleportanfrage an den Spieler (Angefragter Spieler zu anfragendem Spieler)|
|/tpaccept <Spielername>|Akzeptiert die Teleportanfrage. Wird per klickbaren Chat angezeigt.|
|/tpdeny <Spielername>|Lehnt die Teleportanfrage ab. Wird per klickbaren Chat angezeigt.|
|/tpaquit|Löscht alle anstehenden Teleportanfragen|
|/tpatoggle|Blockiert alle Teleportanfragen oder lässt sie wieder zu.|
|/tpaignore <Spielername>|Setzt den Spieler auf die persönliche Teleportanfragenignorierliste. Alle zukünftigen Anfragen von diesem Spieler, werden automatisch abgeleht|
|/tpaignorelist|Listet alle Spieler auf der Teleportanfragenignorierliste auf.|

# Tp
|Benutzung|Beschreibung|
|---------|---------|
|/tp <Spielername>|Teleportiert den ausführenden Spieler zum angegebenen Spieler.|
|/tphere <Spielername>|Teleportiert den angegebenen Spieler zu einem selbst.|
|/tpall|Teleportiert alle Spieler zu einem.|
|/tppos <<[Server] [Welt]> <x> <y> <z> [Yaw] [Pitch]>|Teleportiert den Spieler zu den angegebenen Koordinaten.|

# Warp
|Benutzung|Beschreibung|
|------------|------------|
|/warp <Warpname> [bestätigen]|Teleportiert den Spieler zum Warp. Zusatz bei anfallenden Kosten, muss der Spieler den Warpteleport bestätigen.|
|/warp <Warpname> <Passwort> [bestätigen]|Teleportiert den Spieler zum Warp. Falls der Warp ein Passwort besitzt und man kein Mitglied, Eigentümer oder Admin ist, muss es angegeben werden. Zusatz bei anfallenden Kosten, muss der Spieler den Warpteleport bestätigen.|
|/warpcreate <Warpname>|Erstellt den Warp.|
|/warpremove <Warpname>|Löscht den Warp.|
|/warps [Seitenzahl] [Spielername]|Zeigt alle Spielereigenen Warp, sortiert nach Server und Welt, an.|
|/warplist [Seitenzahl] [Kategorie]|Zeigt alle Warps, sortiert nach Server und Welt, an. Zusatz, man kan auch nach Kategorien sortieren.|

|Benutzung|Beschreibung|
|------------|------------|
|/warpinfo <Warpname>|Zeigt alle Informationen des Warps an. Nicht alle Informationen sind für alle sichtbar.|
|/warpsetname <Warpname> <neuer Warpname>|Ändert den Warpnamen.|
|/warpsetposition <Warpname>|Setzt die Position des Warps neu.|
|/warpsetowner <Warpname> <Spielername Oder null>|Setzt einen neuen Eigentümer. Zusatz, wenn "null" geschrieben wird, wird der Eigentümer entfernt. Defakto geht der Warp damit in den Besitz des Server über.|
|/warpsetpermission <Warpname> <Permission Oder null>|Setzt eine Permission für den Warp. Zusatz, wenn "null" geschrieben wird, wird die Permission entfernt.|
|/warpsetpasswort <Warpname> <Passwort>|Setzt ein Passwort auf den Warp.|
|/warpsetprice <Warpname> <Preis>|Setzte einen Preis für den Teleport zu diesem Warp fest.|
|/warphidden <Warpname>|Setzt den Warp auf Versteckt.|
|/warpaddmember <Warpname> <Spielername>|Fügt einen Spieler als Mitglied dem Warp hinzu.|
|/warpremovemember <Warpname> <Spielername>|Entfernt einen Spieler als Mitglied.|
|/warpaddblacklist <Warpname> <Spielername>|Fügt einen Spieler zu der Blackliste hinzu.|
|/warpremoveblacklist <Warpname> <Spielername>|Entfernt einen Spieler von der Blackliste.|
|/warpsetcategory <Warpname> <Kategorie>|Setzt die Kategorie des Warps.|
|/warpsdeleteserverworld <Server> <Welte>|Löscht alle Warps auf dem Server und der Welt. (Beide müssen zutreffen um den Warp zu löschen)|