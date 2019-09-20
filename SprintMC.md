Commands available to Sprint MCs. 

Sprinto considers anyone who has a role named "Sprint MC" to be a Sprint MC. The guild owner and administrators automatically have _Sprint MC_ powers even without having the Sprint MC role.

| Command | Description |
| --- | --- |
| `_cancel please` | Forces a running sprint to end, regardless of how many sprinters have joined. |
| `_sprint lock` | Begins a sprint which cannot be cancelled except by a Sprint MC. See [[Sprint]] for the other parameters you can add to a `_sprint` |
| `_sprint please` | SprintMCs who add "please" to a sprint command can set it to run for longer, or have increased "ready" time before it starts. |
| `_nudge please` | Moves the sprint on to the next stage immediately, typically only used for testing or debugging purposes. |
| `_forgetuser <user>` | Stops a user getting pinged at the start of sprints, like if they had typed `_forgetme` themself. Replace `<user>` with the name of a Discord user. |
| `_pinguser <user> <number>` | Turn pings on for a user, like if they typed `_pingme`. Replace `<number>` with the number of sprints. Default is 3. For "never" use 0. (There is no `_always <user>` as yet, but you can use a large number) |

## Sprinting channel whitelist (Sprinto Setup)

| Command | Description |
| --- | --- |
| `_set_sprinting_channel_here` | Whitelist a channel to allow sprints to be run in it. Multiple channels can be selected by typing this in multiple channels. |
| `_unset_sprinting_channel_here`| Remove a channel from the whitelist. If none are left on the whitelist, sprinting is not restricted to any channel. |
|`_reset_sprinting_channels` | Clear and stop using a whitelist, not restricting sprints from being run anywhere (resetting to the default state) |

Note: Sprinto does not have a concept of a secret sprint channel.

## Always ping a role

| Command | Description |
| --- | --- |
| `_always_ping_role` [role] | Add a role to the "always ping" list for the current channel. This role will be pinged when a new sprint starts. |
| `_never_ping_role` [role] | Remove a role from the "always ping" list. |
| `_clear_ping_roles` | Remove all roles from the "always ping" list. |

## Notes

* "Please" is required for many Sprint MC commands. It's also used with some commands without needing Sprint MC power, for example to set your word count to a negative number.
* Instead of "please" you can also use "pls", "thanks" or "merci"
* More SprintMC commands may be added in future.

## Sprint MC role set up

Sprint MCs are optional, and not required to run a sprint. 

If you don't have this role set up on your server yet, you'll have to create it the usual way through Discord. Sprinto doesn't create the role automatically. The role may be named any of the following, with any capitalization: "SprintMC", "SprintMCs", "Sprint MC", "Sprint MCs". 

Note the guild owner and administrators automatically have Sprint MC powers.

## See also
* [[ActiveSprinter]] (another role used by Sprinto)
