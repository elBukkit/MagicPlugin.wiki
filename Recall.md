# The Recall Action

The Recall action, which powers the Recall spell in the survival configs, can be used to set up a collectable waypoint system.

This requires that you have Essentials or CommandBook for warps.

You would first set up warps in-game. Then you can customize the Recall spell to use those warps, like this:

```
recall:
  parameters:
    warps:
      chicago:
        icon: iron_nugget
        name: Chicago Warzone
        description: Leave this world
        locked: true
```

Add an entry under "warps" for each warp you want to show in the menu. You can give each warp an icon or an icon_url.

The "locked" parameter specifies that a warp is not available to a player until they unlock it.

## Unlocking Warps

The "warpunlock" spell can be used to unlock a warp for a player. It can be done with a command, like this:

`/castp <player> warpunlock unlock chicago`

Giving the name of the warp to unlock.

This can be used in combination with WorldGuard regions and the WorldGuardExtraFlags plugin. Make a region around the warp area, and add the following flag:

`region flag chicago -w world console-command-on-entry /castp %username% warpunlock unlock chicago`

Then the warp will unlock for a player when they enter the region.
