# Description
BTM supports the ** InterfaceHub (IFH) ** plug-in. But it does not depend on it. <br>
So that IFH is also loaded, the values ​​(Enable.InterfaceHub.Providing.Teleport and / or Enable.InterfaceHub.Consuming.Vanish) must be set to true in config.yml.

# Teleport
BTM provides the interface of the ** Teleport ** via IFH, which means that other plugins with BTM can teleport players via IFH and at the same time act on the back mechanics. If this is not desired or IFH is not installed, BTM can still be implemented directly to call the CustomTeleportEvent so that BTM reacts to it. More about this [here] (https://github.com/Avankziar/BungeeTeleportManager/wiki/GER-CustomEvents)

# Vanish
BTM has a Silent Teleport. This enables the executing player to quietly teleport to another player, which means that the selected player does not receive any message about this. However, if the values ​​(SilentTp.Vanish.DoGamemode and / or SilentTp.Vanish.DoVanish) are set to true in the config.yml, the command can set the player to the Spectator and / or Vanish game mode. For the Vanish, of course, a plugin must also support this. If a Vanish plugin is available but IFH is not supported, a command can be used instead of IFH. But ** attention **, depending on the setting in the Vanish plugin, the game mode may not be correctly adopted.