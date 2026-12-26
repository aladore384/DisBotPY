# DisBotPY

DisBotPY (Discord Bot Python) is a Discord bot written in Python, for your community.

It handles moderation (timeouts, kicks and bans, join logs, and a honeypot channel that bans whoever posts in it) and messages (sending and editing its own, and clearing anyone's).

It can give roles on join, by activity\*, or when members react to a message.

\*Activity is tracked with a score: members earn points by posting and lose some every day, which moves them between a passive and an active role.

It comes with fun commands: avatar, duel, love and rate.

Members can also be verified with a code sent by email, if you set it up.

It isn't a ready-made bot you can invite: you host it yourself (on your own computer or server, running while the bot is online) and use your own bot application and token from the Discord Developer Portal. The bot then has your app's name and avatar.

## Setup

1. **Python 3.10 or later**, then install the libraries:

   ```
   pip install discord.py aiohttp Pillow
   ```

2. **Create the bot** in the [Discord Developer Portal](https://discord.com/developers/applications):
   - copy its token;
   - under *Bot › Privileged Gateway Intents*, turn on **Server Members Intent** and **Message Content Intent**;
   - invite it to your server with permission to manage roles, manage messages, moderate, kick and ban members.

3. **Fill in `config.json`** (see [Configuration](#configuration)).

4. **Run it** from the bot's folder:

   ```
   python main.py
   ```

`data.json` is the bot's own database (roles, scores, codes): leave it as it is, the bot fills it in.

## Configuration

All settings are in `config.json`. IDs are found in Discord with *Developer Mode* on (right-click › Copy ID).

### Bot

| Setting | What it does |
|---|---|
| `bot.token` | Your bot's token. Keep it secret |
| `bot.prefix` | Command prefix (default `!`) |
| `bot.server` | Your server's ID |

### Activity and status

| Setting | What it does |
|---|---|
| `activity.type` | `playing`, `listening`, `watching` or `competing` |
| `activity.name` | The text shown after the type, e.g. `Bloodborne` → "Playing Bloodborne" |
| `status` | `online`, `idle`, `do_not_disturb` or `invisible` |

### Channels

| Setting | What it does |
|---|---|
| `channels.invite` | Channel that `invite` links point to |
| `channels.joinlogs` | Channel for join logs (admin only recommended) |
| `channels.honeypot` | Channel that bans whoever posts in it |

### Score

| Setting | What it does |
|---|---|
| `score.reward` | Points per message |
| `score.daily` | Points everyone loses each day (except those at the limit) |
| `score.threshold` | Points needed for the active role |
| `score.limit` | Maximum points |
| `score.passive_role` | Role ID below the threshold |
| `score.active_role` | Role ID from the threshold up |

### Email verification

| Setting | What it does |
|---|---|
| `email.UNVERIFIED_ROLE_ID` | Role ID before verification |
| `email.VERIFIED_ROLE_ID` | Role ID after verification |
| `email.EMAIL_NAME` | Sender name of the codes |
| `email.EMAIL_ADDRESS` | Sender address of the codes |
| `email.EMAIL_PASSWORD` | Its password (use an app password) |
| `email.SMTP_SERVER` | Your mail provider's SMTP server |
| `email.SMTP_PORT` | Its port: `587` (recommended) or `25` |
| `email.ALLOWED_DOMAIN` | Email domains allowed to verify |

### Fun

| Setting | What it does |
|---|---|
| `interactions.duelist` | Whether the bot accepts a duel with itself |
| `interactions.lover` | Whether the bot accepts a love test with itself |
| `love` | The texts used by `love` |

## Commands

`[ ]` required · `( )` optional · prefix `!` by default.

### General

| Command | What it does | Usage |
|---|---|---|
| `help` | List of commands | `!help (command)` |
| `invite` | Create an invite link | `!invite` |

### Messages

| Command | What it does | Usage |
|---|---|---|
| `say` | Send a message | `!say (#channel) [message]` |
| `edit` | Edit a message sent by the bot | `!edit [message_id] [new_content]` |
| `clear` | Delete messages | `!clear [amount]` |

### Moderation

| Command | What it does | Usage |
|---|---|---|
| `timeout` | Time out a member (max 7 days)<br>`d`, `h`, `m`, `s` · default 60 minutes | `!timeout [@member] (duration) (reason)` |
| `to` | Same as `timeout` | `!to [@member] (duration) (reason)` |
| `kick` | Kick a member | `!kick [@member]` |
| `ban` | Ban a member | `!ban [@member]` |
| `unban` | Unban a member | `!unban [member]` |

### Roles and score

| Command | What it does | Usage |
|---|---|---|
| `autorole add` | Add an autorole (given on join) | `!autorole add [@role] (@role…)` |
| `autorole remove` | Remove an autorole | `!autorole remove [@role] (@role…)` |
| `autorole list` | List autoroles | `!autorole list` |
| `autorole clear` | Clear autoroles | `!autorole clear` |
| `reactrole link` | Link a role to an emoji | `!reactrole link [@role] [emoji]` |
| `reactrole unlink` | Unlink a role from its emoji | `!reactrole unlink [@role]` |
| `reactrole list` | List linked roles | `!reactrole list` |
| `reactrole clear` | Clear linked roles | `!reactrole clear` |
| `reactrole mono` | Send a reaction role message (one role per member) | `!reactrole mono [@role] (@role…)` |
| `reactrole multi` | Send a reaction role message (several roles per member) | `!reactrole multi [@role] (@role…)` |
| `score view` | View a member's score | `!score view [@member]` |
| `score set` | Set a member's score | `!score set [@member] [points]` |

### Verification

| Command | What it does | Usage |
|---|---|---|
| `verify` | Get a verification code by email | `!verify [email]` |
| `code` | Enter the verification code | `!code [code]` |

### Fun

| Command | What it does | Usage |
|---|---|---|
| `avatar` | Show a member's avatar | `!avatar (@member)` |
| `duel` | A duel between two members | `!duel [@member1] [@member2]` |
| `love` | Love compatibility of two members | `!love [@member1] [@member2]` |
| `rate` | Rate anything out of 10 | `!rate [anything]` |

## Customising

- **Images**: `duel_background.jpg`, `love_background.jpg`, `duel_refuse.gif` and `love_refuse.gif` are placeholders, replace them with your own.
- **Activity**: Discord lets bots set only an activity's type and name (plus a custom status text, and a link for streaming). The image, its text and the start time in `config.json` are ignored for bots.
