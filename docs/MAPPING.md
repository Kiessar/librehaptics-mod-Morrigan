# The Morrigan EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 12 rules -> 12 effect tags) for **The Morrigan** (`pc-Morrigan`, Steam appid 985260).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `UE.Damage` | dir >= 0.5 | `MorriganDamageDirectional` | Damage from a direction | CRITICAL_IMPACT | `clamp(0.35 + 0.65 * amount, 0.3, 1)` | Torso/`ux,0.2,uz` | 200 | 80 | damage |
| 2 | `UE.Damage` | dir < 0.5 | `MorriganDamageNoDirection` | Damage no direction | CRITICAL_IMPACT | `clamp(0.35 + 0.65 * amount, 0.3, 1)` | Torso/`both` | 200 | 80 | damage |
| 3 | `UE.Death` | — | `MorriganPlayerDeath` | Player death | PLAYER_VITALS | `clamp(0.4 + 0.4 * amount, 0.4, 0.8)` | Torso/`both` | 700 | 1500 | — |
| 4 | `UE.Heal` | — | `MorriganEat` | Eating (consumable) | PLAYER_VITALS | `clamp(0.2 + 0.2 * amount, 0.15, 0.4)` | Torso/`both` | 400 | 400 | — |
| 5 | `UE.Shot` | side <= 0 | `MorriganShotLeft` | Left hand shot | WEAPON_RECOIL | `clamp(0.4 + 0.55 * power, 0.35, 0.95)` | HandLeft/`front` | 130 | 40 | — |
| 6 | `UE.Shot` | side > 0 | `MorriganShotRight` | Right hand shot | WEAPON_RECOIL | `clamp(0.4 + 0.55 * power, 0.35, 0.95)` | HandRight/`front` | 130 | 40 | — |
| 7 | `UE.Grab` | side <= 0 | `MorriganGrabLeft` | Left hand grab | UI_FEEDBACK | `0.40` | HandLeft/`front` | 200 | 100 | — |
| 8 | `UE.Grab` | side > 0 | `MorriganGrabRight` | Right hand grab | UI_FEEDBACK | `0.40` | HandRight/`front` | 200 | 100 | — |
| 9 | `UE.Slot` | front >= 0.5 | `MorriganSlotFront` | Item moved to slot (front) | UI_FEEDBACK | `0.30` | Torso/`front` | 200 | 150 | — |
| 10 | `UE.Slot` | front < 0.5 | `MorriganSlotBack` | Item moved to slot (back) | UI_FEEDBACK | `0.50` | Torso/`back` | 350 | 150 | — |
| 11 | `UE.Impact` | side <= 0 | `MorriganImpactLeft` | Left hand impact | CRITICAL_IMPACT | `0.50` | HandLeft/`front` | 200 | 60 | damage |
| 12 | `UE.Impact` | side > 0 | `MorriganImpactRight` | Right hand impact | CRITICAL_IMPACT | `0.50` | HandRight/`front` | 200 | 60 | damage |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `MorriganDamageDirectional` | `UE.Damage` | CRITICAL_IMPACT | damage, directional |
| `MorriganDamageNoDirection` | `UE.Damage` | CRITICAL_IMPACT | damage |
| `MorriganPlayerDeath` | `UE.Death` | PLAYER_VITALS | death |
| `MorriganEat` | `UE.Heal` | PLAYER_VITALS | consumable, vitals |
| `MorriganShotLeft` | `UE.Shot` | WEAPON_RECOIL | weapon, fire |
| `MorriganShotRight` | `UE.Shot` | WEAPON_RECOIL | weapon, fire |
| `MorriganGrabLeft` | `UE.Grab` | UI_FEEDBACK | interaction, grab |
| `MorriganGrabRight` | `UE.Grab` | UI_FEEDBACK | interaction, grab |
| `MorriganSlotFront` | `UE.Slot` | UI_FEEDBACK | inventory |
| `MorriganSlotBack` | `UE.Slot` | UI_FEEDBACK | inventory |
| `MorriganImpactLeft` | `UE.Impact` | CRITICAL_IMPACT | impact |
| `MorriganImpactRight` | `UE.Impact` | CRITICAL_IMPACT | impact |
