# Skript Integration

[Skript](https://github.com/bensku/Skript) is a plugin that provides natural language scripting for Bukkit servers.

Magic provides events and effects that can be used in Skripts.

## Cast Event

The cast event is triggered when a player or mob casts a spell. Examples:
```
on cast:
  send "You cast a spell" to caster
  damage targets by 20 hearts

on cast spell "missile":
  send "You throw a Magic Missile" to caster
```

## Cast Effect

The cast effect can be used to force a player to cast a spell, or to cast a spell via the console. Examples:
```
on place of sand:
  make player cast the spell "missile"

on death:
  cast "day"
```