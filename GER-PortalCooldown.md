Der PortalCooldown ist ein Weg um Spieler davon anzuhalten, das gleiche Portal schnell in Folge zu benutzen. Es ist dabei in 2 Abschnitte geteilt.<br>

Der erste Teil ist der Default Cooldown des Portals an sich. Dieser ist der Basis Cooldown.<br>
Beim setzten eines Cooldowns, wird nun geprüft ob der Cooldown durch bestimmte Vorkommnisse reduziert werden kann. Dabei gibt es 3 Zustände:
* Eigentümerstatus
* Mitgliedstatus
* Spezial Permission (Mehrfach)

Diese Zustände sind in der config einzustellen.

Bedeutet, in dem Fall wenn er Eigentümer oder Mitglied des Portals ist, wird dieser Cooldown angewand(Sofern er kleiner als der vorangegangene Cooldown größer ist).<br>
Bei dem Permission ist es so, dass wenn die Permission der Spieler hat, so wird der Cooldown angewand, sofern er kleiner als der vorangegangener Cooldown.