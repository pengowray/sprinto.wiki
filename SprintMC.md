Commands available to Sprint MCs. Guild owners and administrators are automatically Sprint MCs. 

Sprinto considers anyone who has a role named "Sprint MC" to be a Sprint MC. If you don't have this role set up on your server yet, you'll have to create it the usual way through Discord, as Sprinto doesn't create it automatically.

More SprintMC commands may be added in future.

| Command | Description |
| --- | --- |
| `_cancel please` | Forces a running sprint to end, regardless of how many sprinters have joined. |
| `_sprint lock` | Begins a sprint which cannot be cancelled except by a Sprint MC. See [[Sprint]] for the other parameters you can add to a `_sprint` |
| `_nudge please` | Moves the sprint on to the next stage immediately, typically only used for testing or debugging purposes. |
| `_forgetuser <user>` | Stops a user getting pinged at the start of sprints, like if they had typed `_forgetme` themself. Replace `<user>` with the name of a Discord user. |
| `_pinguser <user> <number>` | Turn pings on for a user, like if they typed `_pingme`. Replace `<number>` with the number of sprints. Default is 3. For "never" use 0. (There is no `_always <user>` as yet, but you can use a large number) |

See also: [[ActiveSprinter]]
