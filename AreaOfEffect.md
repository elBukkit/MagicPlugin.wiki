The AreaOfEffect is a compound targeting action which perform other actions on targets within a radius. 

# Spell Parameters

| Name                        | Values         | Description
|-----------------------------|----------------|-----------------
| radius                      | #              | The plane radius of the area of effect.
| y_radius                    | #              | The vertical radius of the area of effect.
| target_count                | #              | The maximum number of targets.
| target_source               | true/false     | If set to true, the source will be included in the area targets

## Examples

### Damage all entities within the area
```
aoe:
  icon: tnt
  category: combat
  actions:
    cast:
      - class: AreaOfEffect
        actions:
          - class: Damage
  effects:
    - class: EffectSingle
      location: origin
      use_wand_location: false
      effectlib:
        class: AnimatedBall
        particle: spell_mob
  parameters:
    target: self
    target_type: Damageable
    target_source: false
    radius: 5
    y_radius: 3
    damage: 4
    cooldown: 8000
  costs:
    mana: 20
```