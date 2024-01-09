# Check Actions

Spell requirements, or 'checks' are powerful actions that can allow for intricate and complex spell designs. You can create spells which require, check for, or react to specific circumstances. Depending on the way these requirements are used, you can check attributes or requirements on the caster of the spell, the target of the spell, or even external factors in the environment.

There are currently about 11 different spell actions that fall under the 'Check' umbrella, which are divided into specific categories for ease of understanding and use by spell creators. It should be noted that using 'invert: true' can reverse the check of some spells, for example if a spell checks an integer is 'higher' than X it will instead check if integer is 'lower' than X.

## CheckBlock

The CheckBlock action reacts to certain features of the targeted block. This action defaults to the block directly at the caster, but it can be attached to a CustomProjectile to react to the block it hits. It can also be put in a Sphere, Disc, or other shape action to check all blocks within an area.

### - allow\_brush:

allow\_brush: (true/false)

This can be set to true or false, and will continue onto its sub-actions depending on the check. For example, if this is set to 'false' and the spell finds a block which is found in the spell's 'brush' parameter, it will not continue to its sub-actions.

### - not\_brush:

not\_brush: (true/false)

This can be set to true or false, and will continue onto its sub-actions depending on the check. It is the opposite of 'allow\_brush'.

### - allowed:

allowed: (string)

This requires a string of the blocks this spell is allowed to check for. If the spell targets a block found in the string, it will be able to continue to its sub actions. Otherwise, it will fail/skip.

### - biome\_actions:

WIP

### - biomes:

biomes:

- biome1
- biome2

This will check for any biomes in the list as formatted above. If a biome in the list is found, it will continue to its sub actions, otherwise it will fail.

### - not\_biomes:

not\_biomes:

- biome1
- biome2

This will check for any biomes in the list as formatted above. If a biome in the list is found, it will not continue to its sub actions, and it will fail. It is the opposite of 'biome'.

### - block\_actions:

WIP

### - check\_permission:

WIP

### direction:

direction: (string)

This checks the block in the designated direction from the caster, such as 'up' or 'down'.

### - direction\_count:

direction\_count: (integer)

This checks a designated number of blocks in the direction designated by 'direction', rather than just the closest one.

## CheckEntity

The CheckEntity action will react to certain entity types, and certain factors of the targeted entity. It can check the target of a CustomProjectile, or even all entities within an AreaOfEffect and run sub-actions for each. Otherwise, it will default to the entity the caster is looking at.

### - allow\_caster:

allow\_caster: (true/false)

Whether the spell is allowed to check the caster or not, if false it will ignore the caster when checking entities.

### - only\_caster:

only\_caster: (true/false)

Similarly to 'allow\_caster', if true this will allow the spell to check the caster entity, but it will only target the caster entity and no others.

### allowed\_entities:

allowed\_entities:

- entity1
- entity2

This will check for any entities in the list as formatted above. If an entity in the list is found, it will continue to its sub actions, otherwise it will fail.

### - allowed\_entity\_classes:

allowed\_entities:

- entity\_class1
- entity\_class2

This will check for any entities types, such as 'Damageable' or 'LivingEntity', in the list. If an entity in the list is found, it will continue to its sub actions, otherwise it will fail.

### - denied\_entities:

denied\_entities:

- entity1
- entity2

This will check for any entities in the list as formatted above. If an entity in the list is found, it will fail. It is the opposite of 'allowed\_entities'.

### - denied\_entity\_classes:

denied\_entities:

- entity\_class1
- entity\_class2

This will check for any entities types, such as 'Damageable' or 'LivingEntity', in the list. If an entity in the list is found, it will fail. It is the opposite of 'allowed\_entity\_classes'.

### - on\_fire:

on\_fire: (true/false)

This will check if the target entity is on fire. If true it will only continue to its sub-actions if the target is alight. If false it will only continue if the target is not on fire.

### - on\_ground:

on\_ground: (true/false)

This will check if the target entity is on ground. If true it will only continue to its sub-actions if the target is on the ground. If false it will only continue if the target is in the air.

## CheckHealth

