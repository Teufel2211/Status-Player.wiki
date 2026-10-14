# Commands

Press `T` to open chat, then type the command. Words in `<angle brackets>` are yours to choose.

## Everyone

| Command | What it does |
|---|---|
| `/status <text>` | Set your status, e.g. `/status Building a castle` |
| `/status <text> <color>` | Same, with color: `/status AFK red` (or `#ffaa00`) |
| `/status` | Opens your personal menu (no typing needed) |
| `/status clear` | Remove your status |
| `/status list` | Shows who is online and their statuses |
| `/status gui` | Admin menu with all player heads (needs permission) |
| `/color <name>` | Change your status color, e.g. `/color blue` |
| `/status timed <minutes> <text>` | Status that deletes itself, e.g. `/status timed 30 Eating` |
| `/status preset <name>` | Use a saved preset |
| `/status preset save <name> <text>` | Save your own preset |
| `/status preset list` | Show all presets |
| `/status history` | Your last statuses – click one to reuse it |
| `/status random <text>` | Same status in a random color each time |
| `/status world <text>` | Different status in the world you are in |
| `/settings brackets <off\|square\|angle>` | Brackets around your status: none, `[ ]` or `< >` |
| `/settings position <before\|after>` | Status before or after your name |
| `/settings words <number>` | How many words of your status are shown |
| `/settings font <name>` | Font style of your status |
| `/status avatar <name\|url\|off>` | Your picture on the dashboard (a player name, an image link, or `off`) |
| `/block <player>` / `/unblock <player>` | Hide a player's status from yourself |
| `/code` | Shows a login code for the dashboard |
| `/modinfo` | Info about the installed mod version |
| `/status version` | Same, with build details |

## Server owners and admins

| Command | What it does |
|---|---|
| `/status admin set <player> <text>` | Set another player's status |
| `/status admin clear <player>` | Clear another player's status |
| `/status admin color <player> <color>` | Set another player's color |
| `/status admin mute <player> <minutes>` | Mute a player's status (max 24h) |
| `/status admin unmute <player>` | Unmute again |
| `/status badge <player> <text>` | Give a player a badge |
| `/status badge <player>` | Show a player's badge |
| `/status badge clear <player>` | Remove a badge |
| `/status feature list` | Show which features are on/off |
| `/status feature <name> <on\|off>` | Switch a feature, e.g. `/status feature mute off` |
| `/status config show` | Show the current settings |
| `/status config reload` | Reload settings from file |
| `/status audit` | Who changed what (last admin actions) |
| `/status sidebar` / `/status topbar` | Extra status displays on/off |
| `/status apikey` | Dashboard key management |
| `/status transfer` | Move player data to another server |
| `/status sync` | Dashboard sync controls |
| `/status setup-secret` | Rotate the dashboard secret without touching files |

Admin commands need operator rights (or the permission set in the config).
