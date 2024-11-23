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
|`/back`|Teleportiert den Spieler zu seinem Back.|

# Custom
Die Mechanik hat keine Befehle, zumindest nicht direkt von BTM. Hier sind die Befehle von den externen Plugins wichtig zu wissen.

# Deathback
|Benutzung|Beschreibung|
|---------|---------|
|`/deathback`|Teleportiert den Spieler zu seinem Deathback.|

# Deathzone
|Benutzung|Beschreibung|
|---------|---------|
|`/deathzonecreate <Deathzonename> <Deathzonepfad> <Kategorie> <SubKategorie>`|Erstellt eine Deathzone.|
|`/deathzoneremove <Deathzonename>`|Löscht die Deathzone.|
|`/deathzonesetcategory <Deathzonename> <Kategorie> <Subkategorie>`|Setzt die Kategorie und Subkategorie.|
|`/deathzonesetname <Deathzonename> <Neuer Name>`|Setzt einen neuen Namen für die Deathzone.|
|`/deathzonesetpriority <Deathzonename> <Priorität>`|Setzt eine Priorität für die Deathzone.|
|`/deathzonesetdeathzonepath <deathzonename> <configpath>`|Setzt den Config-Pfad für das Deathzoneflowchart.|
|`/deathzoneinfo <Deathzonename>`|Zeigt alle Infos zu der Deathzone an.|
|`/deathzonelist [Seite] [Kürzel:Wert]...`|Listet alle Deathzone auf. Mögliche Kürzel sind: server/world/category/subcategory|
|`/deathzonesimulatedeath`|Simuliert den Tod des Spielers mit Logeinträge, was genau gemacht wird.|
|`/deathzonemode`|Toggelt den Modus um die Eckpunkte der Deathzone zu setzten.|

# Entitytransport
|Benutzung|Beschreibung|
|---------|---------|
|`/entitytransport <Kürzel:Ziel>`|Teleportiert das angeleihnte oder angeschaute Entity zum Home, Spieler oder Warp (h/pl/w)|
|`/entitytransportsetaccess <Spielername>`|Gibt oder nimmt dem Spieler die Erlaubnis, Entitys zu seinem Aufenthaltsort zu schicken.|
|`/entitytransportaccesslist [Spielername]`|Zeigt alle Spieler mit einer Entitytransport Erlaubnis bei diesem Spieler auf.|
|`/entitytransportsetowner <Spielername>`|Überträgt die Eigentümerrechte des Entity auf den angegebenen Spieler.|
|`/entitytransportbuytickets <Anzahl> [Spielername]`|Kauft Entitytransporttickets für einen Preis x an.|

# Firstspawn
|Benutzung|Beschreibung|
|---------|---------|
|`/firstspawn <Servername>`|Teleportiert zum FirstSpawn des angegebenen Servers.|
|`/firstspawnset`|Erstellt einen FirstSpawn auf dem Server, wo man sich befindet.|
|`/firstspawnremove <Servername>`|Löscht den FirstSpawn des Servers.|
|`/firstspawninfo`|Zeigt alle FirstSpawn aller Server an.|

# Home
|Benutzung|Beschreibung|
|---------|---------|
|`/home [Homename] [Spielername]`|Teleportiert den Spieler zu dem Home. <br>Zusatz, bei Angabe eines Spielernamens wird das Home des Spielers anvisiert. <br>Ohne Argumente wird das priorisierte Home genutzt.|
|`/sethome <Homename> [Priorisiert(boolean)]`|Erstellt oder setzt das Home neu. Optional macht es dieses home zu Haupthome|
|`/homecreate <Homename> [Priorisiert(boolean)]`|Erstellt oder setzt das Home neu. Optional macht es dieses home zu Haupthome|
|`/delhome <Homename>`|Löscht das Home.|
|`/homeremove <Homename>`|Löscht das Home.|
|`/homes [Seitenzahl] [Spielername]`|Zeigt alle Homes, sortiert nach Server und Welt, des Spielers an.<br>Zusatz, die Seitenzahl ermöglicht eine Seitenansicht.<br>Zusatz 2, bei Angabe des Spielernamens, zeigt es alle Home des Spielers an.|
|`/homeliste [Seitenzahl] [Server Oder Welt]`|Zeigt alle Homes an. Filterbar nach Server oder Weltnamen|
|`/homesdeleteserverworld <Server> <Welt>`|Löscht alle Homes auf dem spezifizierten Server und Welt. (Beispiel: Farmweltresets!)|
|`/homesetpriority <Homename>`|Priorisiert das angegebene Home.|