The CheckHealth action will check the health of the target and move on to the sub-actions depending on whether it succeeds the check.

### - max\_health:

max\_health: (number)

The maximum health the target can have. The spell will fail its sub-actions if the target's health is over this number.

### - min\_health:

min\_health: (number)

The minimum health the target can have. The spell will fail its sub-actions if the target's health is below this number.

### - as\_percentages

as\_percentages: (true/false)

If this is set to true, the 'min\_health' and 'max\_health' will be read as percentages rather than flat numbers. For example, instead of requiring more than '10' health points, it will require more than '10%' of maximum health.

### - full\_health:

full\_health: (true/false)

If this is true, it will require the target to have full health in order to continue to its sub-actions, otherwise it will fail.

## CheckInventory

The CheckInventory action is incredibly useful for checking for specific items in the player's inventory. It can check specific slots, certain item NBTs, and even for wands.

### - allowed\_enchantments:

allowed\_enchantments:

- enchantment1
- enchantment2

This will check the item found for specific enchantments applied to it. If any of the specific enchantments are found, it will be able to continue to its sub-actions.

### - blocked\_enchantments:

blocked\_enchantments:

- enchantment1
- enchantment2

This will check the item found for specific enchantments applied to it. If any of the specific enchantments are found, it will fail its sub-actions. It is the opposite of 'allowed\_enchantments'.

### - item:

item: (string)

This field specifies what item the check is looking for. It will continue to its sub actions if it finds the item specified in this section (and if it matches the other fields) otherwise it will fail.

### - material_only:

material_only: (true/false)

This field specifies whether the item needs to meet specific NBT requirements or not. If set to true, the spell will successfully check for any item disregarding its unique NBT. This is particularly useful for checking items with durability, as having this set to false/unset will fail if the item has lost any durability.

### - slot:

slot: (string)

This specifies which slot to check for the item. If unset, it will check the whole inventory, but if it is set to something like 'offhand' it will only check the target's offhand for the specified item.

## CheckLore

WIP

## CheckMana

The CheckMana action will check the health of the target and move on to the sub-actions depending on whether it succeeds the check. These actions may rely more on using 'invert: true' to achieve more flexibility than other actions.

### - require\_mana

require\_mana: (number)

The spell will check to see if the target has higher than the designated amount of mana, and continues to the sub-actions if it does.

### - require\_mana\_empty:

require\_mana\_empty: (true/false)

This will check if the target's mana is completely empty, and succeeds to its sub-actions if it is.

### - require\_mana\_not\_full:

require\_mana\_not\_full: (true/false)

This will check if the target's mana is lower than 100% full. It will fail its sub-actions if the target has full mana.

### - require\_mana\_percentage

require\_mana\_percentage: (number)

The spell will check to see if the target has higher than the designated amount of mana, and continues to the sub-actions if it does.

## CheckModifiers

WIP

## CheckPotionEffects

This powerful action can react to specific potion effects applied on the target. It seems to be unable to check potion levels, though.

### - required:

required:

- potioneffect1
- potioneffect2

This will check the target for specific potion effects. If any of the specific effects are found, it will succeed on to its sub-actions.

### - blocked:

blocked:

- potioneffect1
- potioneffect2

This will check the target for specific potion effects. If any of the specific effects are found, it will fail its sub-actions. It is the opposite of 'required'.

## CheckVelocity

This action checks for the target's movement, or 'velocity' and reacts to their speed.

### - max\_speed:

max\_speed: (number)

The maximum speed the target can be moving at. The spell will fail its sub-actions if the target's health is over this number.

### - min\_speed:

min\_speed: (number)

The minimum speed the target can be moving at. The spell will fail its sub-actions if the target's health is below this number.

## CheckTrigger

This action checks triggers from the target. It can check many different triggers and even sub categories of triggers. It's usually best to include with an Interval, Repeat, or While action so that the spell will check for a trigger during a duration.

### - trigger:

trigger: (string)

This specifies the trigger to check for. There is an extensive list of triggers, as follows:

