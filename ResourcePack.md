### The Official Magic Resource Pack

Magic has an official resource pack that adds only two items (meaning it
won't conflict with other resource packs):

-   A special wand item, which overrides the wood\_hoe (now the default
    wand item in Magic)
-   The command block, so [Automata](Automata) look a little more
    ominous.

[![Resource Pack](http://img.youtube.com/vi/lVZfKzUvwuo/0.jpg)](http://www.youtube.com/watch?v= lVZfKzUvwuo)

### Using on Your Server

You are welcome to use my hosted zip file - though I reserve the right
to remove this in the future if the bandwidth cost ever gets too high
(um, like, not free). Simply add the following to your server.properties
file:

```
resource-pack=<https://s3-us-west-2.amazonaws.com/elmakers/Magic/Magic-RP.zip>
```

RP's are available for the example customized configurations as well:

Potter: 
<https://s3-us-west-2.amazonaws.com/elmakers/Magic/Magic-potter-RP.zip>

Bending: 
<https://s3-us-west-2.amazonaws.com/elmakers/Magic/Magic-bending-RP.zip>

### Customizing

You are also welcome to download the zip and modify it as you wish, it
is provided completely free as in everything. Just unzip, modify, re-zip
and host somewhere public.

I chose to use the wood\_hoe as my default item for a few reasons:

-   It's rarely crafted by players
-   It's enchantable, so it won't have to get swapped out on the
    enchantment table
-   It has no natural lore (+ Damage)
-   It won't block on right-click, which makes for wonky wand behavior
-   I dunno, it doubles as a hoe, which is handy?

It's up to you what item you want to use, just make config.yml match (in
the future I'd like to have a configurable set of crafting recipes).

The default configuration also prohibits crafting of items used as wand icons, so a player will not be able to craft a wooden hoe. This is customizable, of course!

### Source

The resource pack source and assets are available here:

<https://github.com/elBukkit/MagicPlugin/tree/master/src/resource-pack>
