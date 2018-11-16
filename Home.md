# Sprinto! 

Write with your friends! Run a sprint and compete with your writing group! Focus on your writing, share word counts, write the most you can!

# Setting up Sprinto (Server owners/managers)

**Steps:**

1. [Invite Sprinto](https://discordapp.com/oauth2/authorize?client_id=421646775749967872&scope=bot&permissions=0) — Bring Sprinto to your Discord server, or pass this link to the server owner or someone who has permission to add bots. _Alternative links: [The **Join** button on Sprinto's DiscordBots page](https://discordbots.org/bot/421646775749967872); or use Sprinto's `_invite`_ command.

2. That's it. You're ready to Sprint!

**But what else can I do as a server admin?**

3. Create a dedicated sprint room. Sprinto usage can quickly overwhelm any chat room, so almost all servers create a dedicated sprint channel with a name like `#writing-sprints`, `#sprints-and-excerpts` or something thematically appropriate for their server like `#word_sprint_dojo`. Sprinto often fails to see any usage when he has to share a general `#bots` channel. Some servers even have two sprint channels, one for short sprints (perhaps 5 or 10 minutes) and one for longer sprinters (up to an hour). Sprints started in different channels run independently.

4. But what about permissions? Sprinto [currently] needs no more than the default permissions, to "Read Messages", "Send Messages" and "Read Message History" (the last one is optional but recommended, see [footnote]). If you're worried about users starting sprints outside of the sprint rooms, you can remove Sprinto's "Send Messages" permission in rooms you don't want Sprinto to respond in, or remove his "Read Messages" permission in channels you don't want Sprinto seen in. You can also give him a special Discord role to place him higher in the members list to help user can find the Sprint bot.

5. Changing the prefix? Sprinto responds to commands starting with an underscore (`_`) or a mention (`@sprinto`). If you need this changed for your server, please ask on Sprinto's support discord server (Sprinto Planet), but using the default is recommended. Use `@sprinto prefix` to check this setting.

# All you need to run a Sprint

`#todo`

[footnote: more detail than you need to know: Under very special circumstances Sprinto may find "Read Message History" helpful, but feel free to turn it off if you're paranoid about bots. Sprinto will sometimes clean up its response after the user deletes their error-triggering command. Sprinto may sometimes need "Read Message History" permission to find its response to delete it. It probably shouldn't need this permission to do that, but it does due to how the Discord.Net API is structured. Sprinto will operate just fine without this permission though.]