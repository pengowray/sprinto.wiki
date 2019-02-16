**Sorry. The ActiveSprinter role is a little bugged and periodically sprinters will stop being added or removed from the role. I've spent some time debugging this but it's still not 100%.**

***


These commands are available to guild administrators and members with "Manage Roles" or "Manage Server" permissions:

| Command | Description |
| --- | --- |
| `_create_active_role` | Create a role named `@Active Sprinters` for Sprinto to use on your server. The role is created as _mentionable_, _hoisted_ under Sprinto's highest role, and with no permissions nor color. If can't be created, it will tell you why.
| `_repair_active_role` | Sets the `@Active Sprinters` role to be hoisted, mentionable and its position to be under Sprinto's highest role. |
| `_refresh_active_role` | (Can be used by anyone) Moves people in and out of the `@Active Sprinter` role, in case some people are stuck in the wrong place. (In theory, shouldn't ever be needed) |

Admins can use `_create_active_role` to set up an `@Active Sprinter` role. Once it's created, anyone who joins a sprint will now get automatically added to the `@Active Sprinter` role during the sprint. You can use this to make sprinters visible on the members list, which also gives a hint to people on your server that a sprint is happening.

At the end of the Sprint everyone is removed from the role. 

Also works with multiple sprint rooms.

If you no longer wish to use this feature, just delete the `@Active Sprinter` role.

`_create_active_role` will give help if there's problems with the role's set up or Sprinto's permissions.

## Customizing

Under **Server Settings > Roles** you can customize the Active Sprinter role.

1. (optionally) Change the color — if you want sprinters to have a different color when sprinting, feel free to change the color of the role.

2. (optionally) Rename the role (a little) — Sprinto will still find the role if it's named slightly differently: You can remove the space, change the capitalization or add a plural ending or anything else to the end. For example, the following are all valid names for the role: `@ActiveSprinter`, `@ActiveSprinters`, `@Active Sprinter`, `@Active Sprinters`, `@active sprinters rock`. Let me know if you feel you need a different name. I haven't allowed it to be too customizable to avoid potential conflicts or security issues when combined with other bots.

3. (optionally) Change the position of "Active Sprinters" on the members list: Under **Server Settings > Roles**, drag Sprinto's role at the top (or as high as you're comfortable) and drag the Active Sprinter role just under it. This way everyone on your server will more easily see a sprint is running.

Notes: The command `_create_active_role` will already place the role as high as Sprinto is allowed. Bots cannot control roles that are higher than their own highest role, so if you want to move ActiveSprinter higher (to be more visible), drag one of Sprinto's roles to a higher position first and place ActiveSprinter just below that role. If Sprinto doesn't have any roles, then he probably doesn't have Manage Role permissions which he needs for this feature, so invite him to your server again (there's a link at the bottom of the page) or set up a role for him. Note you don't need to display Sprinto on the members list at the position of his highest role: you can turn off "heisting" from Sprinto's top role (uncheck "Display role members separately from online members"). After changing role positions around, you can use `_create_active_role` or `_refresh_active_role` to check everything is OK`. This all sounds needlessly complicated and I feel there should be a better way to explain it all but there it is.

4. (optionally) Note you can create a role from scratch named "Active Sprinters" and it will still be used by Sprinto, but using `_create_active_role` is recommended.

