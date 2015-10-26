The Command actions runs a single command, either as the player or the console.

# Spell Parameters

| Name              | Values         | Description
|-------------------|----------------|-----------------
| command           | string         | The command to run- e.g. "spawn"
| console           | true/false     | If set to true, will run the command as console
| op                | true/false     | If set to true, will temp-op the player- use with caution!

# Command Variables

Certain strings in a command will be replaced, somewhat following vanilla-style mechanics.

| Variable                   | Description
|----------------------------|----------------
| @spell                     | The name of the spell being cast
| @p                         | The in-game name of the player casting the spell
| @pd                        | The display name of the player casting the spell
| @t                         | The in-game name of the player being targeted
| @td                        | The display name of the player being targeted
| @px, @py, @pz, @pworld     | The location of the player casting the spell
| @tx, @ty, @tz, @tworld     | The location of the target

## Extended Command Variables


| Variable                   | Description
|----------------------------|----------------
| @uuid                      | The UUID of the casting player
| @tuuid                     | The UUID of the target
| @tn                        | The in-game name of the player being targeted
| @pn                        | The in-game name of the player casting the spell