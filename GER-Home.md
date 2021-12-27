Willkommen zum Wiki von BungeeTeleportManager (BTM)!

# Beschreibung
BTM ist gedacht als Plugin welches sich um alle Varianten des Teleports, Server intern und extern (Bungeecord) kümmert.<br>
Dabei unterscheidet es nach den verschiedensten Mechaniken, die jeweils einen anderen Gedanken verfolgen. Mehr unter Mechaniken.

# Features
BTM bieten neben den normalen Homes, Tpa/Tp und Warps auch die Möglichkeit des CustomTeleports. Dies ist eine API für andere Plugins um Spieler über Server hinweg teleportieren zu können, ohne sich großartig darum kümmern zu müssen. Gleichzeitig bindet diese Möglichkeit die externen Plugins an die Back Mechanik an. Dazu kommen noch Deathback sowie noch viele weitere geplante Features.

# CommandTree
Der CommandTree ist eine seperate Mechanik, welche dem Plugin erlaubt, jeden Befehl und jede Permission änderbar zu machen. Die zugehörige Yaml ist commands.yml. Dort wird alles geändert, bedenkt aber es benötigt einen Serverstart um die Änderungen wirksam zu machen!
Diese Mechanik macht es auch möglich, dass Bspw. bei Homes und Warps die Namen tabbar gemacht werden und zwar individuell für jeden Spieler. Gleichzeitig werden auch Befehle nicht angezeigt, falls man die Permission dafür nicht besitzt.

# Mechaniken
Alle Mechaniken, außer Back und Deathback, sowie deren Befehle können per Config ausgeschaltet werden. Bedeutet, selbst OPs haben keinen Zugriff mehr darauf.<br>
Desweiteren sind alle Mechaniken mit einem Vorher und Nachher "GiveEffect" Methode ausgestattet, welche aber per Config natürlich auch deaktiviert werden kann.<br>
Auch haben alle Mechaniken einen einstellbaren Delay, wann man teleportiert wird. Per Bypass Permission kann dies umgangen werden, jedoch ist der Minimum Cooldown auf 25 Millisekunden eingestellt, dies ist deshalb so eingerichtet, dass der Server mindestens 1 Tick hat um reagieren zu können.<br>
Falls ein Economy-System und Vault eingestellt sind, kann man für alle außer Deathback und Tp (Tpa geht!) Geld fordern. Jedoch wird NUR bei Warps eine Bestätigung eingefordert!<br>

# Geplante Mechaniken
Hier werden alle Mechaniken aufgelistet, welche noch in Planung sind.
* EntityTeleport, per Interaktion mit einem Entity, wird der Spieler zu dem jeweiligen Koordinaten geschickt.
* GUIs für fast alle Mechaniken