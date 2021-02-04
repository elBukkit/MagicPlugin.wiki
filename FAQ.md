# Frequently Asked Questions

**How do I customize spells and wands?** <details><summary>Answer</summary><p>
Do not edit the files in the "defaults" folder. The files in "plugins/Magic" will override the defaults, so put any customizations you want to make in there. This includes changing default spell behavior, disabling defaults, or adding new spells and wands. 

Keep in mind that whatever you add to your customized files gets _added_ to the defaults. If you'd like to start completely fresh with your own configs, and/or copy entire spells from the default configs, it's best to disable the defaults via "**load_default_spells: false**" in config.yml.

See [the Customization Section](Customization) for more information.
</p></details>

**My broomstick won't move!** <details><summary>Answer</summary><p>
You're using Paper and have set `armor_stand_tick` to false. Set it back to true.
Broomsticks (and other things) in Magic use armor stands, so turning off their ability to move will break them.

**How do I change the Spell Point Cooldown?** <details><summary>Answer</summary><p>
You can change the spell point cooldown globally or per-spell by editing the spell config. See [SP Balancing](SpellPoints#balancing-sp) for more information.

**I'm getting errors from my configs!** <details><summary>Answer</summary><p>
First, check to make sure you are using spaces in your yaml configs, and not tabs.

It's a good idea to get an editor that understands Yaml, rather than using something like Notepad.

Also make sure you do not have any leading spaces at the top level, `example: potter` is good, ` example potter` is not.

Try to use a [Yaml validation tool](http://yaml-online-parser.appspot.com) to see where your errors are before asking for help.

The in-game editor (`/mconfig editor`) will also help spot these kind of errors.
</p></details>

**My wand is acting weird in creative mode** <details><summary>Answer</summary><p>
Wands don't really work in creative mode, there's not much I can do about that.
</p></details>

**How do I localize or change the text in this plugin?** <details><summary>Answer</summary><p>
All of Magic's in-game text can be changed in plugins/Magic/messages.yml

See [the Messages Section](Messages) for more information.

</p></details>

**How do I turn on the Harry Potter/Star Wars/Bending/Guns?** <details><summary>Answer</summary><p>
See the [Examples](Examples) section.
</p></details>

**How does Potterworld do X?** <details><summary>Answer</summary><p>
Potterworld has their own private custom configs loosly based on the potter configs, as well as a host of private, custom plugins. I am not directly affiliated with this server and can't provide any details of what they do there.
</p></details>

**How do I change shop prices?** <details><summary>Answer</summary><p>

See here for information on customizing shops: [Shops](https://github.com/elBukkit/MagicPlugin/wiki/Shops#changing-prices)

</p></details>

**How can I start making my own spells, wands and recipes?** <details><summary>Answer</summary><p>
All of the survival configs can be seen here: https://github.com/elBukkit/MagicPlugin/tree/master/Magic/src/main/resources/examples/survival

This is a great place to start learning about the plugin. The best way to learn is to example a spell you are familiar with in-game to see how it works.

earthquake and singularity are good spells to look at if you're curious how some of the more complex spells work. The Customization section https://github.com/elBukkit/MagicPlugin/wiki/Customization is also a good place to start.

You can also visit the [elMakers sandbox server](http://sandbox.elmakers.com) for a live spell editor that has syntax highlighting error detection, auto-complete, and lets you test your spells out live on the server at `sandbox.elmakers.com`.
</p></details>

**How can I see crafting recipes?** <details><summary>Answer</summary><p>
All of the survival crafting recipes can be seen here: [crafting configs](https://github.com/elBukkit/MagicPlugin/tree/master/Magic/src/main/resources/examples/survival/crafting)

They are also viewable on your server, in plugins/Magic/defaults/crafting.defaults.yml
</p></details>

**Why are all the crafting recipes full of nether stars?** <details><summary>Answer</summary><p>
I chose nether stars because I consider it an "end game" sort of item, and I want wands to be something players progress to, something they earn. This is configurable, of course!
</p></details>

**Sometimes my wands randomly stop working!** <details><summary>Answer</summary><p>
If you are running on CraftBukkit/Spigot 1.7, make sure to use the special [CB Build](http://dev.bukkit.org/plugins/magic/). In particular, creative mode and many plugins will destroy the special custom data attached to wands. Magic works much better on 1.8 servers.

If you are running on 1.8 or above, it may be a plugin that is improperly saving and restoring items.
</p></details>

**I can't see [spell icons](https://github.com/elBukkit/MagicPlugin/wiki/Icons) they're just diamond axes!**<details><summary>Answer</summary><p>
You will need to use the [Resource Pack](ResourcePack) for the spell and wand icons to show up properly.
</p></details>

**What is the rank progression?** <details><summary>Answer</summary><p>
Wands progress from Beginner, to Student, Apprentice, Master, Engineer, Architect. The Engineer and Architect ranks are locked by default (see below). I use a [customized enchanting.yml](https://github.com/elBukkit/MagicPlugin/blob/master/Magic/src/examples/elworld/enchanting.yml) on my survival server to tie the wand rank to player rank, but otherwise it is entirely a property of the wand. 

If a player loses their wand, they lose all of their progress.
</p></details>

**How can I enable the Engineering magic?** <details><summary>Answer</summary><p>
Because it can unbalance a server economy, be used for mega-griefing, and generally allows player a level of power not normally given to anyone but head architects or other staff with WorldEdit permissions- Engineering magic is off-limits in the default configurations. 

When players reach the end of the Master path, they will be prompted to learn Rollback (the "undo" spell). If you wish, you can provide them with this spell via a spell shop- there is an "engineershop" spell built into Magic for this purpose, to be used in a [Citizens NPC](NPC) trait.

Likewise, Architect is locked on the "Absorb" spell, and there is an "architectshop" NPC spell to allow players to unlock the final rank.
</p></details>

**A player has lost their wand, what can I do?** <details><summary>Answer</summary><p>
The "restore" command can be used to restore a player's bound wands. This only works if the wands are set to "bound" in the configs and have bound to the player. 

`/wandp <player> restore`

Will restore a player's wands. Only one wand of each type is saved, so this may not work well for players that keep multiple different wands.
</p></details>

**How do I allow spells to target NPCs?** <details><summary>Answer</summary><p>
Spells won't target NPCs by default. You can turn this on by adding "target_npc: true" to a spell's parameters. To turn this on for all spells, use the "default" entry in spells.yml, like so:
```
default:
 parameters:
   target_npc: true
```
</p></details>

**The resource pack does not load right away, how can I change that?** <details><summary>Answer</summary><p>
See this config option from config.yml:
```
# This will delay sending resource packs to players. This can mitigate issues with the vanilla
# client timing out on connect due to RP processing on potato computers.
# This value is in milliseconds.
# Set this to 0 to set resource packs immediately on join.
resource_pack_delay: 2000
```
</p></details>


**How do I change it so players can't use specific spells in a region?** <details><summary>Answer</summary><p>
This can be done using WorldGuard 6.2 or higher, Magic will add some custom flags:
```
region flag arena -w world blocked-spells kill,torture
```

For more info see the [Regions](Regions) section.
</p></details>