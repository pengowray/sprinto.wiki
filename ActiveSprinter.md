Admins can use `_create_active_role` to set up an `@Active Sprinter` role. Once it's created, anyone who joins a sprint will now get automatically added to the `@Active Sprinter` role during the sprint. You can use this to make sprinters visible on the members list, which also gives a hint to people on your server that a sprint is happening.

At the end of the Sprint everyone is removed from the role. 

Also works with multiple sprint rooms.

If you no longer wish to use this feature, just delete the `@Active Sprinter` role.

`_create_active_role` will give help if there's problems with the role.

## Customizing

Under **Server Settings > Roles** you can customize the Active Sprinter role.

1. Change the color — if you want sprinters to have a different color when sprinting, feel free to change the color of the role. 

2. Sprinto will still find the role if it's named slightly differently: You can remove the space, change the capitalization or add a plural ending or anything else to the end. For example, the following are all valid names for the role: `@ActiveSprinter`, `@ActiveSprinters`, `@Active Sprinter`, `@Active Sprinters`, `@active sprinters rock`. Let me know if you feel you need a different name. I haven't allowed it to be too customizable to avoid potential conflicts or security issues when combined with other bots.

3. Position: Put the Active Sprinter role up near the top so sprinters can be seen. The command `_create_active_role` will already place the role as high as Sprinto is allowed. Sprinto cannot control roles that are higher than his own, so if you want to move it higher, move Sprinto (or one of his roles) to a higher position too and place ActiveSprinter below that role. If Sprinto doesn't have a role, then he probably doesn't have Manage Role permissions and may need to be re-invited to your server (there's a link at the bottom of the page). Note you don't need to display Sprinto on the members list at the position of his highest role: you can turn off heisting from Sprinto's top role (uncheck "Display role members separately from online members"). After changing role positions around, you can use `_create_active_role` again to check everything is OK. This all sounds needlessly complicated and I feel there should be a better way to explain it all.

4. Making the role from scratch without `_create_active_role`. You can create it yourself if you like.