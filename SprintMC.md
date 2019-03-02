Commands available to Sprint MCs (including guild administrators). A Sprint MC is anyone with a role named "Sprint MC". Sprinto doesn't manage this role directly, so an admin will have to create it if you'd like Sprint MCs on your server.

More SprintMC commands may be added in future.

| Command | Description |
| --- | --- |
| `_cancel please` | Forces a running sprint to end, regardless of how many sprinters have joined. |
| `_sprint lock` | Begins a sprint which cannot be cancelled except by a Sprint MC. See [[Sprint]] for the other parameters you can add to a `_sprint` |
| `_nudge please` | Moves the sprint on to the next stage immediately, typically only used for testing or debugging purposes. |
| `_forgetuser <user>` | Stops a user getting pinged at the start of sprints, like if they had typed `_forgetme` themself. Replace `<user>` with the name of a Discord user. |
| `_pinguser <user> <number>` | Turn pings on for a user, like if they typed `_pingme`. Replace `<number>` with the number of sprints. Default is 3. For "never" use 0. (There is no `_always <user>` as yet, but you can use a large number) |

See also: [[ActiveSprinter]]
