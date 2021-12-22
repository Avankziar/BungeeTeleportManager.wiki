# Beschreibung
PermissionLevel ist eine Submechanik um zu definieren, wo welche Spieler wieviel Homes beispielsweise haben und wo diese gelten.
Dazu werden Configeinstellungen und bestimmte "Zähl"-permission genutzt.
Aufgeteilt in der config_permissionlevel.yml und der commands.yml.

# Config PermissionLevel
In dieser Datei wird größtenteils alles definiert um zu bestimmen wer wo wieviele Homes, Portale und Warps hat. Dabei wird es in 3 Stufen, auch Level genannt, aufgeteilt.<br>
**Global**: Steht für den gesamten Proxy.
**Server**: Steht für den einzelnen Server oder Servergruppen (im weiteren Servercluster genannt), welcher in der normalen config.yml unter "ServerName" eingetragen ist.
**World**: Steht für die einzelne Welt oder Weltengruppen (im weiteren Worldcluster genannt).
Möchte man eine oder spezielle Level nicht nutzten, stellt man diese für die Mechanik einfach auf **false**. Möchte man auf den Abgleich von Homes, Portale und Warps komplett verzichten und allen Spieler eine unbegrenzte Anzahl ermöglichen, stellt man alles auf **false**.

**ClusterActive**: Definiert, ob man nur den einzelen Server/Welt nehmen möchte, wo sich später der Spieler befindet oder ob man Gruppen von Server/Welten nutzten möchte.
**Server.Cluster**: Definiert, wie die Gruppe von Server heißen soll, wo sich dieser Server automatisch drin befindet. (Achtung! Der config.yml Wert **ServerName** ist immer nach dem Namen zu benennen, wie der Server im BungeeCord eingetragen ist. Groß und Kleinschreibung bitte beachten! Das ist kein Name, wo man sich irgendetwas ausdenken kann!)
**Server.ClusterList**: Definiert alle Server, die sich in der gleichen Gruppe befinden. Gibt auch einen guten Überblick über die Gruppe.

Für die Welten, unterscheidet es sich von den Server nur soviel, dass man hier im Server selbst noch eine Lister alle WorldCluster anlegen kann. Aka eine Liste mit einer Liste. Bedeutet, dass man mehrere Pfade hinzufügen kann, wenn man mehrere WeltenCluster hinzufügt.

# Permission der PermissionLevel
Damit die config_permissionlevel.yml funktionieren kann, muss für jedes aktive Level eine Permission vergeben werden. Diese sind in der commands.yml zu finden. Die Default Permission sind:
**btm.count.portal.global.** für das globale Level. (Hier für die Portale)
**btm.count.home.server.** für das Server und ServerCluster Level (Hier für die Homes)
**btm.count.warp.world.** für das Welten und WeltenCluster Level. (Hier für die Warps)
Wie Ihr bestimmt bemerkt habt, hören diese Permission mit einem Punkt am Ende auf. Das hat damit zu tun, dass am Ende der Permission etwas erwartet wird.
Für das globale Level wird IMMER eine Zahl oder ein Sternchen erwartet. Diese Zahl, welche auch IMMER am Ende der anderen Permission erwartet wird, definiert, wieviel der Spieler maximal an Homes etc in diesem Level maximal haben darf. Mehr dazu weiter unten.
Für das server und world Level muss man vor der Zahl noch eine weitere Sache definieren. Das ist der Server/Welt oder der ServerCluster/WeltenCluster an sich. Das ist dafür, damit der Server checken kann, dass wenn sich der Spieler auf einem bestimmten Server oder Welt ist, dies unterscheiden kann.
Somit ist die eigentliche Angabe für die Permission wie folgt:
**btm.count.portal.global.<Zahl oder * >**
**btm.count.home.server.<Server oder ServerCluster>.<Zahl oder * >**
**btm.count.warp.world.<Welt oder WeltCluster>.<Zahl oder * >**

# Interner Ablauf der config_permissionlevel.yml
Beim Erstellen sowie beim Benutzen von Homes, Portale und Warps, wird geprüft ob der Spieler respektiv nicht zu viele Homes, Portale oder Warps hat pro Level.
Nehmen wir an, dass alle Level bei den Homes aktiv sind. Bei der Abfrage geht das System erst in den
