# The Morrigan EventTap — tuning state (0.1.0-beta)

## Status

- **Staged, not yet launched.** No reflection dump exists yet, so only the generic engine hooks fire
  (`Actor:TakeDamage` -> UE.Damage, `Character:OnLanded` -> UE.Land, `K2_OnStartCrouch` -> UE.Crouch;
  PlayerController filter on the pawn/instigator). `TakeDamage` hit rate in shipping titles is
  unverified (`Actor:ReceiveAnyDamage` gave 0 hits on the Metro pilot); OnLanded / K2_OnStartCrouch are
  proven on Metro Awakening.
- First launch = DISCOVERY run: reflection scan (~20 s), synthetic smoke burst (~30 s), dumps (~45 s).
  Then read `ue4ss/UE4SS.log`, `Mods/LhUE4SS/lhue4ss.log`, `Mods/LhUE4SS/bin/bridge.log`, `hooks-scan.txt`
  and the dumps, and add game-specific hooks from the game's own reflection.

## Target

- **The Morrigan** Steam appid 985260, `TheMorrigan-Win64-Shipping.exe`, install folder `The Morrigan`,
  Win64 dir `The Morrigan/TheMorrigan/Binaries/Win64`, active game `pc-Morrigan`, loader UE4SS v4.0.0.

## Rules (12, generic `UE.*` contract)

| # | event | when | effect tag | intensity | fill/position | decay ms | cooldown ms |
|---|---|---|---|---|---|---|---|
| 1 | `UE.Damage` | dir >= 0.5 | `MorriganDamageDirectional` | `clamp(0.35 + 0.65 * amount, 0.3, 1)` | ux,0.2,uz | 200 | 80 |
| 2 | `UE.Damage` | dir < 0.5 | `MorriganDamageNoDirection` | `clamp(0.35 + 0.65 * amount, 0.3, 1)` | both | 200 | 80 |
| 3 | `UE.Death` | — | `MorriganPlayerDeath` | `clamp(0.4 + 0.4 * amount, 0.4, 0.8)` | both | 700 | 1500 |
| 4 | `UE.Heal` | — | `MorriganEat` | `clamp(0.2 + 0.2 * amount, 0.15, 0.4)` | both | 400 | 400 |
| 5 | `UE.Shot` | side <= 0 | `MorriganShotLeft` | `clamp(0.4 + 0.55 * power, 0.35, 0.95)` | front | 130 | 40 |
| 6 | `UE.Shot` | side > 0 | `MorriganShotRight` | `clamp(0.4 + 0.55 * power, 0.35, 0.95)` | front | 130 | 40 |
| 7 | `UE.Grab` | side <= 0 | `MorriganGrabLeft` | `0.40` | front | 200 | 100 |
| 8 | `UE.Grab` | side > 0 | `MorriganGrabRight` | `0.40` | front | 200 | 100 |
| 9 | `UE.Slot` | front >= 0.5 | `MorriganSlotFront` | `0.30` | front | 200 | 150 |
| 10 | `UE.Slot` | front < 0.5 | `MorriganSlotBack` | `0.50` | back | 350 | 150 |
| 11 | `UE.Impact` | side <= 0 | `MorriganImpactLeft` | `0.50` | front | 200 | 60 |
| 12 | `UE.Impact` | side > 0 | `MorriganImpactRight` | `0.50` | front | 200 | 60 |

## Rebuild / re-tune

- Edit `mapping.json` (mod folder or repo root), copy into `<game>/The Morrigan/TheMorrigan/Binaries/Win64/ue4ss/Mods/LhUE4SS/mapping.json`,
  restart the game (the bridge reads the mapping at start).
- After `Scripts/main.lua` or `mapping.json` changes: re-copy into the game dir, then
  `./scripts/build_release.sh <version>` for a new asset.
- Offline mapping check: `python -m lhmodengine validate mapping.json`.

## Open items

- Discovery launch: confirm UE4SS loads, hook registration lines, dump files present.
- Add game-specific hooks (from the dump) for shot/reload/grab/interact/hit/death; replace provisional
  generic numbers after the first capture.
- Confirm TakeDamage firing (capture counts) - fall back to a game-specific health component hook.
