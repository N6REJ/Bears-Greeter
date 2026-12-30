# Bears Greeter

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Size](https://img.shields.io/github/repo-size/N6REJ/Bears-Greeter)
[![Build Curse Release](https://github.com/N6REJ/Bears-Greeter/actions/workflows/release.yml/badge.svg)](https://github.com/N6REJ/Bears-Greeter/actions/workflows/release.yml)
[![GitHub release](https://img.shields.io/github/release/N6REJ/Bears-Greeter.svg)](https://GitHub.com/N6REJ/Bears-Greeter/releases/)

![Supports](https://img.shields.io/badge/Supports-Retail%20%26%20Forever-0B68D7)
![Ready for](https://img.shields.io/badge/Ready_for-Retail%20%26%20Forever-darkgreen)
[![curse](https://img.shields.io/badge/Curseforge_Project_ID:-1783140-purple)](https://www.curseforge.com/wow/addons/bears-greeter)

Greets each guild member the first time they are seen in the cache window.

Bears Greeter is a small World of Warcraft addon for retail and Forever. It listens for guild
chat, remembers who has already been greeted for the configured cache time, and
sends one greeting per member per cache window. The list resets when the cache
expires (by default, when the calendar day changes).

## Status

The default behavior is:

- A guild member comes online (or speaks in guild chat, depending on the
  trigger setting).
- If the member has not been greeted within the cache window, wait the
  configured delay, then send the greeting.
- Remember the member for the configured cache time (24 hours means until the
  calendar day changes).
- Ignore the player themselves.

With **Welcome new members** turned on, a player who joins the guild gets a
welcome message (`Welcome to the guild <name>!` by default) instead of the normal
greeting, and is not greeted again for that cache window.

## Requirements

- Retail World of Warcraft: Midnight, patch **12.1.5** or newer (primary target).
- Also supports World of Warcraft: Forever (1.60.1, interface 16001) as an
  optional, additional client. Neither client is required to be installed.
- Guild membership.

The TOC uses interface number `120105` (12.1.5). If your client reports a
different value, update the TOC:

```text
/dump select(4, GetBuildInfo())
```

## Installation

The repository root is the addon folder, but the folder must be named
`Bears_Greeter` to match `Bears_Greeter.toc`. Junction or clone it into the
retail AddOns directory:

```powershell
New-Item -ItemType Junction `
    -Path "C:\Gaming\World of Warcraft\_retail_\Interface\AddOns\Bears_Greeter" `
    -Target "E:\wow\Bears-Greeter"
```

Then run `/reload` in game.

For World of Warcraft: Forever, use the same junction under the `_forever_` folder:

```powershell
New-Item -ItemType Junction `
    -Path "C:\Gaming\World of Warcraft\_forever_\Interface\AddOns\Bears_Greeter" `
    -Target "E:\wow\Bears-Greeter"
```

## Usage

Guild chat is monitored automatically. Open the options with `/greeter`, `/bg`,
or the addon entry in **Options > AddOns > Bears Greeter**.

The first time a guild member is seen in the cache window:

```text
[Guild] Bearesquishy: Welcome back Thrall!
```

When someone joins the guild and **Welcome new members** is on:

```text
[Guild] Welcome to the guild Thrall!
```

The player is never greeted. Members are tracked by short name, so the same
character on the same realm is only greeted once per cache window.

## Slash commands

| Command | Description |
| --- | --- |
| `/greeter` (or `/bg`) | Open the options panel. |
| `/greeter test` | Send a test greeting. |
| `/greeter reset` | Clear today's greeted list. |
| `/greeter toggle` | Turn greetings on or off. |
| `/greeter debug` | Show or hide the debug log window. Click in the text box, press Ctrl+A then Ctrl+C to copy. Drag the title bar to move it. |
| `/greeter debug clear` | Clear the debug log. |
| `/greeter help` | Print command help. |

`/bg` is an alias for `/greeter`.

## Options

| Option | Description |
| --- | --- |
| First name only | Greet with only the first word of the name, for example Newmo instead of Newmo Odell. Affects Forever, where names can include a space. Default off. |
| Random greetings | Pick a random greeting from a built-in list instead of the fixed message. When combined with Time of day greeting, random greetings that mention Good morning, Good afternoon or Good evening are skipped, and the greeting for the current time of day is added to the pool. Default off. |
| Random greeting list | The list of greetings used when Random greetings is on. Add or remove entries. Use `<name>` for the member's name. |
| Reset greetings to default | Replace the random greeting list with the defaults from `greetings.lua`, after a confirmation prompt. |
| Enable greetings | Turn automatic greetings on or off. |
| Trigger | Greet on login (on join) or on first guild chat message. |
| Delay (seconds) | Seconds to wait after a member is seen before sending. Default 20. |
| Cache time (hours) | How long a member is remembered. Default 24 (until the calendar day changes). |
| Time of day greeting | Use a Good Morning/Afternoon/Evening greeting based on server time (Morning 00:00-12:00, Afternoon 12:00-18:00, Evening 18:00-24:00). |
| Greeting message | Template sent to chat. `<name>` is replaced with the member's name. |
| Welcome new members | When someone joins the guild, send the welcome message instead of the normal greeting. Default off. |
| Welcome message | Template for new members, `Welcome to the guild <name>!` by default. `<name>` is replaced with the new member's name. |
| Delivery | Send to guild chat or whisper the member. |
| Debug messages | Log greeting activity (presence events, sends, send errors) to the debug window. Nothing is printed to chat. Open it with `/greeter debug`. |
| Test | Send a test greeting using the current settings. If the client blocks the message, the addon says so in chat instead of failing silently. |
| Reset today | Clear the greeted list so members can be greeted again. |
| Clear debug log | Empty the saved debug log. |

Defaults are saved per Blizzard account in `BearsGreeterDB`.

## How it works

The addon keeps a list of guild members from each roster update. A name that
was not in the list before is a new member. When Welcome new members is on, that
member gets the welcome message, and they are marked as greeted so the normal
greeting is skipped. Joins that happen within 30 seconds of login or a zone change
are recorded but not welcomed, and a member who joins while you are logged out is
only detected if you are logged in when the roster updates.

In login trigger mode the addon watches `GUILD_ROSTER_UPDATE` for guild members
coming online. The first roster loaded after login is only a baseline.
Members seen during the 30 seconds after login are recorded without greeting, so
logging in never greets everyone who is already online. In guild chat mode it
listens to `CHAT_MSG_GUILD`. Either way the member
is normalized with `Ambiguate`, checked against the cache, marked as greeted
before sending, and greeted after the configured delay. Greetings go out through
`SendChatMessage` to guild chat or as a whisper.

The cache key is either the calendar day (when cache time is 24 hours) or a
rolling time window of the configured number of hours. Expired entries are
pruned on load and on `PLAYER_ENTERING_WORLD`.

## File layout

```text
Bears_Greeter.toc          Addon manifest and load order
greetings.lua              Default random greeting list (seeded into the saved list on first load)
core.lua                   Addon lifecycle, guild chat handling, greeting logic, slash commands
options.lua                AceConfig options panel
Locales/                   AceLocale-3.0 localization files
Libs/                      Ace libraries; external dependencies fetched by the packager (local copies ignored by git)
.github/                   Labels, dependabot, release, and changelog workflows
.pkgmeta                   BigWigs packager configuration
README.md                  This file
CHANGELOG.md               Version history
AGENTS.md                  Project guidance for contributors and agents
```

## Development

- The addon name, TOC filename, folder name, and SavedVariables prefix
  (`BearsGreeterDB`) must stay consistent.
- Add any new runtime file to `Bears_Greeter.toc` before `options.lua`.
- Add user-facing strings to `Locales/enUS.lua` first. Other locale files ship
  English templates that can be replaced with real translations.
- Keep the code Lua 5.1 compatible.

## Release automation

`.github/workflows/release.yml` runs BigWigsMods/packager when a tag is pushed.
It expects the repository secrets `CF_API_KEY`, `WAGO_API_TOKEN`, and the
automatic `GITHUB_TOKEN`. The TOC already includes
`## X-Curse-Project-ID: 1783140`; add `## X-Wago-ID` if the addon is also
published through Wago.

`.github/workflows/changelog.yml` appends generated notes to an existing
release. `.github/workflows/create-labels.yml` syncs `.github/labels.yml`.
`.github/workflows/auto-merge.yml` enables dependabot auto-merge for minor
updates. `.github/workflows/curseforge-stats.yml` refreshes download stats in
`stats/` daily and needs the `CF_STUDIO_API_KEY` secret.

## Limitations

- The addon cannot know whether another addon already greeted someone.
- Guild members who join while you are logged out are only detected once you
  log in and the roster updates. Joins within 30 seconds of login or a zone
  change are recorded but not welcomed.
- Changing the system clock can reset the daily list early or late.
- `CHAT_MSG_GUILD` only fires for messages the client can see.
- Some WoW Forever 1.60.1 clients block guild chat messages that addons send
  from a timer, with `ADDON_ACTION_BLOCKED` in the error log. The message never
  reaches guild chat, and the addon cannot work around it, because the block
  happens inside the client. The addon tells you in chat when this happens.
- Not affiliated with Blizzard Entertainment.

## Support

If you enjoy this addon, you can support development with a donation:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-blue?logo=paypal)](https://www.paypal.me/BearLeeAble)
