# MythicMobs Integration

[![EffectLib Video](http://img.youtube.com/vi/28P-aWT0yJE/0.jpg)](http://www.youtube.com/watch?v=28P-aWT0yJE)

You can use the "cmd" Skill in MythicsMobs to have mobs cast spells.
This is Work-In-Progess, but you can [see the configs I'm using
here](https://raw.githubusercontent.com/elBukkit/MagicPlugin/master/Magic/src/main/resources/examples/MythicMobs/Skills/MagicSkills.yml)
if you like. A basic example would be:

```
Lightning: 
  Cooldown: 10 
  Skills: 
  - cmd 'castp $world,$boss_x,$boss_z,$mobuuid lightning' >0 1
```

This will have the mob cast Lighting. The spell will be cast in whatever
direction the mob is facing, as if the mob cast it. You can modify this
behavior if you want by providing a direct target location and/or source
location:

```
Lightning: 
  Cooldown: 10 
  Skills: 
  - cmd 'castp $world,\$boss_x,\$boss_z,$mobuuid lightning pworld $world px
$boss_x py $boss_y pz $boss_z tx $player_x ty $player_y tz
$player_z' \>0 1
```

The special "$world,$boss_x,$boss_z,$mobuuid" in place of a player
name tells magic to create a Mage for the mob's entity. This will make
the mob function just like a Player casting spells. This means you can
use Counterspell on it (it has an undo queue), you can cast Curse on it
to prevent it from casting spells for a while. Its spell casts will show
up on dynmap uniquely.

![MythicMobs+Magic+Dynmap](https://lh6.googleusercontent.com/-VOVyaEvQHco/U21lzWwRD6I/AAAAAAAAAWk/GzdrQUaV5d8/w632-h464-no/Screen+Shot+2014-05-09+at+4.32.49+PM.png)

Automata will also react to them as if they were players, so Hunters
will hunt them. Magical MythicMobs can add a lot of depth to your
server, and provide a scaleable way to add "boss mobs" and other
challenges for your powerful Mages.