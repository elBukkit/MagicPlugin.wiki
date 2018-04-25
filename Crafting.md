Magic can add custom crafting recipes for wands or magic items.

The default recipes provided in the survival configs can be seen here: [Crafting Recipes](http://magic.elmakers.com/#crafting)

The configs for these recipes can be seen here: [Survival Crafting Configs](https://github.com/elBukkit/MagicPlugin/tree/master/Magic/src/main/resources/examples/survival/crafting)

## Custom Recipes

As always, looking at one of the default configs is the best way to learn how to make your own.

Take the default wand recipe, for instance:
```
# This is a unique name for this recipe
wand:
  # This defines the recipe output, this can be wand,item,spell or brush
  output_type: wand

  # This defines the item that will be crafted, this will be a wand, item or spell key
  # depending on the output type
  output: wand 

  # This defines the materials that will be required to craft this wand
  materials:
    o: nether_star
    i: blaze_rod

  # This defines the shape of the recipe, row_1 is the top. Each row may
  # have up to 3 characters that map to the materials listed above.
  row_1: o
  row_2: i
  row_3:
```