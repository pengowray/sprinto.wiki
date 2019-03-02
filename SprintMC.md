Commands available to Sprint MCs (including guild administrators). A Sprint MC is anyone with a role named "Sprint MC". Sprinto doesn't manage this role directly, so an admin will have to create it if you'd like Sprint MCs on your server.

More SprintMC commands may be added in future.

| Command | Description |
| --- | --- |
| `_cancel please` | Force a running sprint to end, even if it contains other sprinters. |
| `_sprint lock` | Begin a sprint which cannot be cancelled except by a Sprint MC. See [[Sprint]] for the other parameters you can add to a `_sprint` |
| `_nudge please` | Move the sprint on to the next stage immediately, typically only used for testing or debugging purposes. |
| `_forgetuser <user>` | Stop a user from being pinged at the start of sprints, like if they typed `_forgetme` |
| `_pinguser <user> <number>` | Turn pings on for a user, like if they typed `_pingme`. `<number>` is the number of sprints. Default is 3. For "never" use 0. (There is no `_always <user>`as yet, but you can just use a high number) |

See also: [[ActiveSprinter]]
