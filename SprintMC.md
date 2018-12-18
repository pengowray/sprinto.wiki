Commands available to Sprint MCs (including guild administrators). A Sprint MC is anyone with a role named "Sprint MC". Sprinto doesn't manage this role directly, so an admin will have to create it if you'd like Sprint MCs on your server.

| Command | Description |
| --- | --- |
| `_cancel please` | Force a running sprint to end, even if it contains other sprinters. |
| `_sprint please` | Begin a sprint which cannot be cancelled except by a Sprint MC |
| `_nudge please` | Move the sprint on to the next stage immediately, typically only used for testing or debugging purposes. |

Commands available to guild administrators and members with "Manage Roles" or "Manage Server" permissions:

| Command | Description |
| --- | --- |
| `_create_active_role` | Create a role named `@Active Sprinters`. The role is created as _mentionable_, and _hoisted_ under Sprinto's highest role, with no permissions and no color. If can't be created, explains why. See [[ActiveSprinter]] for more. |
| `_repair_active_role` | Sets the `@Active Sprinters` role to be hoisted, mentionable and its position to be under Sprinto's highest role. |
