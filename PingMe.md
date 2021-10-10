## Pingme

After a sprint, participants will be tagged (@mentioned) at the start future sprints. 

If you miss three sprints or say `_forgetme`, the pings will stop. 

Use `_pingme` to be mentioned when the next sprint starts even if you haven't sprinted recently (or to change your mind after `_forgetme` or `_never`). You can also choose to `_never` or `_always` receive pings at the start of sprints.

| Command | Description |
| --- | --- |
| `_forgetme` | Sprinto wont ping you at the start of sprints until after you join another one. |
| `_pingme` | Sprinto will ping you at the start of the next 3 sprints in this channel. |
| `_pingme 10` | Choose how many sprints to be pinged at the start of. (e.g. 1 or 10 or 100). This will become your default after finishing a sprint. `_pingme 3` is what you typically start with. |
| `_always` | Be included in the pings at the start of all future sprints in this channel, until you change the setting again. |
| `_never` | Never ping you at the start of the sprints, even after you've done one. |
| `_pingstatus` | Check your ping status |

* (TODO) guild or channel default number of pings
* (TODO) time-based, e.g. `_pingme for 15 hrs` or `_forgetme for 8 hrs` 

## Sprint MC only commands

| Command | Description |
| --- | --- |
| `_forgetuser 123456789` | Stops a user getting pinged at the start of sprints, as if they had typed `_forgetme` themselves. Replace `123456789` with the ID of the Discord user. If you can't see their user id, you might have to turn on "Developer Mode" in Discord settings, then "Copy ID" will appear when you right click the user. You can also use their user name (with no `@`), if they haven't left the server, but the ID is more reliable. |
| `_pinguser <user> <number>` | Turn pings on for a user, like if they typed `_pingme`. Replace `<number>` with the number of sprints. Default is 3. For "never" use 0. For always, use 1000. |
| `_always_ping_role <role>` | See: [SprintMC: Always ping a role at sprint start](SprintMC#always-ping-a-role-at-sprint-start) |

## Ping

| Command | Description |
| --- | --- |
| `_ping` | Check Sprinto's latency (nothing to do with sprints or mentions) |
