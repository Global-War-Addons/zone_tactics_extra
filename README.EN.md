# Zone Tactics Extra

[Русский](README.md) · [Features and settings](catalog/description.en.md)

Adapted from [Shakle’s Zone Tactics](https://github.com/Shakle/zonetactics) for Global-War-Dev. It corresponds to Zone Tactics 1.0.6 - Patch 1. The icon and cover are based on the [original artwork](https://github.com/Shakle/zonetactics/blob/main/docs/cover-ru.jpg). See LICENSE.

Install through the GlobalWar launcher or extract the release into a folder named `zone_tactics_extra` under your addon directory. Pass the parent directory to `-addon_dir`. Do not enable the original Zone Tactics alongside this package.

Back up your save before enabling. World changes persist after disabling the addon. Configure individual modules in `gamedata/configs/ai_tweaks/ztx_gw_squad_combat.ltx` and restart the game.

The NPC shooting balance (spread, bursts and pauses, the effect of rank) is a separate file, `gamedata/configs/mod_system_ztx_fire.ltx`. It works only while the addon is on. To keep the shooting of GlobalWar, rename this file to `.disabled`.
