## BOT1 (Virtual Pet & Utility Suite)
A feature-rich Discord pet and utility bot built with Python and discord.py, natively optimized for 24/7 operation inside Termux on Android devices.

## ✨ Key Features

- **🍖 Advanced Virtual Pet Engine:** The bot lives right in your server! It experiences continuous hunger decay and takes physical health damage if left starving.
- **👻 Ghost State & Emergency Wall:** If health or hunger drops to zero, the bot transitions into a Ghost state. Its nickname changes, its presence alters, and it activates an emergency command wall that blocks all functionality except for a spiritual revival.
- **⭐ Automated XP Tracking:** Active chatters earn 5 XP per message. Features integrated mathematical calculations to handle level-ups seamlessly with real-time level confirmations directly back to the channel.
- **📈 Rich Embed Formatting For XP Profile & Level Status Boards:** The XP profile and level status boards render cleanly in Discord embeds with gold/purple accents, ranking numbers (`#1`, `#2`, `#3`).
- **📊 Thread-Safe Persistent Database:** Built with asynchronous `aiosqlite` schema layers to securely handle server actions without causing database locks or halting runtime functions.
- **💬 Intelligent Social Filtration:** Automatically responds to greetings like "Hi" and "Bye" for human members, blocks recursive bot-to-bot greeting loops, and auto-purges rapid-fire user message duplication.
- **🛠️ Dynamic Prefix Environment Configuration:** Programmed to automatically pick up configuration traits from your environment `.env` file. Supports cross-case functionality seamlessly for lowercase/uppercase parsing matching standard styles natively.
- **🔄 Fault-Tolerant Auto-Restart Loop:** Accompanied by a dedicated bash shell supervisor to auto-heal runtime loops or perform rapid core restarts upon administrative command calls.

---


## 🎮 Command Index
All commands naturally adhere to your specified context variables configured inside the .env container file (e.g. !command).

Command         →        Description

---
`help`           →       Renders a clean menu detailing active systems, variables, and categories.

---
`revive`         →       Restores life structures if the pet enters a ghost state.

---
`status`         →       Checks structural parameters including health and hunger metrics.

---
`feed [food]`    →       Satisfies hunger metrics and incrementally restores health metrics.

---
`level`          →       Displays users' current Level, total XP, and remaining XP needed for the next level. You can also mention someone (e.g., !level @User) to check their stats!

---
`sls`/`serverlevelstats`     →       Displays the top 10 highest-level users _only_ in the server where the command is typed.

---
`gls`/`globallevelstats` → Displays the top 10 highest-level users across _all_ servers the bot resides in.

---
`uptime`         →       Tracks processing metrics down to hours/minutes/seconds.

---
`ping`           →       Pulls latency intervals from the API gateway engine.

---
`purge [amount]` →       Cleans channel backlogs instantly up to a 50-message cap.

---
`battery`        →       Interfaces with `/usr/bin/termux-battery-status` for local host info.

---
`restart`        →       Safely cuts thread connections and flags the shell script to reboot.

---
`stop`           →       Safely drops active connection points and completely shuts down loops.

---


## 📝 Roadmap & Completed Tasks
- [x] Integrate safe background thread management via asynchronous tasks.
- [x] Prevent bot-to-bot conversational loops and user spam strings.
- [x] Inject low-level architecture modules to evaluate Termux system properties.
- [x] Construct dynamic table queries using a thread-safe persistent SQL database layout.
- [x] Build out specialized state transitions handling structural damage and fatal pet death cycles.
- [x] Build an Emergency Ghost isolation shield blocking standard interactive command runs.
- [x] Program spiritual retrieval mechanics (`revive`) updating active roles and nicknames on-the-fly.
- [x] Implement mathematical XP progression tracking and persistent text rank mechanics.
- [ ] Implement integrated inventory items and an analytical economy structure.
- [x] Implement `Level`, `ServerLevelstats` (`sls`/`Sls`), `GlobalLevelstats` (`gls`/`Gls`)
- [x] Add issues while Overfeeding (such as vomiting, acidity, fatigue, radiations, slow behaviour, sleepy, inactive even though online, anxiety, abnormal behaviour)
- [ ] Add cures for overfeeding and the radioactivities
- [ ] Add channel configurable command so the bot doesn't send its death scenes on discord's welcoming messages place of a discord server
- [ ] Add the invitation url of this bot which is hosted by its developer
- [ ] Add poop, 💩 etc unhygine things for humans so if someone feed these to the bot, the humans doesn't feel bad
- [ ] Add option so server admins can set the bot's all functions to work isolated or sync with globally
