# What changed since 2.3.1

## Needed for Discord

- **Pin Messages:** since 2026, pinning needs its own permission instead of Manage Messages. The bot now gives it to adventure hosts and channel owners, and says so when it lacks it itself. Channels made before this update keep their old permissions: remove and add the owner or host again to give them the right to pin.
- **py-cord 2.5.0 to 2.8.1:** the newer version changed how menus and commands work. `guild_only` became `contexts`, menus tolerate hiding a button twice (`SafeView` in `views/base.py`), and form values are always text.
- **Forms and buttons are answered in time:** Discord wants the first answer within 3 seconds, and a form has to be that first answer. Slow commands now say that they are working, and commands that open a form no longer do.

## New: `/admin-setup`

Sets what the website used to: roles, channels, the calendar, game data and finances. See `README.md`. The code is in `cogs/admin_setup.py`, `models/views/admin_setup.py` and `models/objects/setup.py`. No table was changed for it, except that a new database can hold a calendar for more than one server.

## New: Replace and Delete Dashboard

- **Replace** in `/admin-setup` > Game Data overwrites a whole list at once.
- **Delete Dashboard** in `/dashboard manage` deletes a dashboard and its post.

## Factions

- `/factions` sets a level cap for each faction. The Lead DM role can use it, and so can the Admin role and bot owners. Pick the Lead DM role in `/admin-setup` > Roles. The names of the factions are in `/admin-setup` > Game Data > Factions.
- The server's **Max Level** is the ceiling for everyone. A faction's cap can be set higher, but it only works up to Max Level until that is raised. The bot then asks the admins to raise it, in the Staff channel, or in the menu itself when an admin sets the cap.
- Characters without a faction, or in one without a cap, go by Max Level.
- A player can have one character in each faction. **Max Characters** in `/guild settings` still limits how many characters they have in total.
- A character can't join a faction whose cap is below their level. Characters who already share a faction or are above a cap stay as they are.
- Staff can pick a faction when they create a character, and set, change or clear it under **Edit** in `/character_admin manage`.
- **Turn Level Caps Off** in `/factions` makes every faction go by Max Level. The caps are kept for when you turn them back on.
- Lead DMs and admins can give renown to a character in its faction, or remove it, in `/factions` > **Renown**. Each time is logged as `RENOWN`.
- The database gets one new table, `ref_faction_caps`, and two new columns in `guilds`, `lead_dm_role` and `use_faction_caps`. The bot adds them when it starts.

## Leveling Tokens

- `/admin-setup` > **Leveling** sets what a level costs: CC, as before, or a Leveling Token. It also sets the name that players see and the activity level that earns a token, which is 3 unless you change it.
- A player gets a token when they reach that activity level in a week. They can have one at a time and earn one each week. If they still have one when they reach the level, they get that week's token once they use the old one, if that is before the weekly reset.
- A token is needed for `/level_request`, and used when staff press **Level Up**. It shows in `/get`. **Leveling** is hidden in the market while tokens are on.
- When deleted posts bring a player back under the activity level, that week's token is taken back, unless it was used.
- The database gets three new columns in `guilds` and two in `players`. The bot adds them when it starts.

## Requests

- Character, level, market, arena, roleplay and automation requests need a channel, and applications also need the Staff role. When one isn't set, or was deleted on Discord, the command now says which one to set in `/admin-setup`, before anyone fills in a form. It used to say only "Issue submitting request".
- If that happens while someone fills in a new character request, the menu stays open and their answers are kept.
- **Misc. 1** has a "Faction?" question, which can be left blank. The answer is shown in the application, and staff still assign the faction when they create the character.
- **Misc. 1** no longer asks for the motivation to join the Wardens of the Sky or to do good. Applications that already have those answers still open. The answers are dropped when the application is saved again.

## Typed commands start with a dot

- `.say` replaces `>say`, and `.s` is short for it. NPCs change too, like `.guard`. To go back to `>`, set `COMMAND_PREFIX` to `>` in `.env`, in single quotes.
- Messages that only happen to start with a dot, like "...and then" or ".5", are ignored.

## Upkeep

- Python 3.10 to 3.13. `.python-version` replaces `runtime.txt`, which Heroku no longer reads.
- Newer versions of all packages. `discord` is gone from `requirements.in`, because it breaks py-cord. SQLAlchemy stays on 1.4 for aiopg, and marshmallow on 3.
- `Procfile` starts `init.py`. It pointed to an app that doesn't exist.
- The database and web server are set up once, not on every reconnect, and the bot shuts down cleanly.

## Bugs fixed on the way

- A new server's first command failed because the bot lost track of the server.
- The notice for a member who leaves was never posted.
- Closing an adventure showed "This interaction failed".
- NPCs: adding one with a key that is taken, and saving some NPCs, failed.
- Market requests, applications, arenas with several characters, dashboards, shatterpoints, `/log stats` and `/room settings` outside adventures each had a step that failed.
- `/admin reload ALL` works more than once.
- `/dashboard manage` failed once a dashboard's channel had been deleted.
- **Inactivate** and **Manage Renown** showed up based on whether the player being managed was an admin. They now go by the person using the menu.
- The monthly reset of the finances could fail when it ran while the bot was starting.
- Menus that were already closed timed out a second time, which printed "404 Not Found (error code: 10008): Unknown Message".
- Staff points were never saved, so staff who log activities never reached a reward.
- `/get` failed while the activity levels were empty. Errors caused by empty game data now say which lists to fill in, and a slash command that can't post in a channel says so privately, with the permissions it needs.

## Good to know

- The class and level census dashboards read two database views, `Class Census` and `Level Distribution`, which weren't in the code. The bot now makes them when they are missing. They count active characters on all servers together, and a character with two classes counts for both. Views in an existing database are left as they are, so their numbers may be counted differently.
- Some emoji in status messages come from the original server, and show as text if the bot isn't in it.
- There is no licence file.
