# Magic Mobs

Magic lets you create custom mobs that you can spawn into the world. There are several built-in default mobs that you can look at in the [mobs.defaults.yml](/elBukkit/MagicPlugin/blob/master/src/main/resources/defaults/mobs.defaults.yml#L51) file.

Magic Mobs can have custom equipment, health, names, loot drops and health. They can also randomly cast spells.

Magic mob loot can include magic items and Skill Points.

## Spawning Via Command

You can spawn a Magic Mob in-game at your target location with the "mmob spawn" command, e.g.
```
/mmob spawn warlock
/mmob spawn mutant_captain
```

As always, use tab-completion for options in-game!

You can also spawn mobs from other plugins or via command blocks by providing a location:
```
/mmob spawn warlock 100 64 100 world
```

## Customizing and Adding new Mobs

You may edit the plugins/Magic/mobs.yml file to add Magic Mobs or customize existing ones, just like you would with spells or wands.

## Natural Spawning

You can use the [Magic Worlds](/elBukkit/MagicWorlds/wiki) plugin to have Magic Mobs spawn naturally in your worlds.

See the [Apocalypse Mix-in](/elBukkit/MagicWorlds/blob/master/src/main/resources/examples/mixins/apocalypse.yml) example for an idea of how to accomplish this. More documentation on MagicWorlds will be added in the future!