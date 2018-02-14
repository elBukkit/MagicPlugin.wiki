The AllEntities is a compound targeting action which perform other actions on all entities either in the source's world or all worlds.

# Spell Parameters

| Name                 | Values        | Description
|----------------------|---------------|-----------------
| target_all_worlds    | true/false    | If true, entities will be targeted in any world. If false, entities will be targeted in the source's world.

## Examples

### Forces all mobs to grow up
```
nobabies:
  icon: egg
  actions:
    cast:
      - class: AllEntities
        actions:
          - class: GrowEntity
  parameters:
    target: self
    target_type: Ageable
    target_all_worlds: true
    cooldown: 8000
  costs:
    mana: 20
```