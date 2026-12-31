**Version 1.0.7: full squad combat**

**Turn off the addon `gw_npc` in the launcher first (the addons page), then install this one.** They do not work together: `gw_npc` moves the fighters itself, and the launcher refuses 1.0.7 while it is on.

## Life in the Zone

Squads fight by the rules of Zone Tactics: they share roles, assault and defend points, hold cover, clear buildings, finish enemies and help their wounded. The built-in tactics of GlobalWar are off meanwhile. You can bring them back in the game options, on the "Zone Tactics Extra" tab.

Squads replace casualties at friendly positions, rotate garrisons and pursue enemies. Field reports reach your PDA. When a leader dies, the outcome of the struggle for power can change who controls the faction’s territory.

Fighters receive medkits, can survive severe torso wounds and light campfires when the area is quiet. Zombies alert the horde and can recruit casualties from offline battles.

NPCs fire more often and in longer bursts, but with a wider spread. A scope and experience matter more for accuracy. Traders, mechanics and medics stay out of distant fights.

## Before enabling

Requires Global-War-Dev 2026.12.31 or newer. Do not enable the original Zone Tactics alongside this addon. Save in a separate slot first. Disabling the addon will not undo casualties, ownership changes or newly spawned NPCs.

Configure modules in `gamedata/configs/ai_tweaks/gw_squad_combat.ltx` and restart the game. The package also changes sounds, weapon loadouts, campfire lighting and jobs near the Yantar bunker.

The shooting balance can be turned off separately: rename `gamedata/configs/mod_system_ztx_fire.ltx` to `.disabled`.

Adapted for GlobalWar from [Zone Tactics by Shakle](https://github.com/Shakle/zonetactics).
