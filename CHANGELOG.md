# Bears Greeter

## Unreleased

- fix: duplicate greetings when the player left combat while a member was still waiting on the greeting delay. Combat end now only sends greetings that were actually deferred by combat, and a cleared pending slot is never sent twice.
- fix: the Clear debug log button in options no longer errors with "attempt to call a nil value"; the clear helper was local to core.lua and is now exposed to options.lua
- feat: when the client blocks a send, the addon says so in chat. A test always reports it; automatic greetings report it once per session.
- feat: Welcome new members option (off by default) with a customizable welcome message, default "Welcome to the guild <name>!". New members are detected from the guild roster and are not sent the normal greeting.
- fix: with Random greetings and Time of day greeting both on, random greetings that say Good morning, Good afternoon or Good evening are skipped, so only the greeting matching the current time is used
- fix: ADDON_ACTION_BLOCKED now sets a flag that prevents the greeting from being logged as sent. Blocked sends are no longer retried, since the client blocks them repeatedly.
- feat: debug log now records client version, build, TOC, CVar, guild/trigger/delay settings, each send attempt with chatType, target and message, send success or failure with the error text, and ADDON_ACTION_BLOCKED/FORBIDDEN events for this addon
- feat: debug log window (`/greeter debug`) with a copyable text box and movable frame; `/greeter debug clear` empties it. Debug messages no longer print to chat.
- chore: login detection uses GUILD_ROSTER_UPDATE again. CLUB_MEMBER_PRESENCE_UPDATED did not fire on the test clients.
- chore: removed the per-frame send handler; queued greetings now go out one per 15 seconds using a timer that runs only while messages are waiting
- chore: default delay changed from 15 to 20 seconds
- feat: "Reset greetings to default" button in the random greeting list (asks for confirmation)
- chore: default random greetings moved to greetings.lua
    Edit the default list there. Saved greeting lists are not changed; add or remove entries in the options panel.
- feat: add/remove random greetings
    The random greeting list is now editable. Add new greetings or remove existing ones from the options panel.
- feat: add "Random greetings" option
    When on, picks a random greeting from a built-in list. When combined with Time of day greeting, the time-of-day greeting is included as one of the random options.
- fix: reduce ADDON_ACTION_BLOCKED errors when sending greetings
    Greetings are queued and sent one per frame, skipped during combat, and sends are wrapped in pcall. Forever can still block guild sends from addon code (a client issue under investigation).
- feat: add "First name only" option at the top of the options panel
    When on, greetings use only the first word of the member's name (for example Newmo instead of Newmo Odell). Default off.
- chore: default greeting is now "Welcome back <name>!" (comma removed)
- fix: login trigger no longer greets every online guild member on login
- fix: time-of-day boundaries are now Morning 00:00-12:00, Afternoon 12:00-18:00, Evening 18:00-24:00
    The first roster update with members loaded is the baseline, and members seen during a 30 second settle window after it are recorded without greeting. Empty roster updates are ignored.

