If you have the [LibsDisguises](https://www.spigotmc.org/resources/libs-disguises-free.81/) plugin installed, magic can use disguises in mob configs and spells using the Disguise action.

# Player disguises

Player disguises can be done with `type: player`. You must provide a `name` for the player to use. By default the disguise will use that player's skin.

You can however provide a different player name with the `skin` property, or else a saved skin as a JSON string.

Use the command `/mage skin` in-game to dump your own skin JSON, for copying into configs. It may be easiest to use this command from the console, e.g. `/mage NathanWolf skin` so it is easy to copy+paste, but keep in mind the target player (you) still needs to be online for this to work.

In this way you can use a specific skin (change your skin to that skin, then use `/mage skin`) without having to have a specific player account *currently* using that skin.