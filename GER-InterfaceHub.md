# Beschreibung
BTM unterstützt das Plugin **InterfaceHub(IFH)**. Es ist aber nicht darauf angewiesen.<br>
Damit IFH auch geladen wird muss in der config.yml die Werte (Enable.InterfaceHub.Providing.Teleport und/oder Enable.InterfaceHub.Consuming.Vanish) auf true sein.

# Teleport
BTM stellt über IFH das Interface des **Teleport** zu Verfügung, bedeutet über IFH könnten anderen Plugins mit BTM Spieler teleportieren und gleichzeitig auf die Back Mechanik einwirken. Falls dies nicht gewünscht ist oder IFH nicht installiert ist, kann man BTM immer noch direkt implementieren um die CustomTeleportEvent zu rufen, damit BTM darauf reagiert. Mehr dazu [hier](https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-CustomEvents)

# Vanish
BTM besitzt einen Silent Teleport (dt. "leiser/stiller Teleport"). Dies ermöglicht den ausführenden Spieler zu einem anderen Spieler sind leise zu teleportieren, bedeutet, der angewählte Spieler bekommt keine Nachricht darüber. Jedoch kann der Befehl, wenn in der config.yml die Werte (SilentTp.Vanish.DoGamemode und/oder SilentTp.Vanish.DoVanish) auf true stehen, den Spieler in den Gamemode Spectator und/oder in den Vanish zu setzten. Für den Vanish muss natürlich ein Plugin dies auch unterstützen. Falls ein Vanish Plugin vorhanden ist, aber kein IFH unterstützt wird, kann auch ein Befehl statt IFH benutzt werden. Aber **Achtung**, es kann sein, je nach Einstellung im Vanish Plugin dass der Gamemode nicht korrekt übernommen wird.