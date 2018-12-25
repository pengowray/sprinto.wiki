# Sprint Command in detail

`_sprint <when> <duration> <other>`

You can include one `<duration>`, one `<when>`, one `<preset>`, and any number of `<other>` parameters. They can be in any order.

## Duration (how long?)

| Parameter | Example | How long will the sprint be? |
| --- | --- |--- |
| `<minutes>` | `_sprint 5` | 5 minutes |
| `for <minutes>` | `_sprint for 5` | 5 minutes |
| `hel` | `_sprint hel` | "however long" — Sprinto spins the wheel and starts a Sprint usually between 10 and 25 minutes, with a tiny chance of being around 5 or 40 minutes |
| `until :<MM>` | until :45 | From the start time until quarter-to (in almost all timezones) |

## When?

| Parameter | Example | When will the sprint start |
| --- |--- |--- |
| `in <minutes>` | `_sprint in 5` | In 5 minutes |
| `at :<MM>` | `_sprint at :30` |  At half past the hour (for almost all timezones) |
| `now` | `_sprint now` | Start immediately |
| `next <minute>` | `_sprint next 5` | When the big hand is pointing to a number |

also accepted: `soon` (in 2–3 minutes), `in a bit` (in 3–8 minutes), `later` (15–20 mins), `in a few` (3–5m), `in a few ticks` (30–60s)

## Presets

Convenient ways to start a sprint. 

| Preset | Meaning |
| --- | --- |
| (default) | `_sprint for 15m in 1m endtime 3m` (the default if no parameters are given) |
| `quick` | `_sprint for 5m in 30s endtime 90s` |
| `long` | `_sprint 30 grace 10 next 5` (sprint for 30m in 10 to 15 minutes) |
| `marathon` | `_sprint for 60 grace 10 next 5 endtime 5` (for 60 minutes; start in 10 to 15 minutes; 5 minutes for your final word count) |
<!-- | `just` | `_sprint now` | -->

You can override any part of a presets. For example, `_sprint quick 10` will `_sprint for 10 minutes in 30 seconds, endtime 90s`

## Other
| Keyword | Meaning |
| --- | --- |
| `quiet` or `quietly` | Don't ping anyone to announce the sprint. |
| `endtime <minutes>` | How long sprinters have to give their final word count (3 minutes by default) |
| `noff` | "no fast finish" — Always wait the full time for final word counts before showing the final results (instead of speeding it up if everyone's given their word counts). Defaults to 3 minutes. |
| `delay <minutes>` | Delay the opening of the sprint by this many minutes. I'm considering removing this feature if no one finds it useful (so let me know if you do). If your start time is too far into the future, part of the time will be converted into a delay. |

## `<Minutes>`

Anywhere you use `<Minutes>` you can also use seconds, e.g. `_sprint for 1000 seconds` or whatever you like really, e.g. `_sprint for .01 day` or `_sprint for 10:30`. Sprinto uses [TimeSpanParser](https://github.com/quole/TimeSpanParser), which was developed for Sprinto.