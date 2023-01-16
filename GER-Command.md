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
|/deathzonecreate &lt;Deathzonename&gt;|Erstellt eine Deathzone.|
|/deathzoneremove &lt;Deathzonename&gt;|Löscht die Deathzone.|
|/deathzonesetcategory &lt;Deathzonename&gt; &lt;Kategorie&gt; &lt;Subkategorie&gt;|Setzt die Kategorie und Subkategorie.|
|/deathzonesetname &lt;Deathzonename&gt; &lt;Neuer Name&gt;|Setzt einen neuen Namen für die Deathzone.|
|/deathzonesetpriority &lt;Deathzonename&gt; &lt;Priorität&gt;|Setzt eine Priorität für die Deathzone.|
|/deathzonesetdeathzonepath &lt;deathzonename&gt; &lt;configpath&gt;|Setzt den Config-Pfad für das Deathzoneflowchart.|
|/deathzoneinfo &lt;Deathzonename&gt;|Zeigt alle Infos zu der Deathzone an.|
|/deathzonelist [Seite] [Kürzel:Wert]... |Listet alle Deathzone auf. Mögliche Kürzel sind: server/world/category/subcategory|
|/deathzonesimulatedeath |Simuliert den Tod des Spielers mit Logeinträge, was genau gemacht wird.|
|/deathzonemode |Toggelt den Modus um die Eckpunkte der Deathzone zu setzten.|

# Entitytransport
|Benutzung|Beschreibung|
|---------|---------|
|/entitytransport [Kürzel:Ziel]|Teleportiert das angeleihnte oder angeschaute Entity zum Home, Spieler oder Warp (h/pl/w)|
|/entitytransportsetaccess &lt;Spielername&gt;|Gibt oder nimmt dem Spieler die Erlaubnis, Entitys zu seinem Aufenthaltsort zu schicken.|
|/entitytransportaccesslist [Spielername]|Zeigt alle Spieler mit einer Entitytransport Erlaubnis bei diesem Spieler auf.|
|/entitytransportsetowner &lt;Spielername&gt;|Überträgt die Eigentümerrechte des Entity auf den angegebenen Spieler.|
|/entitytransportbuytickets &lt;Anzahl&gt; [Spielername]|Kauft Entitytransporttickets für einen Preis x an.|

