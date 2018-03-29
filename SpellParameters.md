# Spell Properties

There are some base properties of a spell that can't be changed by cast parameters or wand overrides. These properties go at the base level of a spell's configuration, alongside "actions", "effects" and "parameters".

The following list is out of date and incomplete. Please check out the [Reference Manual](http://mine.elmakers.com/reference/#spells) instead!

## Legend

* material : Taken from the Bukkit Material enum. Cast-insensitive.
See: https://raw.githubusercontent.com/Bukkit/Bukkit/master/src/main/java/org/bukkit/Material.java
* materials : A name of a material list from materials.yml (or materials.defaults.yml)
* target type : One of "block", "self", "other" or "any" - who is valid for targeting. Some spells only work with blocks or entities, 
but most should try to do something reasonable for either target type.
See https://github.com/elBukkit/MagicPlugin/blob/master/MagicAPI/src/main/java/com/elmakers/mine/bukkit/api/spell/TargetType.java
* entity type : Taken from Bukkit's EntityType enum
See https://raw.githubusercontent.com/Bukkit/Bukkit/master/src/main/java/org/bukkit/entity/EntityType.java
* block coords : Can use "~" for relative coords, e.g. "px ~-10 py ~0 pz ~0". There is always a corresponding "world", e.g. "pworld"
* vector : Values from 0 - 1, Can use "~" for relative coords, e.g. "pdx ~0 pdy ~0.7 pdz ~0"

| Name             | Values         | Description
|------------------|----------------|-----------------
| enabled          | true/false     | If set to false, this spell will not be loaded at all
| icon             | Item Type      | The appearance of the spell in 1.7, or without custom icons enabled
| icon_url         | Skin URL       | The custom icon for this spell
| category         | string         | A key that maps to a specific category. Used for grouping spells in a list, and wand organization
| costs            | Casting Cost   | The mana, xp or item costs for this spell
| actions          | [Actions](Actions)        | Defines the behavior of this spell (for ActionSpell)
| effects          | [Effects](EffectParameters)        | The visual and audio effects associated with this spell
| pvp_restricted   | true/false     | Whether or not a allow this spell in no-pvp areas
| hidden           | true/false     | Hide spell from tab-completion and other lists

## Extended properties

| Name             | Values         | Description
|------------------|----------------|-----------------
| active_costs     | Casting Cost   | The cost drain per second (Activated spells only)
| name             | string         | A readable name for this spell- mainly for easy customized spells, builtins use messages.yml
| description      | string         | A readable description for this spell- mainly for easy customized spells, builtins use messages.yml

# Common Parameters

| Name                | Values       | Description
|---------------------|--------------|-----------------
| class               | Class name     | The class name for this spell. May be a builtin, or a fully-qualified classname for an external Spell. Defaults to ActionSpell.
| fizzle_chance       | 0.0 - 1.0    | Percent chance a spell will fizzle
| backfire_chance     | 0.0 - 1.0    | Percent chance a spell will backfire

## Extended Common Parameters

| Name                | Values       | Description
|---------------------|--------------|-----------------
| prevent_passthrough | materials    | A list of materials that can't be passed through

# Block Changing Parameters

| Name               | Values       | Description
|--------------------|--------------|-----------------
| brush              | material     | The material to use, overriding the player or wand brush
| indestructible     | materials    | Which materials a spell will not ever modify
| destructible       | materials    | Which materials a spell will modify if check_destructible is true (the default)
| check_destructible | true/false   | Whether or not to check the "destructible" list when modifying blocks

## Extended Block Changing Parameters

| Name             | Shorthand | Values         | Description
|------------------|-----------|----------------|-----------------
| bypass_undo      | true/false| Use to bypass the undo queue, useful for command blocks that use /cast and not /castp (and won't ever undo)
| mm               |           | material       | The "modification" material, generally used with "erase" in a schematic, clone or replicate spell.
| omx, omy, omz    |           | vector         | The offset from the target location to use for material sampling (e.g. clone, schematic)

# Permissions Parameters

| Name         | Values   | Description
|--------------|----------|-----------------
| bypass_build        | true/false   | Bypass build restrictions (e.g. WorldGuard / Factions permissions)
| bypass_pvp          | true/false   | Bypass PVP restrictions (e.g. WorldGuard permissions)

# Targeting Parameters

These are used for an initial targeting pass by the spell- hitting entities, blocks or both. This will happen immediately on cast.

For [CustomProjectile](CustomProjectile)-based spells, it is still good to perform initial targeting, this will make the projectile move towards the location the player is currently looking at, like an FPS would do. 

| Name                | Values       | Description
|---------------------|--------------|-----------------
| range               | # blocks     | How far away the spell may target
| target              | target type  | How this spell's targeting will work (none, block, self, other, any)
| transparent         | materials    | Which materials a spell considers transparent and can target through
| target_type         | entity type  | The type of entity to target (Player, LivingEntity)
| allow_max_range     | true/false   | Whether or not a spell will cast without a target


## Extended Targeting Parameters

| Name                | Values       | Description
|---------------------|--------------|-----------------
| target_npc          | true/false   | Whether or not to target NPCs
| px, py, pz, pworld  | block coords | Override the source (Player) location for this spell cast
| pdx, pdy, pdz       | vector       | Directional vector override for player source
| tx, ty, tz, tworld  | block coords | Target location override - relative positions will be from player location
| otx, oty, otz       | vector       | Offset for target location, relative to targeted block
| t2x, t2y, t2z       | block coords | Initial (first-click) target, relative positions will be from player location

# Timing Parameters

These are spells that are activated, and generally drain mana or are
deactivated after a certain time.

| Name         | Values       | Description
|--------------|--------------|-----------------
| undo         | milliseconds | How long to wait before auto-undo'ing spell block effects
| duration     | milliseconds | How long before the spell deactivates, only applies to certain actions
| cooldown     | milliseconds | How long to wait between casts