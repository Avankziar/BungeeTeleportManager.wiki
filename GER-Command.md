# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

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

# Custom
Die Mechanik hat keine Befehle, zumindest nicht direkt von BTM. Hier sind die Befehle von den externen Plugins wichtig zu wissen.

# Deathback
|Benutzung|Beschreibung|
|---------|---------|
|/deathback|Teleportiert den Spieler zu seinem Deathback.|

# Deathzone
|Benutzung|Beschreibung|
|---------|---------|
|/||

# Entitytransport
|Benutzung|Beschreibung|
|---------|---------|
|/||

# Firstspawn
|Benutzung|Beschreibung|
|---------|---------|
|/||

# Home
|Benutzung|Beschreibung|
|---------|---------|
|/home [Homename] [Spielername]|Teleportiert den Spieler zu dem Home. Zusatz, bei Angabe eines Spielernamens wird das Home des Spielers anvisiert. Ohne Argumente wird das priorisierte Home genutzt.|
|/sethome &lt;Homename&gt; [Priorisiert(boolean)]|Erstellt oder setzt das Home neu. Optional macht es dieses home zu Haupthome|
|/homecreate &lt;Homename&gt;[Priorisiert(boolean)]|Erstellt oder setzt das Home neu. Optional macht es dieses home zu Haupthome|
|/delhome &lt;Homename&gt;|Löscht das Home.|
|/homeremove &lt;Homename&gt;|Löscht das Home.|
|/homes [Seitenzahl] [Spielername]|Zeigt alle Homes, sortiert nach Server und Welt, des Spielers an.<br>Zusatz, die Seitenzahl ermöglicht eine Seitenansicht.<br>Zusatz 2, bei Angabe des Spielernamens, zeigt es alle Home des Spielers an.|
|/homeliste [Seitenzahl] [Server Oder Welt]|Zeigt alle Homes an. Filterbar nach Server oder Weltnamen|
|/homesdeleteserverworld &lt;Server&gt; &lt;Welt&gt;|Löscht alle Homes auf dem spezifizierten Server und Welt. (Beispiel: Farmweltresets!)|
|/homesetpriority &lt;Homename&gt;|Priorisiert das angegebene Home.|

# Portal
|Benutzung|Beschreibung|
|---------|---------|
|/||

# RandomTeleport
|Benutzung|Beschreibung|
|---------|---------|
|/randomteleport [Name des RTP]|Teleportiert den Spieler zu einer zufälligen Location (Welche per config definiert wurden). Mehr dazu [[hier|GER-RandomTeleport]].|

# Respawn
|Benutzung|Beschreibung|
|---------|---------|
|/||

