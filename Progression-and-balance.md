> [Home](Home) · [ReRiff Features](Home#reriff-features) · Progression & Balance

# Progression and balance

ReRiff 1.4.0 introduced opt-in isolated Singleplayer progression, manual prestige resets, configurable economy and level curves, and trusted multiplayer progression. Modified Singleplayer progression starts disabled by default, and discount curve defaults differ between stable `1.4.9` (`legacy`) and beta `1.5.0-beta.8`+ (`interval`).

| At a Glance | Details |
| --- | --- |
| **Category** | Progression & Economy |
| **Applies To** | Stable `1.4.9` (`legacy` discount default) and Beta `1.5.0-beta.8`+ (`interval` discount default) |
| **Key Config / Tabs / Files** | `singleplayer.ini` (`[progression]`, `[balance]`), `server.ini`, `localserver/accounts/<endpoint-hash>.json`, `/data/progression/profiles.sqlite3` |
| **Status** | Shipped (`1.4.0`+); trusted multiplayer progression is not anticheat |

**Contents:** [Enable Singleplayer progression](#enable-singleplayer-progression) · [What prestige does](#what-prestige-does) · [Singleplayer balance](#singleplayer-balance) · [Singleplayer prestige details](#singleplayer-prestige-details) · [Multiplayer configuration](#multiplayer-configuration) · [Multiplayer prestige](#multiplayer-prestige) · [See also](#see-also)

---

## Enable Singleplayer progression

Existing custom settings are retained across upgrades, so an upgraded installation may differ from fallback defaults. Discount defaults also differ by channel: stable `1.4.9` uses `legacy` (10/20/25%, capped at 30%), whereas `1.5.0-beta.8` and later default to `interval` (20% at level 10, then +5 percentage points every five levels, capped at 50% from level 40).

To enable the isolated Singleplayer profile:

1. Close the game and back up your original save and any isolated profile (back up the entire checkpoint bank and its working save together).
2. Select **Force singleplayer** in the launcher.
3. Edit `singleplayer.ini` beside `Game.exe` (update the existing `[progression]` section rather than adding a duplicate):

```ini
[progression]
isolate_singleplayer = 1
```

4. Restart the game. The first launch imports the native save into a separate profile without overwriting the original Steam Cloud save. Set `isolate_singleplayer = 0` and restart to return to the original save; progress does not merge back automatically.

---

## What prestige does

Earn all 38 original in-game achievements and open **Settings → Credits** to confirm a manual prestige (prestige never triggers automatically).

| Aspect | Behavior on Prestige |
| --- | --- |
| Car unlocks | Use the original cycle XP curve again |
| Kept state | Permanent XP/level, equipped car and paint, race records, ghosts, generated tracks, and Steam achievements |
| Rank milestones | Evaluated against permanent level |
| Reset state | Coins, cycle XP, progression unlocks, and original in-game achievements |
| Reward multiplier | Race and creator coins default to `prestige count + 1` |

Permanent levels extend past 40, and coin-priced paint discounts scale with permanent level.

---

## Singleplayer balance

`singleplayer.ini` stores economy and level rules under `[balance]`:

```ini
[balance]
coin_reward_rate = 1
creator_reward_rate = 1
prestige_multiplier_growth = 1
prestige_multiplier_cap = 0
paint_price_scale = 1
; Example: 0.5 halves base prices; a 1000-coin pack with 20% discount costs 400.
discount_mode = interval
discount_start_level = 10
discount_start = 0.20
discount_increase = 0.05
discount_level_10 = 0.10
discount_level_20 = 0.20
discount_level_30 = 0.25
discount_maximum = 0.50
discount_interval = 5
discount_remaining_gap_factor = 0.5
main_level_cap = 0
main_level_xp_step = 0
main_level_xp_growth = 1
```

| Key | Accepted Range / Values | Effect |
| --- | --- | --- |
| `coin_reward_rate` | `0`–`1,000,000` | Multiplies earned race coins before prestige scaling |
| `creator_reward_rate` | `0`–`1,000,000` | Multiplies first-generation creator coins before prestige scaling |
| `discount_increase` | Fraction (`0`–`0.99`) | Percentage points added per interval in `interval` mode |
| `discount_interval` | Positive whole number | Level step between discount increases |
| `discount_level_10` | Fraction (`0`–`0.99`) | Legacy milestone discount at level 10 |
| `discount_level_20` | Fraction (`0`–`0.99`) | Legacy milestone discount at level 20 |
| `discount_level_30` | Fraction (`0`–`0.99`) | Legacy milestone discount at level 30 |
| `discount_maximum` | Fraction (`0`–`0.99`) | Maximum paint discount cap |
| `discount_mode` | `interval` or `legacy` | Selects stepped interval discounts or legacy 10/20/30 milestones |
| `discount_remaining_gap_factor` | `0`–`1` | Legacy factor closing remaining gap toward `discount_maximum` above level 30 |
| `discount_start` | Fraction (`0`–`0.99`) | Starting discount at `discount_start_level` in `interval` mode |
| `discount_start_level` | Nonnegative whole number | Level where `interval` discounts begin |
| `main_level_cap` | `0` (uncapped) or `40`+ | Maximum displayed main level (`40` restores the vanilla cap) |
| `main_level_xp_growth` | `1`–`1,000,000` (fractional allowed) | Multiplier applied per level above 40 |
| `main_level_xp_step` | `0` or positive (`0`–`18,446,744,073,709,551,615`) | Overrides level 40→41 XP step (`0` repeats the native 39→40 interval) |
| `paint_price_scale` | `0`–`1,000,000` | Scales native coin-pack base prices before applying discounts |
| `prestige_multiplier_cap` | `0` (uncapped) or `1`+ | Upper limit on the prestige coin multiplier |
| `prestige_multiplier_growth` | `0`+ | Scales the `1 + prestige × prestige_multiplier_growth` coin multiplier |

Both race coins and creator coins multiply by `1 + prestige × prestige_multiplier_growth`. Purchases keep their original debit; only earned awards are multiplied. Results display and saved credits use the same amount, saturating at the native limit.

Native coin-pack prices multiply by `paint_price_scale`, then apply the active discount rounded down; paid packs still cost at least one coin, and native IAP identifiers are unaffected. Discounts must increase monotonically and stay at `0.99` or below. An invalid policy is rejected as a whole, logged when enabled, and falls back to the default policy without prestiging or resetting a save. The next save records the effective balance revision.

### Changing the discount curve

The default `interval` policy gives 0% below level 10, 20% at 10, 25% at 15, 30% at 20, 35% at 25, 40% at 30, 45% at 35, and 50% from 40 onward. Increases happen only at each interval, and `0.05` means five percentage points rather than five percent of the previous discount. Set `discount_mode = legacy` to use the 10/20/30 milestones instead.

`discount_start` cannot exceed `discount_maximum`. Interval mode overrides the three legacy `discount_level_*` values and `discount_remaining_gap_factor`. Leaving `discount_mode` absent, empty, or `legacy` preserves existing behavior and balance revisions. Fully restart the game after editing; changing prices does not reset progress.

### Main levels above 40

The native XP curve applies through level 40. Above 40, defaults repeat the original 39→40 step of **250,000,000 XP per level** (level 40 requires 1,000,000,000 permanent XP, level 41 requires 1,250,000,000, and level 42 requires 1,500,000,000). Both ordinary and prestige-cycle XP count toward permanent XP, while car unlocks and native level-up coin awards stay on the cycle level table.

With `main_level_xp_step = 250000000` and `main_level_xp_growth = 2`, 40→41 costs 250,000,000, 41→42 costs 500,000,000, and 42→43 costs 1,000,000,000. Integer XP must reach the resulting threshold. Changing these settings recalculates main level from existing permanent XP without removing XP, resetting progression, or granting extra cycle rewards. Restart to apply.

With a configured cap, the original Profile bar displays level relative to that cap; uncapped mode preserves the original bar below 40 and shows progress toward the next level from 40 onward. Level identity uses a signed 32-bit integer (max `2,147,483,647`), and XP uses an unsigned 64-bit counter. These settings currently apply to isolated Singleplayer only.

---

## Singleplayer prestige details

Profile shows the native difficulty star beside the permanent level (a star alone on the first prestige, then `x2`, `x3`, and so on) on the level section only. First Prestige uses the originally hidden local achievement slot with custom circular artwork installed by the ReRiff assets mod.

### Rewards

Creator and race coin awards default to **prestige count + 1** (`×1` initially, `×2` after one prestige, `×3` after two). Quoted and credited amounts follow the same scoped reward path, leaving purchases and unrelated credits unmultiplied. Non-IAP paint packs use permanent-level discounts, free packs stay free, paid packs cost at least one coin, and native signed counters stay bounded.

### Rank achievements

Shipped in `1.4.1-beta.2` and later. The four original Rank milestones are rechecked against permanent main level in completed-race results. At main level 33, this awards the level 5, 10, 15, and 20 milestones together without waiting for level 34, using the normal popup queue without repeating earned awards. Profile creation alone does not run this check.

The original global level getter and Rank CIL stay unchanged, and car unlocks, cycle XP, and level-up coins continue through the cycle path. Live testing confirmed all four Rank milestones after a completed race at main level 33 while cycle level was still zero, and full restarts retained the milestones.

### Friend or Foe

Shipped in `1.4.1-beta.2` and later. A singleplayer normal-ghost win can also earn Friend or Foe when beating the ghost's score (ties and losses do not count). This applies to ordinary singleplayer too without requiring prestige isolation, reusing the original rounded score, achievement award, and popup paths while preserving carried-over saves. Multiplayer conditions and the recommended-ghost achievement remain unchanged.

### Preserved native ghosts missing from Singleplayer

When a native cached personal best exceeds a later Singleplayer race score, the original save path skips uploading its ghost, leaving the new local database without a corresponding ghost. Missing own records can be imported during the selector's normal query using the original replay header and an unchanged payload copy. Existing ghost/score records and native files stay intact, ambiguous owners and malformed/conflicting records are skipped, and leader selection and replay downloads keep their original paths.

---

## Multiplayer configuration

For online play, the server operator enables `RERIFF_PROGRESSION_MODE=trusted` and configures `RERIFF_BALANCE_*` environment variables. Clients need matching progression support, and local Singleplayer settings cannot override server policy. This mode trusts clients and is not anticheat.

The server's packaged default paint discount preset differs from Singleplayer's `1.4.9` fallback: it starts at 20% at level 10, adds 5 percentage points every five levels, and caps at 50%. Check the server's active policy rather than assuming Singleplayer defaults apply online.

See [Server administration](Server-administration#balance-policy) and [Multiplayer prestige](#multiplayer-prestige). Singleplayer defaults are defined in [ProgressionBalance.cs](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/ClientConfig/ProgressionBalance.cs).

---

## Multiplayer prestige

ReRiff 1.4.0 includes opt-in progression for trusted servers, reusing the native isolated-save hooks, original save serializer, and manual Credits reset flow. Use matching client and server packages, or `ghcr.io/aftonstjarna/reriff:latest`. The protocol first shipped in client `1.4.0-beta.5`; older clients do not support it.

### Account identity

Each server account has an immutable, randomly generated UUID. Together, the server UUID and account UUID determine its save domain; username, display name, Steam ID, launcher, and credential changes do not change ownership, and no Steam account is required.

On first connection, the client discovers the server UUID, obtains an account UUID, creates a random credential, and saves it atomically in `localserver/accounts/<endpoint-hash>.json`. Back up that private directory to preserve accounts across devices or reinstalls. Each exact server URL receives its own credential, and the server UUID is pinned on first connection so an unexpected mismatch stops startup instead of switching profiles. The legacy Parse login/session stub does not authorize progression.

### Test server

Use a separate Compose project and port with the repository's image-only Compose file (its named volume is project-scoped; do not reuse a production data volume). Put these settings in `.env` beside that Compose file:

```dotenv
RERIFF_IMAGE=ghcr.io/aftonstjarna/reriff:latest
RERIFF_PORT=5145
RERIFF_PROGRESSION_MODE=trusted
```

```sh
docker compose -p reriff-prestige-test pull server
docker compose -p reriff-prestige-test up -d server
```

When updating an existing test server, retain its Compose project and volume, set the image above, add `RERIFF_PROGRESSION_MODE: trusted` under `environment` (or use the updated Compose file with `.env`), and recreate with `docker compose up -d server` without removing its volume.

Leave `RERIFF_SERVER_PASSWORD` blank for open connections, or set it to prompt clients on join (including existing accounts); passwords stay in memory for that connection and protect progression APIs while leaving discovery and original song/Parse APIs public. The default port binding is localhost; configure your proxy or `RERIFF_BIND_ADDRESS` for remote clients and set `RERIFF_PUBLIC_URL` for public origins. HTTPS is required for non-loopback credentials unless `multiplayer_allow_http=1` is set for a trusted LAN test.

### Client setup

Select the server through the launcher, in-game controls, or `server.ini`:

```ini
[server]
external_url = http://192.0.2.10:5144
external_only = true
networking_enabled = true

[multiplayer_progression]
multiplayer_allow_http = 1
```

`multiplayer_allow_http = 1` is needed only for trusted LAN servers without HTTPS. Open servers connect without extra prompts, account IDs, or tokens; password-locked servers prompt at startup (Cancel exits without opening a multiplayer save, and wrong passwords can be retried).

Set `multiplayer_enabled=0` to disable automatic progression explicitly. Legacy servers without discovery keep their existing behavior, while an already-cached account stops startup if a server loses discovery so its save is protected. Credentials are never sent to redirects or fallback URLs. New accounts start a fresh native profile without importing or resetting original/singleplayer saves, and existing server progress downloads before native save access.

After earning all 38 displayed achievements, open **Credits** and confirm the native prestige prompt. Confirming saves pending changes, rechecks the server, resets through native methods, and submits the reset checkpoint, preserving main XP while incrementing prestige and resetting cycle XP, coins, cycle achievements, and non-equipped unlocks.

### Persistence and policy

The server atomically stores the opaque native save, validated observations, permanent XP, cycle XP, prestige count, and balance revision in `/data/progression/profiles.sqlite3`, outside public Parse classes and files APIs. The local multiplayer save acts as a working cache rather than the authority; back up the entire data volume including the server UUID and database.

Requests authenticate using the provisioned account credential. Ordinary saves cannot lower cycle XP, clear achievements, or supply a prestige count, and prestige eligibility checks against the last committed checkpoint using a request ID and generation to protect retries and prevent conflicting sessions. After a failed save, the game stops and reconnects to the last complete server generation.

Balance stays environment-controlled (`docker/server.env.example`). Trusted mode currently requires native XP rates, native car unlock requirements, `native_all` prestige achievements, and `ANTI_CHEAT=disabled`; an unsupported policy returns an error rather than falling back without warning to different rules. Balance changes require reconnecting and do not reset progress.

Because the server trusts authenticated clients and cannot inspect the opaque native save or prove achievements were earned, capabilities report `trustedClientProgression: true`, `serverCheckpoints: true`, `prestigeReset: true`, `progressionEnforced: false`, and `antiCheatVerified: false`.

To rotate a lost credential without altering account identity or progress:

```sh
docker compose -p reriff-prestige-test exec server python /app/Progression/multiplayer.py rotate-token --account-id ACCOUNT_UUID
```

Update the private account-cache token and restart (or the legacy INI token if not yet imported). Setting `RERIFF_PROGRESSION_MODE=disabled` and recreating the server disables the feature while retaining stored progression with no automatic migration, season reset, or deletion.

### Admission and explicit import

`/reriff/progression/info` is public and reports password requirements without secrets. `/reriff/progression/connect` accepts a 4 KiB payload with a client-created 256-bit random credential; creation is atomic and idempotent for that credential, known-account reconnects never recreate a revoked account, and each process rate-limits at 600 connect attempts per minute (HTTP 429 above that).

To migrate a completed original save into a brand-new account (no server checkpoint yet) for testing: close the game, back up your original save and private account cache, and set `importOriginalOnce` to JSON `true` in `localserver/accounts/<endpoint-hash>.json`. The client copies the selected original local/cloud save into the isolated multiplayer filename, loads it through the original serializer, and sends observations to `/reriff/progression/import`. The server preserves the opaque bytes, XP, achievements, ownership, and coins, initializes permanent XP to imported cycle XP at prestige zero, and rejects imports over an existing checkpoint.

### Validation boundary

Automated tests cover discovery, first connection and retry, password checks, credentials and rotation, immutable account identity, atomic resets, conflicting sessions, bounded requests, policy mismatch, retry/restart recovery, and singleplayer checkpoints, alongside native save-routing regressions. An in-game trial of profile creation, earning, Credits confirmation, and reconnect is still recommended before enabling this on a shared server.

---

## See also

- [Leaderboards and ghosts](Leaderboards-and-ghosts)
- [Servers and singleplayer](Servers-and-singleplayer)
- [Server administration](Server-administration)
- [Prestige and progression boundaries research](Research-Prestige-and-Progression-Boundaries)