# Firstspawn
|Benutzung|Beschreibung|
|---------|---------|
|/firstspawn &lt;Servername&gt;|Teleportiert zum FirstSpawn des angegebenen Servers.|
|/firstspawnset|Erstellt einen FirstSpawn auf dem Server, wo man sich befindet.|
|/firstspawnremove &lt;Servername&gt;|Löscht den FirstSpawn des Servers.|
|/firstspawninfo|Zeigt alle FirstSpawn aller Server an.|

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
|/portalcreate &lt;Portalname&gt;|Erstellt einen Portal.|
|/portalremove &lt;Portalname&gt;|Löscht das Portal.|
|/portals [Seitenzahl] [Spielername] [Kategorie]|Zeigt seitenbasiert deine Portale an.|
|/portallist [Seitenzahl] [Kategorie]|Zeigt seitenbasiert alle Portale an.|
|/portalinfo &lt;Portalname&gt;|Zeigt alle Portal Informationen an.|
|/portaldeleteserverworld &lt;Server&gt; &lt;Welt&gt;|Löscht alle Portal auf einem bestimmten Server und Welt.|
|/portalsearch &lt;Seitenzahl&gt; &lt;xxxx:Wert&gt;|Sucht mit den angegeben Argumenten eine Liste aus Portalen. Kürzel sind: server, world, owner(owner:null ist möglich), category, member|
|/portalsetname &lt;Portalname&gt; &lt;neuer Name&gt;|Setzt den Namen des Portals.|
|/portalsetowner &lt;Portalname&gt; &lt;Spielername/null&gt;|Setzt den Eigentümer des Portals.|
|/portalsetpermission &lt;Portalname&gt; &lt;Permission/null&gt;|Setzt die Permission des Portals.|
|/portalsetprice &lt;Portalname&gt; &lt;Preis&gt;|Setzt den Benutzungspreis des Portals.|
|/portaladdmember &lt;Portalname&gt; &lt;Spielername&gt;|Fügt einen Spieler dem Portal als Mitglied hinzu.|
|/portalremovemember &lt;Portalname&gt; &lt;Spielername&gt;|Entfernt einen Spieler als Mitglied vom Portal.|
|/portaladdblacklist &lt;Portalname&gt; &lt;Spielername&gt;|Setzt einen Spieler auf die Blacklist des Portals.|
|/portalremoveblacklist &lt;Portalname&gt; &lt;Spielername&gt;|Entfernt einen Spieler von der Blacklist des Portals.|
|/portalsetcategory &lt;Portalname&gt; &lt;Kategorie&gt;|Setzt eine Kategory für das Portal.|
|/portalsetownexitpoint &lt;Portalname&gt;|Setzt den Teleportausgangspunkt des Portals.|
|/portalsetposition &lt;Portalname&gt;|Setzt die Eckpunkt des Portal neu.|
|/portalsetdefaultcooldown &lt;Portalname&gt; &lt;Zeitkürzel:value&gt;|Setzt den Default Cooldown des Portal. (Config Cooldown ist priorisiert) Kürzel sind: y, year, d, day, h, hour, m, minute, s, second|
|/portalsettarget &lt;Portalname&gt; &lt;TargetType&gt; [Zusatzinfo]|Setzt das Ziel des Portal mit Zusatztinfo. Beispiel: &lt;BACK&gt; &lt;HOME&gt; &lt;HOME&gt [Lager] etc.|
|/portalsetpostteleportmessage &lt;Portalname&gt; &lt;Nachricht&gt;|Setzt die Nachricht, welche nach dem Teleport gesendet wird.|
|/portalsetaccessdenialmessage &lt;Portalname&gt; &lt;Nachricht&gt;|Setzt die Nachricht, welche gesendet wird, falls man das Portal nicht benutzten darf.|
|/portalsetpostteleportexecutingcommand &lt;Portalname&gt; &lt;PLAYER/CONSOLE&gt; &lt;Befehl&gt;|Setzt den Befehl und setzt die Art, wie nach der Ankunft an den Zielkoordinaten der Befehl ausgeführt wird. %player% als Replacer wird unterstützt.|
|/portalsettriggerblock &lt;Portalname&gt; &lt;Material&gt;|Setzt das Material welches als Portaltrigger dient. Dieser muss ein transparenter Block sein.|
|/portalsetthrowback &lt;Portalname&gt; &lt;x.x Nummer&gt;|Setzt den Throwback Wert als Dezimalzahl. Default ist 0.7|
|/portalsetprotectionradius &lt;Portalname&gt;|Setzt den Radius an Blöcken, wo sich kein Block durch Wasser, Lava oder eine Creeperexplosion verändern kann.|
|/portalsetsound &lt;Portalname&gt; &lt;Sound&gt; &lt;SoundCategory&gt;|Setzt den Sound der abgespielt wird, wenn man erfolgreich durch ein Portal teleportiert wird.|
|/portalsetaccesstype &lt;Portalname&gt;|Toggelt ob ein Portal öffentlich oder privat ist. (Privat dürfen nur der Eigentümer und Mitglieder das Portal benutzten)|
|/portalupdate &lt;Portalname&gt;|Aktualisiert das Portal auf dem Server, wo sich der ausführende Spieler befindet.|
|/portalmode &lt;Portalname&gt;|Versetzt den Spieler in den Modus um die Eckpunkte eines Portal zu bestimmen.|
|/portalitem|Gibt ein Item, welches einen Netherportalblock rotieren lässt. Sowie Nether-, End- und Gateway Blockreplacer.|

# RandomTeleport
|Benutzung|Beschreibung|
|---------|---------|
|/randomteleport [Name des RTP]|Teleportiert den Spieler zu einer zufälligen Location (Welche per config definiert wurden). Mehr dazu [[hier|GER-RandomTeleport]].|

# Respawn
|Benutzung|Beschreibung|
|---------|---------|
|/respawn &lt;Respawnname&gt;|Teleportiert dich zu dem Respawn.|
|/respawncreate &lt;Respawnname&gt;|Erstellt oder setzt einen Respawn neu.|
|/respawnremove &lt;Respawnname&gt;|Löscht den Respawn.|
|/respawnlist [Seitenzahl]|Zeigt alle Respawn seitenbasiert an.|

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
|/warpsetpostteleportexecutingcommand &lt;Warpname&gt; &lt;PLAYER/CONSOLE&gt; &lt;Befehl&gt;|Setzt den Befehl und setzt die Art, wie nach der Ankunft an den Zielkoordinaten der Befehl ausgeführt wird. %player% als Replacer wird unterstützt.|