- block (target blocks with a raised shield)
- consume (target consumes/eats something)
- damage (target is damaged by something)
- damage\_dealt (target damages something else)
- death (target dies or is killed)
- drop (target uses the drop item key)
- glide (target glides with an elytra)
- interact (target interacts with something)
- join (target joins the server/world)
- jump (target jumps)
- kill (target kills something)
- land (target lands on the ground)
- launch (target launches a projectile)
- left\_click (target uses left click)
- respawn (target respawns after death)
- right\_click (target uses right click)
- sneak (target sneaks or uses sneak key)
- spawn (target spawns or is generated)
- sprint (target starts to sprint)
- swap (target uses the swap items key)
- stop\_block (target stops blocking with shield)
- stop\_glide (target stops gliding with elytra)
- stop\_sneak (target stops sneaking)
- stop\_sprint (target stops sprinting)

### - max\_damage:

max\_damage: (string)

This specifies the maximum damage required by a 'damage' or 'damage\_dealt' class to trigger. Damage values higher than this will fail and not continue to sub-actions.

### - min\_damage:

min\_damage: (string)

This specifies the minimum damage required by a 'damage' or 'damage\_dealt' class to trigger. Damage values lower than this will fail and not continue to sub-actions.

### - damage\_type:

damage\_type: (string)

This specifies the type of damage required by a 'damage' or 'damage\_dealt' class to trigger. Damage types other than this will fail and not continue to sub-actions.

### - max\_bowpull:

max\_bowpull: (number)

This specifies the maximum pull on a bow for this class to trigger. Pulling a bow to values higher than this will fail and not continue to sub-actions.

### - min\_bowpull:

min\_bowpull: (number)

This specifies the minimum pull on a bow for this class to trigger. Pulling a bow to values lower than this will fail and not continue to sub-actions.

### - interval:

interval: (number)

This specifies the time between the 'interval' triggers. This amount of time must pass between triggering its sub-actions.

## CheckRequirements

This is probably the most versatile and useful 'check' action in magic. Its entire catalogue of uses is not fully documented yet due to how extensive they are. The format is somewhat different to the others, following either:

- class: CheckRequirements

requirement:

(string):

Or

- class: CheckRequirements

requirements:

- (string):

- (string):

### - light:

requirement:

light:

min: (number)

max: (number)

This specifies the ambient light level required to proceed. You can set either a 'min' light level, a 'max' light level, or both for a range in between. Values of light outside this range will fail to proceed to the sub-actions. Light levels range from 0 to 15, aka low to high.

### - time:

requirement:

time:

min: (number)

max: (number)

This specifies the game time (in ticks) required to proceed. You can set either a 'min' time, a 'max' time, or both for a range in between. Values of light outside this range will fail to proceed to the sub-actions. Minecraft day/time cycle starts at 0 and ends at 24000. 0 and 24000 are equivalent to 6am. 6000 is equivalent to 12pm, 12000 is equivalent to 6pm, and 18000 is equivalent to 12am.

### - attributes:

requirements:

- attributes:

- attribute: (string)

min: (number)

max: (number)

value: (number)

This specifies the attribute value or range required to succeed its check. If you define it in 'value' it must be that exact number. Otherwise you can use min/max or both to define a range of accepted values to succeed.

### - weather:

requirement:

weather: (string)

This specifies the weather required to proceed. You can set either it to 'clear' or 'thunder' or 'storm'. Clear only works in clear skies, Thunder only works during lightning/thunder, and Storm works during both rain or thunder. To check for rain specifically, you may want to do a check succeeding for 'Storm' and a check failing for 'Thunder'.

### - class:

requirements:

- class:

- (string)

This specifies a class that the player must have unlocked in order for the spell to succeed. You can define multiple classes as multiple bullet points. If the player fails to have the class defined, it will fail to continue to its sub-actions.

### - class\_properties:

WIP

### - wand\_properties:

WIP

### - wands:

WIP

### - wand:

WIP

### - wand\_tags:

WIP

### - holding\_wand:

WIP

### - path:

WIP

### - path\_exact:

WIP

### - path\_end:

WIP

### - permission:

WIP