# Portal
|Benutzung|Beschreibung|
|---------|---------|
|`/portalcreate <Portalname>`|Erstellt einen Portal.|
|`/portalremove <Portalname>`|Löscht das Portal.|
|`/portals [Seitenzahl] [Spielername] [Kategorie]`|Zeigt seitenbasiert deine Portale an.|
|`/portallist [Seitenzahl] [Kategorie]`|Zeigt seitenbasiert alle Portale an.|
|`/portalinfo <Portalname>`|Zeigt alle Portal Informationen an.|
|`/portaldeleteserverworld <Server> <Welt>`|Löscht alle Portal auf einem bestimmten Server und Welt.|
|`/portalsearch <Seitenzahl> <xxxx:Wert>`|Sucht mit den angegeben Argumenten eine Liste aus Portalen. Kürzel sind: server, world, owner(owner:null ist möglich), category, member|
|`/portalsetname <Portalname> <neuer Name>`|Setzt den Namen des Portals.|
|`/portalsetowner <Portalname> <Spielername/null>`|Setzt den Eigentümer des Portals.|
|`/portalsetpermission <Portalname> <Permission/null>`|Setzt die Permission des Portals.|
|`/portalsetprice <Portalname> <Preis>`|Setzt den Benutzungspreis des Portals.|
|`/portaladdmember <Portalname> <Spielername>`|Fügt einen Spieler dem Portal als Mitglied hinzu.|
|`/portalremovemember <Portalname> <Spielername>`|Entfernt einen Spieler als Mitglied vom Portal.|
|`/portaladdblacklist <Portalname> <Spielername>`|Setzt einen Spieler auf die Blacklist des Portals.|
|`/portalremoveblacklist <Portalname> <Spielername>`|Entfernt einen Spieler von der Blacklist des Portals.|
|`/portalsetcategory <Portalname> <Kategorie>`|Setzt eine Kategory für das Portal.|
|`/portalsetownexitpoint <Portalname>`|Setzt den Teleportausgangspunkt des Portals.|
|`/portalsetposition <Portalname>`|Setzt die Eckpunkt des Portal neu.|
|`/portalsetdefaultcooldown <Portalname> <Zeitkürzel:value>`|Setzt den Default Cooldown des Portal. (Config Cooldown ist priorisiert) Kürzel sind: y, year, d, day, h, hour, m, minute, s, second|
|`/portalsettarget <Portalname> <TargetType> [Zusatzinfo]`|Setzt das Ziel des Portal mit Zusatztinfo. Beispiel: <BACK> <HOME> <HOME&gt [Lager] etc.|
|`/portalsetpostteleportmessage <Portalname> <Nachricht>`|Setzt die Nachricht, welche nach dem Teleport gesendet wird.|
|`/portalsetaccessdenialmessage <Portalname> <Nachricht>`|Setzt die Nachricht, welche gesendet wird, falls man das Portal nicht benutzten darf.|
|`/portalsetpostteleportexecutingcommand <Portalname> <PLAYER/CONSOLE> <Befehl>`|Setzt den Befehl und setzt die Art, wie nach der Ankunft an den Zielkoordinaten der Befehl ausgeführt wird. %player% als Replacer wird unterstützt.|
|`/portalsettriggerblock <Portalname> <Material>`|Setzt das Material welches als Portaltrigger dient. Dieser muss ein transparenter Block sein.|
|`/portalsetthrowback <Portalname> <x.x Nummer>`|Setzt den Throwback Wert als Dezimalzahl. Default ist 0.7|
|`/portalsetprotectionradius <Portalname>`|Setzt den Radius an Blöcken, wo sich kein Block durch Wasser, Lava oder eine Creeperexplosion verändern kann.|
|`/portalsetsound <Portalname> <Sound> <SoundCategory>`|Setzt den Sound der abgespielt wird, wenn man erfolgreich durch ein Portal teleportiert wird.|
|`/portalsetaccesstype <Portalname>`|Toggelt ob ein Portal öffentlich oder privat ist. (Privat dürfen nur der Eigentümer und Mitglieder das Portal benutzten)|
|`/portalupdate <Portalname>`|Aktualisiert das Portal auf dem Server, wo sich der ausführende Spieler befindet.|
|`/portalmode <Portalname>`|Versetzt den Spieler in den Modus um die Eckpunkte eines Portal zu bestimmen.|
|`/portalitem`|Gibt ein Item, welches einen Netherportalblock rotieren lässt. Sowie Nether-, End- und Gateway Blockreplacer.|

