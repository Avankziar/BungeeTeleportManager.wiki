# Vorwort
Durch den Commandtree kann man die Permission grob in 2 Kategorien unterteilen. Einem Permission von Befehlen und die Bypasspermissions.<br>
Die Permission von Befehlen sind selbst erklärend. Sie geben Zugang zum Befehl, somit verbleiben nur noch die Bypasspermission die im Verlauf erklärt werden.

# Tipp
Falls man mehrere Permissions für nur eine Gruppe verwenden möchte, kann man nötigen Permission so ändern, dass sie alle gleich heißen.
Somit spart man sich viel Arbeit beim Permission setzten.

# BypassPermission
Achtung! Die Permission, welche hier aufgelistet werden, sind die Standartpermission. Bedenkt, man kann aber jede Permission in der commands.yml verändern!
Bedenkt auch, dass Bestimmte Permission mit einem "." (Punkt) enden. Diese Permission erwarten dann am Ende eine Zahl. Bspw. Gibt es diese um zu definieren, wieviele Homes ein Spieler haben darf.

Alle Permissionpfade in der commands.yml starten mit "Bypass."

|Pfad|Permission|Beschreibung|
|----------|----------|----------|
|Back.Cost|btm.bypass.back.cost|Umgeht die Kosten für den /back.|
|Back.Delay|btm.bypass.back.delay|Umgeht den Config-Delay für /back.|
|DeathBack.Delay|btm.bypass.deathback.delay|Umgeht den Config-Delay für /deathback.|
|Custom.Delay|btm.bypass.custom.delay|Umgeht den Config-Delay für Custom-Teleports von externen Plugins.|
|Home.Other|btm.cmd.staff.home.home.other|Lässt den Spieler zu Homes andere Spieler Teleportieren.|
|Home.HomesOther|btm.cmd.staff.home.homes.other|Lässt den Spieler die Homes anderer Spieler einsehen.|
|Home.Admin|btm.bypass.home.admin|Lässt beim /homelist nach einem Server oder Welt sortieren.|
|Home.Toomany|btm.bypass.home.toomany|Lässt den Spieler zu seine Homes teleportieren, obwohl dieser schon zuviele Homes hat.|
|Home.Cost|btm.bypass.home.cost|Umgeht die Kosten für /sethome und /home.|
|Home.Forbidden|btm.bypass.home.forbidden|Lässt den Spieler trotz der Verbotenen Listen dort einen Home setzten.|
|Home.Delay|btm.bypass.home.delay|Umgeht den Config-Delay für /home.|
|Home.Count.World|btm.count.home.world.|Setzt mit einer Zahl am Ende, die Maximalen Homes auf dem PermissionLevel "Welt"|
|Home.Count.Server|btm.count.home.server.|Setzt mit einer Zahl am Ende, die Maximalen Homes auf dem PermissionLevel "Server"|
|Home.Count.Global|btm.count.home.global.|Setzt mit einer Zahl am Ende, die Maximalen Homes auf dem PermissionLevel "Global"|
|RandomTeleport.Cost|btm.bypass.randomteleport.cost|Umgeht die Kosten bei /randomteleport.|
|RandomTeleport.Delay|btm.bypass.randomteleport.delay|Umgeht den Config-Delay für /randomteleport.|
|SavePoint.Other|btm.bypass.savepoint.other|Lässt den Spieler zu dem SavePoint eines anderen Teleportieren|
|SavePoint.SavePointsOther|btm.bypass.savepoint.savepointsother|Lässt den Spieler die SavePoints von anderen Spieler einsehen.|
|SavePoint.Delay|btm.bypass.savepoint.delay|Umgeht den Config-Delay von /savepoint|
|Tp.Tpatoggle|btm.bypass.tp.tpatoggle|Umgeht die Automatische Anfrageblockierung von /tpa und /tpahere|
|Tp.Cost|btm.bypass.tp.cost|Umgeht die Kosten von /tpa und /tpahere|
|Tp.Forbidden|btm.bypass.tp.forbidden|Lässt Spieler trotz Verbotenlisten /tpa und /tpahere ausführen.|
|Tp.Silent|btm.bypass.tp.silent|Sendet dem Spieler die Nachricht, falls sich ein anderer Spieler zu einem Teleportiert.|
|Tp.Delay|btm.bypass.tp.delay|Umgeht den Config-Delay bei /tpa und /tpahere|
|Warp.Other|btm.bypass.warp.warp.other|Lässt den Spieler andere Spieler zu Warps warpen. (Ohne deren Einwilligung)|
|Warp.WarpsOther|btm.bypass.warp.warps.other|Lässt den Spieler die Warps anderer Spieler einsehen.|
|Warp.Count.World|btm.count.warp.world.|Setzt mit einer Zahl am Ende, die Maximalen Warps auf dem PermissionLevel "Welt"|
|Warp.Count.Server|btm.count.warp.server.|Setzt mit einer Zahl am Ende, die Maximalen Warps auf dem PermissionLevel "Server"|
|Warp.Count.Global|btm.count.warp.global.|Setzt mit einer Zahl am Ende, die Maximalen Warps auf dem PermissionLevel "Global"|
|Warp.Admin|btm.bypass.warp.admin|Falls die Perm vorhanden ist, kann man jeden Warp ändern sowie alle Warp-Permission/Passwort/Eigentümer Abfragen umgehen|
|Warp.Blacklist|btm.bypass.warp.blacklist|Lässt den Spieler zu Warps warpen, wo er auf der Blackliste steht.|
|Warp.Toomany|btm.bypass.warp.toomany|Lässt den Spieler warpen obwohl er zuviele Warps hat.|
|Warp.Cost|btm.bypass.warp.cost|Umgeht die Kosten beim /warpcreate und /warp|
|Warp.Forbidden|btm.bypass.warp.forbidden|Lässt den Spieler Warps auf Verbotenen Server und Welten erstellen.|
|Warp.Delay|btm.bypass.warp.delay|Umgeht den Config-Delay für /warp.|