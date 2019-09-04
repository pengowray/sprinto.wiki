

# Miscellaneous commands

Less useful commands

| Command | Description |
| --- | --- |
| `@sprinto prefix` | Show Sprinto's prefix on your server. Defaults to `_` Currently can only be changed by request (Join the support server). |
| `_parse [time]` | Test Sprinto's time parser. e.g. `_parse 1 day 3,000,000 seconds` — see [TimeSpanParser](https://github.com/quole/TimeSpanParser) for more. |
| `_invite` | Create an invite link to take Sprinto to another server. Also gives a link to the support server. (Both links are in the footer of this wiki) |
| `_sprintmc` | Just tells you about the [[SprintMC]] role, and provides help to set it up. |
| `_refresh_active_role` | Moves people in and out of the `@Active Sprinter` role, in case some people are stuck in the wrong place. |

## Sprint-related

See [[Home]] for Sprinto's main commands.

| Command | Description |
| --- | --- |
| `_final` | Finalize your word count, so Sprinto won't wait for you to update it later (or will stop waiting if the sprint is over). Same as `_wc final` |
| `_final 1200` | Finalize your word count with 1200 total words. Same as `_wc 1200 final` |
| `_who` | Lists active sprinters in the channel. Sprinters who have voted to `_cancel` are marked with "❌" |
| `_starting 1000`| aka `_tare`. Change your starting word count without changing your current word count. I'm not sure why you'd want to do this. Typically instead of using this, you'd just `_join` again with a different starting word count, and then set your new `_wc`. |
| `_rejoin` | Rejoin a sprint you left with `_leave`, restoring your previous word count. |
| `_status` | Check your word count, time remaining and number of active sprinters. Will give your `_pingstatus` if no sprint is running |
| `_close` `_stop` `_end` | Each will tell you to use `_cancel` instead |
| `_wc_undo` / `_wc_redo` | undo or redo your last `_wc`, `_join` or other command which changed your word count or sprint status. |
<!-- | `_wc reset`| Same as `_wc 0 new` | -->