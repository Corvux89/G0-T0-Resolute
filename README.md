# G0-T0
For the Resolute discord bot

## Running the bot

You need Python 3.13 (3.12 also works) and a Postgres database.

### 1. Discord developer portal

On https://discord.com/developers/applications, open the bot's application.

- **Bot > Privileged Gateway Intents:** turn on **Server Members Intent** and **Message Content Intent**. The bot can't connect without them.
- **Bot > Token:** this is `BOT_TOKEN`. Anyone who has it controls the bot, so keep it out of Git and chats.
- **OAuth2 > URL Generator:** to invite the bot, pick the scopes `bot` and `applications.commands`, and the permissions below.

### 2. Permissions in the server

The bot's role needs: View Channels, Manage Channels, Manage Roles, Manage Webhooks, Manage Messages, **Pin Messages**, Send Messages, Send Messages in Threads, Create Public Threads, Embed Links, Attach Files, Read Message History, Add Reactions and Use External Emojis.

Discord made Pin Messages a permission of its own in 2026. Without it, the bot can't start arenas, make dashboards, or give adventure hosts and channel owners the right to pin.

The bot's role also has to be above every role that it hands out, in Server Settings > Roles.

### 3. Database

Skip this if you already have the bot's old database. On Windows:

1. Download the installer from https://www.postgresql.org/download/windows/ and pick version 16 or newer. The bot was tested on 16.
2. Keep the installer's defaults, including port `5432`, and choose a password. Letters and numbers only are easiest, because other characters can break the address below. You can skip Stack Builder at the end.
3. Open pgAdmin, which comes with it, and connect to the server with that password.
4. Right-click **Databases**, pick **Create > Database**, name it `g0t0` and save. Leave it empty, because the bot makes its own tables.
5. In `.env`, set `DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/g0t0`

`localhost` means that the bot and the database are on the same computer. If the database is hosted elsewhere, use the address that the host gives you.

### 4. Install and start

Copy `.env.template` to `.env` and fill it in. The bot reads its settings from environment variables, so load that file first. Put a value in single quotes if it holds characters like `$` or `&`.

Windows (PowerShell):

```powershell
py -3.13 -m venv venv
venv\Scripts\python.exe -m pip install -r requirements.txt
Get-Content .env | Where-Object { $_ -match '^\w+=' } | ForEach-Object { $n, $v = $_ -split '=', 2; Set-Item "env:$n" ($v.Trim("'")) }
venv\Scripts\python.exe init.py
```

Linux and macOS:

```bash
python3.13 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
set -a; . ./.env; set +a
python init.py
```

The bot makes its database tables the first time it starts. It has to keep running to stay online. On Heroku, the `Procfile` and `.python-version` do this for you.

### 5. `/admin-setup`

This replaces the website. It can be used by bot owners, by the bot's Admin role, and by members with Discord's Administrator permission.

| Button        | What it sets                                                                                                                                   | Who can use it  |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| **Roles**     | Admin, Staff, Lead DM, Entry, Member, Tier 2 to 6, Quest and Bots                                                                              | All of the above |
| **Channels**  | Applications, Market, Arena board, RP board, Announcements, Staff, Help, Entrance, Exit, Activity and test channels                             | All of the above |
| **Calendar**  | The months of the server's year and how many days each has                                                                                     | All of the above |
| **Leveling**  | Whether a level costs CC or a Leveling Token, the name players see for the token, and the activity level that earns it                         | All of the above |
| **Game Data** | Classes, archetypes, species, factions, activities and rewards, activity levels, arena tiers and types, level tiers and costs, CC conversion rates, market types, dashboard types and store prices | Bot owners |
| **Finances**  | Monthly goal, amount received this month and reserve                                                                                           | Bot owners      |

Game data and finances are shared by every server the bot is in, so only bot owners see them. Bot owners are the IDs in `BOT_OWNERS` and the owner of the application on the developer portal.

With an empty database, the first screen lists what is still needed. In Game Data, **Add Required Entries** adds the names that the bot looks for, and **Add Several** takes one entry on each line, like `Tactical | Fighter` for an archetype and its class. **Replace** opens the whole list as text, and what you save becomes the new list.

### Factions

1. Add the factions in `/admin-setup` > Game Data > Factions.
2. Pick the Lead DM role in `/admin-setup` > Roles.
3. A Lead DM uses `/factions` to set each faction's level cap. Without one, a faction goes by **Max Level** in `/guild settings`, which is also the ceiling for every faction. When a cap is set higher, the bot asks the admins in the Staff channel to raise Max Level.
4. A Lead DM can also give renown to characters in a faction, or remove it, in `/factions` > **Renown**. **Turn Level Caps Off** makes every faction go by Max Level.

A player can have one character in each faction, up to **Max Characters** in `/guild settings` in total. Players pick a character's faction in `/settings` > More Settings, and staff can do it in `/character_admin manage`, for a new character or under **Edit**.

Limits, resets, stipends, NPCs and messages are still in `/guild settings`.

## Environment variables:
| Name                         | Description                                                                                                                                              | Used by/for                        | Required |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|----------|
| `ADMIN_GUILDS`               | Guilds where the `Admin` command group commands are available. Example: `[123,456]`                                                                      | DEV Team for command restrictions  | No       |
| `BOT_OWNERS`                 | User IDs of the owners of the Bot, for `Admin` command group and `/admin-setup` checks. Example: `[123,456]`                                             | DEV Team for command checks        | No       |
| `BOT_TOKEN`                  | The token for your bot as found on the Discord Developer portal. See this documentation for more details: https://docs.pycord.dev/en/master/discord.html | Connections to Discord API         | **Yes**  |
| `COMMAND_PREFIX`             | What commands that are typed as a message start with, like `.say` and NPCs. *Default is `.`*                                                             | Non-slash command prefix           | No       |
| `DASHBOARD_REFRESH_INTERVAL` | Refresh interval for dashboards in minutes. *Default is 15 minutes if not set.*                                                                          | `Dashboards` cog for task interval | No       |
| `DATABASE_URL`               | Full Postgres database URL. Example: `postgresql://<user>:<password>@<server>:<port>/<database>`                                                         | Connection to DB                   | **Yes**  |
| `GUILD`                      | Debug guilds for the bot. Used for non-production versions only.                                                                                         | Guild IDs for debugging            | No       |
| `ERROR_CHANNEL`              | ID of a channel where the bot posts errors                                                                                                               | Error reports                      | No       |
| `ACTIVITY_POINT_MINIMUM`     | Fewest characters a post needs to count toward activity points. *Default is 250*                                                                         | Activity points                    | No       |
| `AUTH_TOKEN`                 | Validation token for the Quart webservices. They refuse every request while it is empty.                                                                 | Quart                              | No       |
| `PORT`                       | Port for the webserver. *Default is 8080*                                                                                                                | Quart                              | No       |

## Committing, Formatting, and Linting

G0-T0 uses [Black](https://black.readthedocs.io/) to format and lint its Python code.
Black is automatically run on every commit via pre-commit hook, and takes its configuration options from the `pyproject.toml` file.

The pre-commit hook is installed by by running `pre-commit install` from the repo root.
The hook's configuration is governed by the `.pre-commit-config.yaml` file.

#### Dependencies

In order to run `pre-commit` or `black`, they must be installed.
These dependencies are contained within the `tests/requirements.txt` file, and can be installed like so:

```bash
(venv) $ pip install -r tests/requirements.txt
```