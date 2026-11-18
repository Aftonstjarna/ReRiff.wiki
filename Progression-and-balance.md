# Progression and balance

Available in stable 1.4.0. Modified Singleplayer progression is disabled by
default; balance settings below apply after you enable the isolated profile.
Existing custom settings are retained, so an upgraded installation may differ
from these fallback defaults.

## Enable Singleplayer progression

Close the game and back up your original save and any isolated profile. Select
**Force singleplayer** in the launcher, then edit `singleplayer.ini` beside
`Game.exe` (edit the existing section rather than duplicating it):

```ini
[progression]
isolate_singleplayer = 1
```

Restart the game. The first use imports the native save into a separate profile;
it does not overwrite the original Steam Cloud save. Set the value to `0` and
restart to return to the original save. Progress does not merge back automatically.
Back up the entire checkpoint bank and its working save together.

## What prestige does

Earn all 38 original in-game achievements and open **Settings → Credits** to
confirm a manual prestige. It never happens automatically. It resets coins,
cycle XP, progression unlocks and original in-game achievements, while keeping
permanent XP/level, equipped car and paint, race records, ghosts and generated
tracks. Steam achievements remain earned. Car unlocks use the original cycle
XP curve again. Rank milestones use permanent level.

Race and creator coins use a multiplier of prestige count plus one by default.
Permanent levels extend beyond 40, and coin-priced paint discounts depend on
permanent level. The exact Singleplayer defaults and customization examples follow.

## Singleplayer balance


`singleplayer.ini` contains a `[balance]` section. Defaults preserve the tested
prestige economy:

```ini
[balance]
coin_reward_rate = 1
creator_reward_rate = 1
prestige_multiplier_growth = 1
prestige_multiplier_cap = 0
paint_price_scale = 1
; Example: 0.5 halves base prices; a 1000-coin pack with 20% discount costs 400.
discount_mode = legacy
discount_start_level = 10
discount_start = 0.10
discount_increase = 0.05
discount_level_10 = 0.10
discount_level_20 = 0.20
discount_level_30 = 0.25
discount_maximum = 0.30
discount_interval = 10
discount_remaining_gap_factor = 0.5
main_level_cap = 0
main_level_xp_step = 0
main_level_xp_growth = 1
```

Race coins use `coin_reward_rate`; first-generation creator coins use
`creator_reward_rate`. Both multiply by `1 + prestige × prestige_multiplier_growth`.
A cap of `0` is uncapped; any other cap must be at least `1`. Purchases retain
their original debit; only earned awards are multiplied. Results display and
saved credits use the same amount, and credits saturate at the native limit.

Discounts are fractions. Levels 10, 20 and 30 use their corresponding values;
after level 30, each `discount_interval` levels multiplies the remaining gap to
`discount_maximum` by `discount_remaining_gap_factor`. Native coin-pack prices
are multiplied by `paint_price_scale`, then discounted and rounded down. Paid
packs still cost at least one coin. Native IAP identifiers are unaffected.

Rates and price scale accept 0–1,000,000. Discounts must increase monotonically
and stay below 1 (maximum 0.99); the gap factor is 0–1. The interval must be a
positive whole number. An invalid policy is rejected as a whole, logged when
enabled, and the default policy is used. Loading a new policy never prestiges or
resets a save. The next save records the effective balance revision.

### Discounts every X levels

This example matches the maintainer's local `singleplayer.ini`; it is a custom
policy, not the Singleplayer fallback default. Choose `interval` mode to set the
starting level and increase the discount by a fixed number of percentage points
every `discount_interval` levels:

```ini
[balance]
discount_mode = interval
discount_start_level = 10
discount_start = 0.20
discount_interval = 5
discount_increase = 0.05
discount_maximum = 0.50
```

This gives 0% below level 10, 20% at 10, 25% at 15, 30% at 20,
35% at 25, 40% at 30, 45% at 35 and 50% from 40 onward. Increases happen
only at each interval; the final discount stays capped. `0.05` means five
percentage points, not five percent of the previous discount.

The starting level must be a nonnegative whole number and the interval a
positive whole number. Discounts use fractions from 0 to 0.99; the starting
discount cannot exceed the maximum. Interval mode overrides the three legacy
`discount_level_*` values and the remaining-gap factor. Leaving `discount_mode`
absent, empty or `legacy` preserves existing behavior and balance revisions.
Fully restart the game after editing. Changing prices does not reset progress.

### Main levels above 40

The native XP curve is retained through level 40. After that, defaults repeat
the original 39→40 cost: **250,000,000 XP per level**. For example, level 40
requires 1,000,000,000 permanent XP, level 41 requires 1,250,000,000 and level 42
requires 1,500,000,000. Both ordinary and prestige-cycle XP count toward the
permanent total. Car unlocks and native level-up coin awards still use the
original prestige-cycle level table.

- `main_level_cap = 0` adds no configured cap. A whole number of at least 40
  sets a maximum displayed main level; use 40 to restore the vanilla maximum.
- `main_level_xp_step = 0` reads the original final XP interval. A positive
  whole number overrides the cost of level 40→41.
- `main_level_xp_growth = 1` repeats that cost. Values above 1 multiply the
  cost for each subsequent level. With a step of 250,000,000 and growth of 2,
  40→41 costs 250,000,000, 41→42 costs 500,000,000, and 42→43 costs 1,000,000,000.
  Fractional growth is supported; integer XP must reach the resulting threshold.

Changing these settings recalculates main level from existing permanent XP;
it never removes XP, resets progression or grants extra cycle rewards.
Restart to apply. With a configured cap, the original Profile bar shows level
relative to that cap. Uncapped mode retains the original bar below 40 and shows
progress toward the next level from 40 onward. Level identity uses a signed
32-bit integer (maximum 2,147,483,647); XP remains the existing unsigned 64-bit
counter. XP step accepts 0–18,446,744,073,709,551,615 and growth accepts
1–1,000,000. These settings currently apply to isolated Singleplayer only.


## Multiplayer is configured separately

The server operator enables `RERIFF_PROGRESSION_MODE=trusted` and configures
`RERIFF_BALANCE_*` environment variables. Clients need matching progression
support; local Singleplayer settings cannot override server policy. This mode
trusts clients and is not anticheat.

The server's packaged default paint discount preset differs from Singleplayer's
fallback: it starts at 20% at level 10, increases five percentage points every
five levels, and caps at 50%. Consult the server policy rather than assuming
these Singleplayer defaults apply online.

See [server balance configuration](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/docs/SERVER-BALANCE.md)
and [multiplayer setup](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/docs/MULTIPLAYER-PRESTIGE.md).

Singleplayer defaults are defined in the shipped
[ProgressionBalance implementation](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/ClientConfig/ProgressionBalance.cs).