## [2026.11.04](https://github.com/N6REJ/Bears-Greeter/tree/2026.11.04) (2026-11-04)
[Full Changelog](https://github.com/N6REJ/Bears-Greeter/commits/2026.11.04) [Previous Releases](https://github.com/N6REJ/Bears-Greeter/releases)

- docs: remove "Not implemented yet" section from README  
- docs: clarify locale files ship English templates  
- docs: remove outdated "working skeleton" wording  
- docs: clarify greeting is per cache window, not once per day  
- docs: mention Forever support in README intro  
- docs: update README (commands, defaults, Forever install path)  
- chore: default delay changed to 15 seconds  
- fix: minimap left-click calls addon.OpenOptionsDialog (not addonTable)  
- feat(locales): translate all strings into 10 non-English locales  
    deDE, esES, esMX, frFR, itIT, koKR, ptBR, ruRU, zhCN, zhTW now carry full translations including new time-of-day and trigger strings.  
- chore(locales): populate all locale files with full English key set  
    Non-English locales now contain every key as an English template so translators have a complete starting set; missing translations fall back to enUS at runtime.  
- feat: add time-of-day greeting option based on server time  
    New Time of day greeting checkbox uses Good Morning/Afternoon/Evening based on GetServerTime.  
    When enabled, greeting is greeting plus name. Add locale strings and update README and CHANGELOG.  
- chore: remove /bgreet slash alias (keep /greeter and /bg)  
- fix: /greeter opens options; add /bg alias; robust minimap button creation  
    addonTable.OpenOptionsDialog was nil (it lives on addon); use addon.OpenOptionsDialog.  
    Register /bg in addition to /greeter and /bgreet.  
    Create minimap button lazily in PLAYER\_ENTERING\_WORLD if Minimap was not ready at OnEnable; init missing minimap profile table.  
- docs: cite verified API (C\_GuildInfo.GuildRoster exists in retail and Forever)  
- fix: use C\_GuildInfo.GuildRoster() (GuildRoster() removed in 12.1.5)  
    GuildRoster() global is gone in retail 12.1.5; use C\_GuildInfo.GuildRoster() with a fallback to the global for Forever/Classic clients.  
- feat: support World of Warcraft: Forever (interface 16001) alongside retail  
    - TOC Interface now lists 120105, 16001 (retail required target, Forever optional).  
    - Neither client is required to be installed; each loads the addon independently.  
    - Update AGENTS.md and README.md to document Forever as a supported client.  
- chore: match Bears\_Boon\_Viewer minimap location behavior (draggable button)  
    Replaces LibDBIcon with the manual CreateFrame minimap button used by Bears\_Boon\_Viewer: draggable around the minimap edge, angle stored in minimap.minimapButtonAngle.  
- chore: use LibDBIcon for minimap button (consistent with Bears-Decor-Tool)  
    Re-adds LibDataBroker-1.1 and LibDBIcon-1.0 externals and uses LibDBIcon for the minimap button, matching Bears-Decor-Tool.  
- chore: drop LibDBIcon, use a manual minimap button (no extra external)  
    Replaces the LibDataBroker/LibDBIcon-based minimap button with a self-contained CreateFrame button, matching Bears\_Boon\_Viewer, so no new external library is needed.  
    Keeps the ability\_priest\_heavanlyvoice icon for the addon and minimap button.  
- feat: use ability\_priest\_heavanlyvoice icon for addon and minimap button  
    - Set TOC IconTexture to Interface\\Icons\\ability\_priest\_heavanlyvoice.  
    - Add LibDataBroker-1.1 and LibDBIcon-1.0 externals.  
    - Add a minimap button (left-click opens options, right-click toggles greetings) with show/hide option.  
    - Update README (minimap button no longer listed as unimplemented).  
- feat: add login trigger, delay, cache time, and <name> greeting template  
    - Login (on join) trigger mode by default; guild chat trigger remains an option.  
    - Configurable delay (seconds) before sending a greeting.  
    - Configurable cache time (hours; 24 means until the calendar day changes).  
    - Greeting template now uses <name> instead of %s.  
    - Update options panel, locales, README, CHANGELOG, and AGENTS guidance.  
- chore: add .packager (BigWigs packager scripts)  
    Adds action.yml, release.sh, and release.yml matching the other Bears addons so local/CI packaging works.  
- chore(pkgmeta): pin all externals to tag: latest  
    Rewrite externals in the readable url/tag form so the packager fetches the latest tagged release of each library.  
- feat: add guild greeting addon with packaging and workflows  
    - Greet each guild member on their first guild chat message per day  
    - AceConfig options panel with /greeter and /bgreet commands  
    - Ace3 libraries declared as packager externals; local Libs/ ignored  
    - CurseForge release, changelog, labels, and stats workflows  
    - TOC version uses the 2026.11.04 placeholder  
- Initial commit  