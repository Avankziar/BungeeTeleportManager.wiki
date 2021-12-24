# Beschreibung
BTM unterstützt das Plugin **InterfaceHub(IFH)**. Es ist aber nicht darauf angewiesen.<br>
Damit IFH auch geladen wird muss in der config.yml die Werte (Enable.InterfaceHub.Providing.Teleport und/oder Enable.InterfaceHub.Consuming.Vanish) auf true sein.

# Teleport
BTM stellt über IFH das Interface des **Teleport** zu Verfügung, bedeutet über IFH könnten anderen Plugins mit BTM Spieler teleportieren und gleichzeitig auf die Back Mechanik einwirken. Falls dies nicht gewünscht ist oder IFH nicht installiert ist, kann man BTM immer noch direkt implementieren um die CustomTeleportEvent zu rufen, damit BTM darauf reagiert.

# Vanish