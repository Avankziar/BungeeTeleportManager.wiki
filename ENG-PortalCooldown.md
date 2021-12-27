The PortalCooldown is a way to prevent players from using the same portal in quick succession. It is divided into 2 sections. <br>

The first part is the default cooldown of the portal itself. This is the basic cooldown. <br>
When a cooldown is set, it is now checked whether the cooldown can be reduced by certain occurrences. There are 3 states:
* Owner status
* Member status
* Special permit (multiple)

These states are to be set in the configuration.

Means, in the case if he is the owner or member of the portal, this cooldown WILL be applied (if it is smaller than the previous cooldown larger). <br>
With the permission it is the case that if the player has the permission, the cooldown is applied if it is smaller than the previous cooldown.