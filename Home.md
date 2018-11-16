# Sprinto! 

Write with your friends! Run a sprint and compete with your writing group! Focus on your writing, share word counts, write the most you can!

## Popular and fun ways to start a sprint:

| Command | Longer alternative | Description |
| --- | --- |  --- |
| `_sprint` | `_sprint for 15 in 1` | Start a sprint for the default duration (15 minutes, starting in 1 minute) |
| `_sprint 10` | `_sprint for 10` | Start a 10 minute sprint (can change it to up to 60 minutes) |
| `_sprint in 5` | `_sprint for 15 in 5` | Start a sprint in 5 minutes time. |
| `_sprint 20 5` | `_sprint for 20 in 5` | |
| `_sprint at :15 ` | `_sprint for 15 at :15` | It's easier for sprinters to keep track if the start and end times line up with clock time. The `:` is optional. |
| `_sprint iab` | `_sprint for 15 mins in a bit` | Sprinto will find the best 'round numbered' time to start the sprint in the next 3 to 8 minutes. |
| `_sprint quick` | `_sprint for 5 in 30 endtime 90s` | Start a 5 minute sprint in 30 seconds, with reduced time to give your final word count. |
| `_sprint hel` | `_sprint for however long in 1 min` | Sprinto spins the wheel and gives you a Sprint usually between 10 and 25 minutes, with a tiny chance of being around 5 or 40 minutes. You can also combine this, e.g. `_sprint hel iab` |
| `_sprint marathon` | `_sprint for 55 next 5 grace 15 endtime 5` | Sprint a marathon (start in 15 to 20 minutes; for 55 minutes; 5 minutes for your final word count) |

`TODO: more advanced options`

## Oops?

| Command | Description |
| --- | --- |
| `_cancel` | If Sprinto didn't understand your `_sprint` command you can cancel it and start over. Note that if others join, they may have to `_cancel` too. |

## Join a sprint
Join once a sprint is started. You must join your own sprint too. [FAQ: Why? So those new to the sprint can see how to and follow your lead.]

| Command | Description |
| --- | --- |
| `_join` | Join the active sprint (with no starting words) |
| `_join 10000` | Join with a starting word count of 10,000 words (This is the word count of the document you're working on) |

## Some different ways to declare your word count
| Command | Description |
| --- | --- |
| `_wc 10150` | At the end of the sprint, declare your word count is now up to 10,150. |
| `_wc 10150 final` | Give your final word count early. If you update your word count during the sprint, making it `final` will stop Sprinto waiting for you to give your final word count once time is up. You can still update it again if you get a chance. |
| `_wc 0 new` | Declare you've written no new words (This works regardless of how many starting words you joined with) |
| `_wc 150 new` | If you know how many _new_ words you've written, but perhaps changed documents or lost track of your starting word count, you can enter your word count with `new`. |
| `_wc 110 new final` | You can combine `new` and `final`. (This command roughly means "110 new words, and don't ask me again") |