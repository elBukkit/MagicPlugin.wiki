# Custom Icons

Magic supports "custom icons" by way of using 1.8 player skulls.

In order for these to work properly, you must be using the Magic resource pack, or at least [this specific part of it](https://github.com/elBukkit/MagicPlugin/blob/master/src/resource-pack/survival/assets/minecraft/models/item/skull_char.json).

This changes skull items when held in an inventory from this:

![Normal skulls](http://i.imgur.com/qXJwmGv.png)
to this:
![Magic Skulls](http://i.imgur.com/COH6rdF.png)

Note, in particular, that normal player skulls will be affected, too, so that is a consolation you will have to make to use custom icons.

Otherwise, your wand inventory will look like this:

![Broken inventory](http://i.imgur.com/rclAteO.png)

Making spells basically unreadable. If you can not use a resource pack, I recommend setting "url_icons_enabled: false" in your config.yml to turn off the custom icons.

## Customizing

A spell or wand can use any Minecraft skin as an icon texture. The icon will be the front of the head, though all sides of the head are visible when a spell item is held in a player's hand.

You can use an online database of heads to find one you like, such as [http://heads.freshcoal.com](Minecraft heads). You can also browse the collection of [textures made specifically for Magic here](http://mine.elmakers.com/#textures).

If you want to make your own, you can via a relatively simple process:

1. Create a skin as you would normally for a player, making the head an 8x8 icon.
2. Download your current skin and keep it as a backup.
3. Upload your "spell skin" to your Minecraft account.
4. Check "http://skins.minecraft.net/MinecraftSkins/NathanWolf.png" (using your own username)
5. Once the skin image above changes to your spell icon (this may take some time!), record its URL- you should be redirected to an image like "http://textures.minecraft.net/texture/4a41b28f5f8bc079342b2f49d3b8b649e89b60754a3acbad681cdc86a5"
6. Re-upload your own skin to restore your sense of self.
7. Put the texture URL you recorded into your spells.yml config, under the "icon_url" property.

