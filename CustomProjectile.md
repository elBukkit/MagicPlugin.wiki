Simulates a projectile by moving and re-targeting.

# Parameters

| Name             | Values         | Description
|------------------|----------------|-----------------
| velocity         | Blocks/s       | How fast the projectile moves
| range            | #Blocks        | How far the projectile may fly before it expires
| lifetime         | milliseconds   | What long the projectile lives before it expires
| gravity          | Blocks/s/s     | The effect of gravity (about 0.05 is natural)
| interval         | milliseconds   | How often to step (retarget, perform FX)
| tick_size        | Blocks         | How frequently to play "tick" FX
| reorient         | true/false     | Set to true to track the player's facing angle while in-flight
| track_target     | true/false     | Set to true to track the location of the original target entity
| target_self_timeout | milliseconds   | How long to wait before the projectile may hit the casting player
| spread | amount | affects projectile accuracy. The lower this is, the more accurate the projectile. a spread of 0 will fire the projectile right where the player is aiming at.

# Reflect/Break Parameters
| Name             | Values         | Description
|------------------|----------------|-----------------
| reflective       | Materials      | What block types the projectile will reflect off of
| target_breakables  | #Blocks      | How many "breakable" blocks this projectile may break before expiring
| breakable_size  | #Blocks      | How many "breakable" blocks this projectile may break at a time
| bypass_backfire  | true/false     | Bypass reflection

# Available Effects

| Name             |  Description
|------------------|------------------
| hit              | Played at the final hit location (even if in air)
| projectile       | Played once at cast time, but attached to projectile location
| tick             | Played every "tick_size" blocks while in-flight
| reflect          | Played when the projectile reflects
| break            | Played when the projectile breaks a breakable block
| step             | Played when the projectile steps (full server tick, or "interval")
