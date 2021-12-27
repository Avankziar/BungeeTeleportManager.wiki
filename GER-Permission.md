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

Falls &lt;Mechanik&gt; in der **Permission** kommt, sind die Mechaniken in der Kleinschreibung gemeint:<br>
back, deathback, deathzone, custom, entitytransport, firstspawn, home, portal, randomteleport, respawn, savepoint, tpa, teleport, warp<br>
Mit einer &lt;Zahl&gt; sind ganze Zahlen (1 oder 2 oder 42) gemeint.<br>
Mit &lt;EnityType&gt; sind alle [Entity Typen](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) in Minecraft gemeint in Kleinschreibung.<br>
Mit &lt;Server&gt; sind Server oder ServerCluster des PermissionLevelSystem gemeint.
Mit &lt;World&gt; sind Welten oder WeltenCluster des PermissionLevelSystem gemeint.

|Pfad|Permission|Beschreibung|
|----------|----------|----------|
|Cost|btm.bypass.cost.&lt;Mechanik&gt;|Umgeht die Kosten für die jeweilige Mechanik.|
|Delay|btm.bypass.delay.&lt;Mechanik&gt;|Umgeht die Teleportverzögerung für die jeweilige Mechanik.|
|Forbidden.Create|btm.bypass.forbidden.create.&lt;Mechanik&gt;|Umgeht das Verbot, in der jeweiligen Mechanik, bspw. Homes setzten zu können, wenn das in den Forbiddenlist drin stehen würde.|
|Forbidden.Use|btm.bypass.forbidden.use.&lt;Mechanik&gt;|Umgeht das Verbot, in der jeweiligen Mechanik, bspw. Homes nutzen  zu können, wenn das in den Forbiddenlist drin stehen würde.|
||||
|EntityTransport.Admin|btm.bypass.entitytransport.admin|Übergeht alle nicht weiter genannten Entitytransport Permission Bypasse. Bspw. Eigentümerstatusabfrage|
|EntityTransport.AccessList|btm.bypass.entitytransport.accesslist|Lässt die Zugriffslisten anderer Spieler sehen.|
|EntityTransport.Serialization|btm.bypass.entitytransport.serialization.&lt;EnityType&gt;|Erteilt das Rechts, dass angegebene Entity transportieren zu dürfen(Sofern nicht andere Permission fehlen etc.)|
||||
|Home.Other|btm.cmd.staff.home.home.other|Lässt den Spieler zu Homes andere Spieler Teleportieren.|
|Home.HomesOther|btm.cmd.staff.home.homes.other|Lässt den Spieler die Homes anderer Spieler einsehen.|
|Home.Admin|btm.bypass.home.admin|Lässt beim /homelist nach einem Server oder Welt sortieren.|
|Home.Toomany|btm.bypass.home.toomany|Lässt den Spieler zu seine Homes teleportieren, obwohl dieser schon zuviele Homes hat.|
|Home.Count.World|btm.count.home.world.&lt;World&gt;.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Homes auf dem PermissionLevel "Welt"|
|Home.Count.Server|btm.count.home.server.&lt;Server&gt;.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Homes auf dem PermissionLevel "Server"|
|Home.Count.Global|btm.count.home.global.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Homes auf dem PermissionLevel "Global"|
||||
|Portal.Other|btm.bypass.portal.portals.other|Um beim **/portals** Befehl die Portale der anderen Spieler zu sehen.|
|Portal.Admin|btm.bypass.portal.admin|Falls die Perm vorhanden ist, kann man jedes Portal ändern sowie alle Portal-Permission/Eigentümer Abfragen umgehen, sowie sich alle Infos zu einem Portal anzeigen lassen.|
|Portal.Placer|btm.bypass.portal.placer|Wird benötigt um durch die Blockreplacer des **/portalitem** diese in Netherportale, Endportale und Endgateway Blöcke zu ändern.|
|Portal.Blacklist|btm.bypass.portal.blacklist|Lässt den Spieler zu Portale nutzen, obwohl er auf der Blackliste steht.|
|Portal.Toomany|btm.bypass.portal.toomany|Lässt den Spieler Portale nutzen obwohl er zuviele Portale hat.|
|Portal.Count.World|btm.count.portal.world.&lt;World&gt;.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Portale auf dem PermissionLevel "Welt"|
|Portal.Count.Server|btm.count.portal.server.&lt;Server&gt;.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Portale auf dem PermissionLevel "Server"|
|Portal.Count.Global|btm.count.portal.global.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Portale auf dem PermissionLevel "Global"|
||||
|SavePoint.Other|btm.bypass.savepoint.other|Lässt den Spieler zu dem SavePoint eines anderen Teleportieren|
|SavePoint.SavePointsOther|btm.bypass.savepoint.savepointsother|Lässt den Spieler die SavePoints von anderen Spieler einsehen.|
||||
|Tp.Tpatoggle|btm.bypass.tp.tpatoggle|Umgeht die Automatische Anfrageblockierung von /tpa und /tpahere|
|Tp.Silent|btm.bypass.tp.silent|Sendet dem Spieler die Nachricht, falls sich ein anderer Spieler zu einem Teleportiert.|
||||
|Warp.Other|btm.bypass.warp.warp.other|Lässt den Spieler andere Spieler zu Warps warpen. (Ohne deren Einwilligung)|
|Warp.WarpsOther|btm.bypass.warp.warps.other|Lässt den Spieler die Warps anderer Spieler einsehen.|
|Warp.Admin|btm.bypass.warp.admin|Falls die Perm vorhanden ist, kann man jeden Warp ändern sowie alle Warp-Permission/Passwort/Eigentümer Abfragen umgehen|
|Warp.Blacklist|btm.bypass.warp.blacklist|Lässt den Spieler zu Warps warpen, wo er auf der Blackliste steht.|
|Warp.Toomany|btm.bypass.warp.toomany|Lässt den Spieler warpen obwohl er zuviele Warps hat.|
|Warp.Count.World|btm.count.warp.world.&lt;World&gt;.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Warps auf dem PermissionLevel "Welt"|
|Warp.Count.Server|btm.count.warp.server.&lt;Server&gt;.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Warps auf dem PermissionLevel "Server"|
|Warp.Count.Global|btm.count.warp.global.&lt;Zahl&gt;|Setzt mit einer Zahl am Ende, die Maximalen Warps auf dem PermissionLevel "Global"|