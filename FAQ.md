# Frequently Asked Questions

**Q** How do I customize spells and wands?

**A** Do not edit the files in the "defaults" folder. The files in "plugins/Magic" will override the defaults, so put any customizations you want to make in there. This includes changing default spell behavior, disabling defaults, or adding new spells and wands. See [the Customization Section](Customization) for more information.

***

**Q** How do players get wands and progress?

**A** The default configs are survival-oriented, players craft wands and enchant them to rank up. Magic also comes with some [built-in spell and wand shops](NPC), and wands and spells can be sold in dtlTraders, Shopkeepers,[Essentials](Integration) sign shops and possibly other shop plugins.

***

**Q** Why are all the crafting recipes full of nether stars?

**A** I chose nether stars because I consider it an "end game" sort of item, and I want wands to be something players progress to, something they earn. This is configurable, of course!

***

**Q** Sometimes my wands randomly stop working!

**A** If you are running on CraftBukkit 1.7, make sure to use the special [CB Build](http://dev.bukkit.org/plugins/magic/). In particular, creative mode and many plugins will destroy the special custom data attached to wands. Magic works much better on 1.8 servers.

If you are running on 1.8, it may be a plugin that is improperly saving and restoring items.

***

**Q** The [spell icons](https://github.com/elBukkit/MagicPlugin/wiki/Icons) are tiny, I can barely see them!

**A** You will need to use the [Resource Pack](ResourcePack) for the spell icons to show up properly. It modifies the appearance of the player skull when shown as an inventory icon.

***

**Q** I'm trying to get the [Automata](Automata) to work, what am I doing wrong?

**A** You must first enable command blocks in your server.properties file. Make sure you are not standing in a Towny, Factions PreciousStones, WorldGuard or other protected area. It may be necessary to use a spell like Blob or SuperBlob to generate some "seed" material for the Automata to grow. Some configurations, like Defenders, can be tricky to get going- but if it spawns and dies (announcing, dropping loot, etc), things are probably working as intended.

***

**Q** What is the rank progression?

**A** Wands progress from Beginner, to Student, Apprentice, Master, Engineer, Architect. The Engineer and Architect ranks are locked by default (see below). I use a [customized enchanting.yml](https://github.com/elBukkit/MagicPlugin/blob/master/Magic/src/examples/elworld/enchanting.yml) on my survival server to tie the wand rank to player rank, but otherwise it is entirely a property of the wand. 

If a player loses their wand, they lose all of their progress.

***

**Q** How can I enable the Engineering magic?

**A** Because it can unbalance a server economy, be used for mega-griefing, and generally allows player a level of power not normally given to anyone but head architects or other staff with WorldEdit permissions- Engineering magic is off-limits in the default configurations. 

When players reach the end of the Master path, they will be prompted to learn Rollback (the "undo" spell). If you wish, you can provide them with this spell via a spell shop- there is an "engineershop" spell built into Magic for this purpose, to be used in a [Citizens NPC](NPC) trait.

Likewise, Architect is locked on the "Absorb" spell, and there is an "architectshop" NPC spell to allow players to unlock the final rank.

***

**Q** A player has lost their wand, what can I do?

**A** The "restore" command can be used to restore a player's bound wands. This only works if the wands are set to "bound" in the configs and have bound to the player. 

`/wandp <player> restore`

Will restore a player's wands. Only one wand of each type is saved, so this may not work well for players that keep multiple different wands.

***

**Q** It says wands can be combined on an anvil, but... ?

**A** It should work, but the "result" slot on the anvil will always appear empty. Just click it anyway, and it will combine your wands.