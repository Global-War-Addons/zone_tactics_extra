# Zone Tactics Extra

[Русский](README.md) · [Features and settings](catalog/description.en.md)

![Zone Tactics — Extra](catalog/screenshots/01-cover.webp)

Adapted from [Shakle’s Zone Tactics](https://github.com/Shakle/zonetactics) for Global-War-Dev. It includes the full squad combat of Zone Tactics. The icon and cover are based on the [original artwork](https://github.com/Shakle/zonetactics/blob/main/docs/cover-ru.jpg). See LICENSE.

You don’t need to turn off the addon `gw_npc`: since 1.0.8 they work together.

Install through the GlobalWar launcher or extract the release into a folder named `zone_tactics_extra` under your addon directory. Pass the parent directory to `-addon_dir`. Do not enable the original Zone Tactics alongside this package.

Hover over a PDA map location to see combat squads of all sides, the local limit, fighters, services and incoming forces. Free slots include projected arrivals before combat is resolved. Squad hints show wounded and separated members, reports and refill times when available.

Back up your save before enabling. World changes persist after disabling the addon. Configure individual modules in `gamedata/configs/ai_tweaks/gw_squad_combat.ltx` and restart the game.

Since 1.0.7 squads fight by the rules of Zone Tactics and the built-in tactics of GlobalWar (`gw_zone_tactics`) are off. To bring them back, open the game options, "Zone Tactics Extra", and clear "Full squad combat". The choice takes effect after loading a save or starting a new game. The package replaces 48 base NPC scripts, merged with GlobalWar 2026.12.31-Dev. The module `gw_npc` may be on or off. The checks and actions of the fighters that this package runs have names of their own (`ztx_…`), so the module leaves them to the scripts and does the rest of its work as usual. The package keeps its data on danger, talks, punches and the pause after a fight closed to writes from the module (`zone_tactics_extra_own.script`). A fighter with a direct order in the command mode leaves squad tactics while the order lasts.

The main menu shows the name and version of the addon. The menu music follows only the music volume slider.

Version 1.0.8 was checked in the game on macOS with `gw_npc` on and off: squad fights to the end, saving and loading, an order in the command mode, talking to the wounded, the "Full squad combat" switch. It has not been checked on Windows yet.

The NPC shooting balance (spread, bursts and pauses, the effect of rank) is a separate file, `gamedata/configs/mod_system_ztx_fire.ltx`. It works only while the addon is on. To keep the shooting of GlobalWar, rename this file to `.disabled`.
