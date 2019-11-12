# [2019-11-12] Notice: Sprinto is down! :( 

 - Sprinto has reached the server limit and can no longer connect to Discord

 - Never fear! For now you can add Sprinto's clone, Secret Sprinto! You can use him until the proper Sprinto comes back!

https://discordapp.com/oauth2/authorize?client_id=643661105536958483&scope=bot&permissions=268448000

 - For a proper fix, I need to implement sharding so Discord will allow him to connect again. I'm not sure how long that might take. It might be a while.

 - Separately but related, Sprinto is also reaching the capacity of the server he's running on, and splitting him over two servers will be a fairly major undertaking.

Very sorry! I should have seen it coming but I didn't realize Discord had a hard limit like this. Thanks everyone for your patience and support. Thanks especially to my patreon supporters! It takes a lot more effort to keep a glorified egg timer maintained and running than I could have ever anticipated

# Sprinto! 

Write with your friends! Run a sprint and compete with your writing group! Focus on your writing, share word counts, write the most you can! [[Setup]] is easy.

## Popular and fun ways to start a sprint

→ see also: _[[Sprint command explained|Sprint]]_ (with full list of sprint options and presets)

| Command | Longer alternative | Description |
| --- | --- |  --- |
| `_sprint` | `_sprint for 15 in 1` | Start a sprint for the default duration (15 minutes, starting in 1 minute) |
| `_sprint 10` | `_sprint for 10` | Start a 10 minute sprint (can change it to up to 60 minutes) |
| `_sprint in 5` | `_sprint for 15 in 5` | Start a sprint in 5 minutes time. |
| `_sprint 20 5` | `_sprint for 20 in 5` | |
| `_sprint :45 ` | `_sprint for 15 at :45` | It's easier for sprinters to keep track if the start and end times line up with clock time. |
| `_sprint iab` | `_sprint for 15 mins in a bit` | Sprinto will find a nice 'round numbered' time to start the sprint in the next 3 to 8 minutes. |
| `_sprint quick` | `_sprint for 5 in 30 endtime 90s` | Start a 5 minute sprint in 30 seconds, also with reduced time to give your final word count. |
| `_sprint hel` | `_sprint for however long in 1 min` | Sprinto spins the wheel and starts a Sprint usually between 10 and 25 minutes, with a tiny chance of being around 5 or 40 minutes. You can also combine this, e.g. `_sprint hel iab` |
| `_sprint marathon` | `_sprint for 60 in 10 to 15 endtime 10` | Sprint a marathon (start in 10 to 15 minutes; for 60 minutes; 10 minutes for your final word count) |

## Oops?

| Command | Description |
| --- | --- |
| `_cancel` | If Sprinto didn't understand your `_sprint` command you can cancel it and start over. Note that if others have joined your sprint, you might need them to `_cancel` too. |

## Join a sprint
Join once a sprint is started. 

| Command | Description |
| --- | --- |
| `_join` | Join the active sprint (with no starting words). Note: You must join your own sprint too. |
| `_join 10000` | Join with 10,000 words (This is the word count of the document you're working on) |
| `_join same` | Join with your last word count (e.g. from your previous sprint) |

## Some different ways to declare or update your word count
| Command | Description |
| --- | --- |
| `_wc 10150` | When time's up, declare the word count of your document is now 10,150. If you started with 0 words, your word count might look more like `_wc 150`. |
| `_wc -` | At the end of a sprint you may wish to simply leave your word count unchanged. Don't forget the dash `-` without it, Sprinto will just show your current word count. |
| `_wc 150 new` | If you know how many _new_ words you've written, but perhaps changed documents or lost track of your starting word count, you can just declare how many of your words are `new` (written during the sprint). Use `_wc 0 new` to reset your word count. |
| `_wc +50` or `_wc add 50` | Add another 50 new words to your count. Perhaps from your second manuscript. |
| `_wc 10150 final` | Give your final word count early, before the sprint is over. This way Sprinto won't wait for another `_wc` from you after time's up. |
| `_join 15000` | You can rejoin a sprint with a different number of starting words before giving your `wc`. Sometimes it's easier. |
| `_join just 200 final` | Late to the party? Forgot to join? Dive-bomb in just before the finish line with just your final tally and surprise everyone! You can't use this to join a sprint before it's fully underway. |
| Why are there so many commands? | The top one is all you need to use. The rest are just for your convenience. |

## More sprint-related commands

| Command | Description |
| --- | --- |
| `_wc` | By itself will show your current word count. |
| `_time` | How long is remaining? |
| `_leave` | Leave a sprint you have joined |
| `_cancel` | Cancel the active sprint |

## General commands

| Command | Description |
| --- | --- |
| `_help` | Show help in the channel. It's not as complete as the help on this wiki. |
| `_invite` | Generate a link to invite Sprinto to your own Discord server |
| `_feedback ...` | Give your your suggestions and improvement ideas. A copy will be posted anonymously on the Sprinto Planet support guild. ⟨discord.gg/jWBcCYQ⟩ Please join to see the dev's response |

## Fun / misc commands

→ _See also: [[More miscellaneous commands|MiscCommands]] (nothing very useful or exciting)_

| Command | Description |
| --- | --- |
| `_dare` | Get a writing dare (via [nanowrimo.org](https://nanowrimo.org/word_sprints)) |

## Pingme

→ _See: [[pingme]]_

* `_pingme` `_forgetme` `_always` `_never` `_pingstatus`

## Admin commands

→ _See: [[SprintMC]]_