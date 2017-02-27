# Heroes Integration

Use the "/mskills" command for a graphical skills menu. You may take items out of the skills menu and place them in your hotbar for use as quick-select skills.

You can also use the skill book (/mgive skillbook) to access the skill selector menu.

The "heroes" wand (/mgive heroes) will automatically fill with available skills, and can be used like any other wand to activate your skills.

[![Heroes Integration Video](http://img.youtube.com/vi/MUSSXXSS6KM/0.jpg)](http://www.youtube.com/watch?v=MUSSXXSS6KM)]

## Example Configs

If using Heroes and Magic together, you may want to add "example: heroes" to Magic's config.yml. 

This will enable cool down timers on hotbar skills, and add crafting recipes for the Heroes wand and Skill Book.

It will also enable the "flatskulls" resource pack (unless you have a different RP selected), which will make the skill icons look flat instead of cubed.

## Skill Configs

In order to get icons for your skills, you will need to edit your skills.yml. Put an "icon: blaze_rod" line in to use an item for an icon, or "icon-url: http://some_skin_url" to use a custom player head icon.

You can also add a "icon-disabled" or "icon-disabled-url" for an icon to display when it is unavailable for casting (cooldown, mana, etc).

A "name" property in a skill can also be added to give a skill a nicer name for the skill item title.

## Resource Pack

If you use your own RP, you may want to get the [flat skull icon model for your resource pack](https://github.com/elBukkit/MagicPlugin/blob/93e205d667f042b40f48eafe17ad4296e0d962ae/src/resource-pack/survival/assets/minecraft/models/item/skull_char.json).