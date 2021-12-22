# Beschreibung
PermissionLevel ist eine Submechanik um zu definieren, wo welche Spieler wieviel Homes beispielsweise haben und wo diese gelten.<br>
Dazu werden Configeinstellungen und bestimmte "Zähl"-permission genutzt.<br>
Aufgeteilt in der config_permissionlevel.yml und der commands.yml.<br>

# Config PermissionLevel
In dieser Datei wird größtenteils alles definiert um zu bestimmen wer wo wieviele Homes, Portale und Warps hat. Dabei wird es in 3 Stufen, auch Level genannt, aufgeteilt.<br>
1. **Global**: Steht für den gesamten Proxy.<br>
2. **Server**: Steht für den einzelnen Server oder Servergruppen (im weiteren Servercluster genannt), welcher in der normalen config.yml unter "ServerName" eingetragen ist.<br>
3. **World**: Steht für die einzelne Welt oder Weltengruppen (im weiteren Worldcluster genannt).<br>
Möchte man eine oder spezielle Level nicht nutzten, stellt man diese für die Mechanik einfach auf **false**. Möchte man auf den Abgleich von Homes, Portale und Warps komplett verzichten und allen Spieler eine unbegrenzte Anzahl ermöglichen, stellt man alles auf **false**.
4. **ClusterActive**: Definiert, ob man nur den einzelen Server/Welt nehmen möchte, wo sich später der Spieler befindet oder ob man Gruppen von Server/Welten nutzten möchte.<br>
5. **Server.Cluster**: Definiert, wie die Gruppe von Server heißen soll, wo sich dieser Server automatisch drin befindet. (Achtung! Der config.yml Wert **ServerName** ist immer nach dem Namen zu benennen, wie der Server im BungeeCord eingetragen ist. Groß und Kleinschreibung bitte beachten! Das ist kein Name, wo man sich irgendetwas ausdenken kann!)<br>
6. **Server.ClusterList**: Definiert alle Server, die sich in der gleichen Gruppe befinden. Gibt auch einen guten Überblick über die Gruppe.

Für die Welten, unterscheidet es sich von den Server nur soviel, dass man hier im Server selbst noch eine Lister alle WorldCluster anlegen kann. Aka eine Liste mit einer Liste. Bedeutet, dass man mehrere Pfade hinzufügen kann, wenn man mehrere WeltenCluster hinzufügt.

# Permission der PermissionLevel
Damit die config_permissionlevel.yml funktionieren kann, muss für jedes aktive Level eine Permission vergeben werden. Diese sind in der commands.yml zu finden. Die Default Permission sind:<br>
1. **btm.count.portal.global.** für das globale Level. (Hier für die Portale, für Portale, Home und Warp gibt es jeweils 3 Permission)<br>
2. **btm.count.home.server.** für das Server und ServerCluster Level (Hier für die Homes)<br>
3. **btm.count.warp.world.** für das Welten und WeltenCluster Level. (Hier für die Warps)<br>
Wie Ihr bestimmt bemerkt habt, hören diese Permission mit einem Punkt am Ende auf. Das hat damit zu tun, dass am Ende der Permission etwas erwartet wird.<br>

Für das globale Level wird IMMER eine Zahl oder ein Sternchen erwartet. Diese Zahl, welche auch IMMER am Ende der anderen Permission erwartet wird, definiert, wieviel der Spieler maximal an Homes etc in diesem Level maximal haben darf. Mehr dazu weiter unten.<br>
Für das server und world Level muss man vor der Zahl noch eine weitere Sache definieren. Das ist der Server/Welt oder der ServerCluster/WeltenCluster an sich. Das ist dafür, damit der Server checken kann, dass wenn sich der Spieler auf einem bestimmten Server oder Welt ist, dies unterscheiden kann.<br>
Somit ist die eigentliche Angabe für die Permission wie folgt:<br>
1. **btm.count.portal.global.&lt;Zahl oder *&gt;**<br>
2. **btm.count.home.server.&lt;Server oder ServerCluster&gt;.&lt;Zahl oder *&gt;**<br>
3. **btm.count.warp.world.&lt;Welt oder WeltCluster&gt;.&lt;Zahl oder *&gt;**<br>

# Interner Ablauf der config_permissionlevel.yml
Beim Erstellen sowie beim Benutzen von Homes, Portale und Warps, wird geprüft ob der Spieler respektiv nicht zu viele Homes, Portale oder Warps hat pro Level.<br>
Nehmen wir an, dass alle Level bei den Homes aktiv sind. Bei der Abfrage geht das System erst in den globalen Level.
Nun kommt es zu Bestimmung, wie das System die gesetzte Anzahl an Homes werten soll. Dazu geht das System in die config.yml und schaut sich folgendes an:<br>
**Use.CountPerm.Home**<br>
Dort kann einer von zwei Werten stehen:<br>
1. **HIGHEST**, bedeutet, dass die Permission, welche im gleichen Level (Und gleiche Server/welt oder Cluster) gezählt wird, die höchste Zahl hat.
2. **ADDUP**, bedeutet, dass die Permission, welche im gleichen Level (Und gleiche Server/welt oder Cluster) zusammen gezählt werden um die Zahl zu bilden.<br>
Diese Separierung hat den Hintergrund, dass man sich entscheiden kann, ob man in einem beispielsweise VIP System eine Modularität bauen kann. So kann man das beispielsweise 5 Homes Packet mit dem 10 Homes Packet kombinieren etc. (Rein hypotetisch) Oder halt nicht, wie der Einsteller es vorzieht.<br>

Egal was nun für eine Zählweise aufkommt, das System, sofern kein * vergeben wurde, zählt nun von 500 runter. Sobalt das System beim Spieler eine  Permission findet wird dann je nach Zählmethode definiert, wieviele Homes der Spieler maximal haben darf. Solange er in allen aktiven Level gleich viele Homes oder weniger besitzt, kann er sich zu seinen Homes teleportieren. Sollte das nicht mehr der Fall sein (Beispiel weil eine VIP-Packet ausgelaufen ist etc.) so wird das Teleportieren verhindert und dem Spieler gemeldet, er müsse soviele Homes löschen bis er wieder die maximale erlaubte Anzahl an Homes hat.<br>

Dies wird nun bei allen Level aktiven Level der Mechaniken Homes, Portale und Warps gecheckt.<br>
Diese doch etwas komplizierte Vorgang hat den Vorteil, dass Server sich sehr individuell einstellen können, um das erreichen zu können, was Sie selbst wollen.