# RandomTeleport
|Benutzung|Beschreibung|
|---------|---------|
|`/randomteleport [Name des RTP]`|Teleportiert den Spieler zu einer zufälligen Location (Welche per config definiert wurden). Mehr dazu [[hier|GER-RandomTeleport]].|

# Respawn
|Benutzung|Beschreibung|
|---------|---------|
|`/respawn <Respawnname>`|Teleportiert dich zu dem Respawn.|
|`/respawncreate <Respawnname>`|Erstellt oder setzt einen Respawn neu.|
|`/respawnremove <Respawnname>`|Löscht den Respawn.|
|`/respawnlist [Seitenzahl]`|Zeigt alle Respawn seitenbasiert an.|

# SavePoint
Falls du/er/sie/es per Commandblock diesen Befehl ausführen wollt, kann ich euch das Plugin [CommandHook](https://www.spigotmc.org/resources/commandhook.61415/) wärmstens empfehlen. Dadurch kannst du den Wert **Spielernamen** durch @p oder @a etc. ersetzten.

|Benutzung|Beschreibung|
|---------|---------|
|`/savepoint [SavePoinName] [Spielername]`|Teleport den Spieler zu seinem letzten oder dem angegebenen Savepoint. Zusatz, bei Angabe des Spielernamens teleportiert man sich zu dem SavePoint des Spielers.|
|`/savepoints [Seitenzahl] [Spielername]`|Zeigt die eigenen Savepoints oder die Savepoints des angegebenen Spieler an.|
|`/savepointlist [Seitenzahl]`|Zeigt alle Savepoints an.|
|`/savepointcreate <Spieler> <Savepointname> [<Server> <Welt> <x> <y> <z> <Yaw> <Pitch>]`| Erstellt den Savepoint für den Spieler. Ist consolenfähig.|
|`/savepointdelete <Spieler> [Savepointname]`|Löscht all Savepoints eines Spieler oder nur den angegebenen Savepoint des Spielers.|
|`/savepointdeleteall <Server> <World>`|Löscht alle Savepoint auf Server x und Welt y.|

# Tpa
|Benutzung|Beschreibung|
|---------|---------|
|`/tpa <Spielername>`|Sendet eine Teleportanfrage an den Spieler. (Anfragender Spieler zu angefragtem Spieler)|
|`/tpahere <Spielername>`|Sendet eine Teleportanfrage an den Spieler (Angefragter Spieler zu anfragendem Spieler)|
|`/tpaccept <Spielername>`|Akzeptiert die Teleportanfrage. Wird per klickbaren Chat angezeigt.|
|`/tpdeny <Spielername>`|Lehnt die Teleportanfrage ab. Wird per klickbaren Chat angezeigt.|
|`/tpaquit`|Löscht alle anstehenden Teleportanfragen|
|`/tpatoggle`|Blockiert alle Teleportanfragen oder lässt sie wieder zu.|
|`/tpaignore <Spielername>`|Setzt den Spieler auf die persönliche Teleportanfragenignorierliste. Alle zukünftigen Anfragen von diesem Spieler, werden automatisch abgeleht|
|`/tpaignorelist`|Listet alle Spieler auf der Teleportanfragenignorierliste auf.|

# Tp
|Benutzung|Beschreibung|
|---------|---------|
|`/tp <Spielername>`|Teleportiert den ausführenden Spieler zum angegebenen Spieler.|
|`/tphere <Spielername>`|Teleportiert den angegebenen Spieler zu einem selbst.|
|`/tpall`|Funktionslos... Teleportiert alle Spieler zu einem.|
|`/tppos <<[Server] [Welt]> <x> <y> <z> [Yaw] [Pitch]>`|Teleportiert den Spieler zu den angegebenen Koordinaten.|
|`/tpsilent <Spielername>`|Teleportiert den ausführenden Spieler leise zum angegebenen Spieler. Je nach Konfiguration wird der ausführende Spieler ins Vanish gesetzt.|

# Warp
|Benutzung|Beschreibung|
|------------|------------|
|`/warp <Warpname> [bestätigen]`|Teleportiert den Spieler zum Warp. Zusatz bei anfallenden Kosten, muss der Spieler den Warpteleport bestätigen.|
|`/warp <Warpname> [Spielername]`|Teleportiert den anderen Spieler zum Warp.|
|`/warp <Warpname> <Passwort> [bestätigen]`|Teleportiert den Spieler zum Warp. Falls der Warp ein Passwort besitzt und man kein Mitglied, Eigentümer oder Admin ist, muss es angegeben werden. Zusatz bei anfallenden Kosten, muss der Spieler den Warpteleport bestätigen.|
|`/warp <Warpname> <Passwort> [Spielername] [bestätigen]`|Teleportiert den anderen Spieler zum Warp. Falls der Warp ein Passwort besitzt und man kein Mitglied, Eigentümer oder Admin ist, muss es angegeben werden. Zusatz bei anfallenden Kosten, muss der Spieler den Warpteleport bestätigen.|
|`/warping <Warpname> <Spielername> [Wert...]`|Teleportiert den Spieler durch die Console zum Warp. Dabei können mehrere Werte eingestellt werden: pa/portalaccess für Ignorieren des PortalAccess, bl/blacklist für das Ignorieren der Blackliste, ht/hastoomany für das Ignorieren ob ein Spieler zu viele Warps hat, co/cost für das Ignorieren der Kosten, pe/permission für das Ignorieren der Permission, hi/hidden für das Ignorieren ob der Warp versteckt ist.|
|`/warpcreate <Warpname>`|Erstellt den Warp.|
|`/warpremove <Warpname>`|Löscht den Warp.|
|`/warps [Seitenzahl] [Spielername]`|Zeigt alle Spielereigenen Warp, sortiert nach Server und Welt, an.|
|`/warplist [Seitenzahl] [Kategorie]`|Zeigt alle Warps, sortiert nach Server und Welt, an. Zusatz, man kan auch nach Kategorien sortieren.|
|`/warpinfo <Warpname>`|Zeigt alle Informationen des Warps an. Nicht alle Informationen sind für alle sichtbar.|
|`/warpsetname <Warpname> <neuer Warpname>`|Ändert den Warpnamen.|
|`/warpsetposition <Warpname>`|Setzt die Position des Warps neu.|
|`/warpsetowner <Warpname> <Spielername Oder null>`|Setzt einen neuen Eigentümer. Zusatz, wenn "null" geschrieben wird, wird der Eigentümer entfernt. Defakto geht der Warp damit in den Besitz des Server über.|
|`/warpsetpermission <Warpname> <Permission Oder null>`|Setzt eine Permission für den Warp. Zusatz, wenn "null" geschrieben wird, wird die Permission entfernt.|
|`/warpsetpasswort <Warpname> <Passwort Oder null>`|Setzt ein Passwort auf den Warp.|
|`/warpsetprice <Warpname> <Preis>`|Setzte einen Preis für den Teleport zu diesem Warp fest.|
|`/warphidden <Warpname>`|Setzt den Warp auf Versteckt.|
|`/warpaddmember <Warpname> <Spielername>`|Fügt einen Spieler als Mitglied dem Warp hinzu.|
|`/warpremovemember <Warpname> <Spielername>`|Entfernt einen Spieler als Mitglied.|
|`/warpaddblacklist <Warpname> <Spielername>`|Fügt einen Spieler zu der Blackliste hinzu.|
|`/warpremoveblacklist <Warpname> <Spielername>`|Entfernt einen Spieler von der Blackliste.|
|`/warpsetcategory <Warpname> <Kategorie>`|Setzt die Kategorie des Warps.|
|`/warpsdeleteserverworld <Server> <Welte>`|Löscht alle Warps auf dem Server und der Welt. (Beide müssen zutreffen um den Warp zu löschen)|
|`/warpsetportalaccess <Warpname> <Wert>`|Stellt den Zugang des Warp ein. Erlaubte Werte sind: ONLY, IRRELEVANT, FORBIDDEN|
|`/warpsetpostteleportexecutingcommand <Warpname> <PLAYER/CONSOLE> <Befehl>`|Setzt den Befehl und setzt die Art, wie nach der Ankunft an den Zielkoordinaten der Befehl ausgeführt wird. %player% als Replacer wird unterstützt.|