# SavePoint
Falls du/er/sie/es per Commandblock diesen Befehl ausführen wollt, kann ich euch das Plugin [CommandHook](https://www.spigotmc.org/resources/commandhook.61415/) wärmstens empfehlen. Dadurch kannst du den Wert **Spielernamen** durch @p oder @a etc. ersetzten.

|Benutzung|Beschreibung|
|---------|---------|
|/savepoint [SavePoinName] [Spielername]|Teleport den Spieler zu seinem letzten oder dem angegebenen Savepoint. Zusatz, bei Angabe des Spielernamens teleportiert man sich zu dem SavePoint des Spielers.|
|/savepoints [Seitenzahl] [Spielername]|Zeigt die eigenen Savepoints oder die Savepoints des angegebenen Spieler an.|
|/savepointlist [Seitenzahl]|Zeigt alle Savepoints an.|
|/savepointcreate &lt;Spieler&gt; &lt;Savepointname&gt; [&lt;Server&gt; &lt;Welt&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt; &lt;Yaw&gt; &lt;Pitch&gt;]| Erstellt den Savepoint für den Spieler. Ist consolenfähig.|
|/savepointdelete &lt;Spieler&gt; [Savepointname]|Löscht all Savepoints eines Spieler oder nur den angegebenen Savepoint des Spielers.|
|/savepointdeleteall &lt;Server&gt; &lt;World|Löscht alle Savepoint auf Server x und Welt y.|

# Tpa
|Benutzung|Beschreibung|
|---------|---------|
|/tpa &lt;Spielername&gt;|Sendet eine Teleportanfrage an den Spieler. (Anfragender Spieler zu angefragtem Spieler)|
|/tpahere &lt;Spielername&gt;|Sendet eine Teleportanfrage an den Spieler (Angefragter Spieler zu anfragendem Spieler)|
|/tpaccept &lt;Spielername&gt;|Akzeptiert die Teleportanfrage. Wird per klickbaren Chat angezeigt.|
|/tpdeny &lt;Spielername&gt;|Lehnt die Teleportanfrage ab. Wird per klickbaren Chat angezeigt.|
|/tpaquit|Löscht alle anstehenden Teleportanfragen|
|/tpatoggle|Blockiert alle Teleportanfragen oder lässt sie wieder zu.|
|/tpaignore &lt;Spielername&gt;|Setzt den Spieler auf die persönliche Teleportanfragenignorierliste. Alle zukünftigen Anfragen von diesem Spieler, werden automatisch abgeleht|
|/tpaignorelist|Listet alle Spieler auf der Teleportanfragenignorierliste auf.|

# Tp
|Benutzung|Beschreibung|
|---------|---------|
|/tp &lt;Spielername&gt;|Teleportiert den ausführenden Spieler zum angegebenen Spieler.|
|/tphere &lt;Spielername&gt;|Teleportiert den angegebenen Spieler zu einem selbst.|
|/tpall|Teleportiert alle Spieler zu einem.|
|/tppos &lt;&lt;[Server] [Welt]&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt; [Yaw] [Pitch]>|Teleportiert den Spieler zu den angegebenen Koordinaten.|
|/tpsilent &lt;Spielername&gt;|Teleportiert den ausführenden Spieler leise zum angegebenen Spieler. Je nach Konfiguration wird der ausführende Spieler ins Vanish gesetzt.|

# Warp
|Benutzung|Beschreibung|
|------------|------------|
|/warp &lt;Warpname&gt; [bestätigen]|Teleportiert den Spieler zum Warp. Zusatz bei anfallenden Kosten, muss der Spieler den Warpteleport bestätigen.|
|**/warp &lt;Warpname&gt; [Spielername]**|Teleportiert den anderen Spieler zum Warp.|
|/warp &lt;Warpname&gt; &lt;Passwort&gt; [bestätigen]|Teleportiert den Spieler zum Warp. Falls der Warp ein Passwort besitzt und man kein Mitglied, Eigentümer oder Admin ist, muss es angegeben werden. Zusatz bei anfallenden Kosten, muss der Spieler den Warpteleport bestätigen.|
|/warp &lt;Warpname&gt; &lt;Passwort&gt; [Spielername] [bestätigen]|Teleportiert den anderen Spieler zum Warp. Falls der Warp ein Passwort besitzt und man kein Mitglied, Eigentümer oder Admin ist, muss es angegeben werden. Zusatz bei anfallenden Kosten, muss der Spieler den Warpteleport bestätigen.|
|/warpcreate &lt;Warpname&gt;|Erstellt den Warp.|
|/warpremove &lt;Warpname&gt;|Löscht den Warp.|
|/warps [Seitenzahl] [Spielername]|Zeigt alle Spielereigenen Warp, sortiert nach Server und Welt, an.|
|/warplist [Seitenzahl] [Kategorie]|Zeigt alle Warps, sortiert nach Server und Welt, an. Zusatz, man kan auch nach Kategorien sortieren.|
|/warpinfo &lt;Warpname&gt;|Zeigt alle Informationen des Warps an. Nicht alle Informationen sind für alle sichtbar.|
|/warpsetname &lt;Warpname&gt; &lt;neuer Warpname>|Ändert den Warpnamen.|
|/warpsetposition &lt;Warpname&gt;|Setzt die Position des Warps neu.|
|/warpsetowner &lt;Warpname&gt; &lt;Spielername Oder null&gt;|Setzt einen neuen Eigentümer. Zusatz, wenn "null" geschrieben wird, wird der Eigentümer entfernt. Defakto geht der Warp damit in den Besitz des Server über.|
|/warpsetpermission &lt;Warpname&gt; &lt;Permission Oder null&gt;|Setzt eine Permission für den Warp. Zusatz, wenn "null" geschrieben wird, wird die Permission entfernt.|
|/warpsetpasswort &lt;Warpname&gt; &lt;Passwort Oder null&gt;|Setzt ein Passwort auf den Warp.|
|/warpsetprice &lt;Warpname&gt; &lt;Preis&gt;|Setzte einen Preis für den Teleport zu diesem Warp fest.|
|/warphidden &lt;Warpname&gt;|Setzt den Warp auf Versteckt.|
|/warpaddmember &lt;Warpname&gt; &lt;Spielername&gt;|Fügt einen Spieler als Mitglied dem Warp hinzu.|
|/warpremovemember &lt;Warpname&gt; &lt;Spielername&gt;|Entfernt einen Spieler als Mitglied.|
|/warpaddblacklist &lt;Warpname&gt; &lt;Spielername&gt;|Fügt einen Spieler zu der Blackliste hinzu.|
|/warpremoveblacklist &lt;Warpname&gt; &lt;Spielername&gt;|Entfernt einen Spieler von der Blackliste.|
|/warpsetcategory &lt;Warpname&gt; &lt;Kategorie&gt;|Setzt die Kategorie des Warps.|
|/warpsdeleteserverworld &lt;Server&gt; &lt;Welte&gt;|Löscht alle Warps auf dem Server und der Welt. (Beide müssen zutreffen um den Warp zu löschen)|
|/warpsetportalaccess &lt;Warpname&gt; &lt;Wert&gt;|Stellt den Zugang des Warp ein. Erlaubte Werte sind: ONLY, IRRELEVANT, FORBIDDEN|