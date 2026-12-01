> [Home](Home) · ReRiff additions

# Progression and balance

Available in stable 1.4.0. Modified Singleplayer progression is disabled by
default; balance settings below apply after you enable the isolated profile.
Existing custom settings are retained, so an upgraded installation may differ
from these fallback defaults.

Discount default differs by channel: stable `1.4.9` uses `legacy`
(10/20/25%, capped at 30%), while `1.5.0-beta.8` and later default to
`interval` (20% at level 10, then +5 percentage points every five levels,
capped at 50% from level 40).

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

Race coins use `coin_reward_rate`; first-generation creator coins use
`creator_reward_rate`. Both multiply by `1 + prestige × prestige_multiplier_growth`.
A cap of `0` is uncapped; any other cap must be at least `1`. Purchases retain
their original debit; only earned awards are multiplied. Results display and
saved credits use the same amount, and credits saturate at the native limit.

Discounts are fractions. The default interval policy gives 20% at level 10,
then another five percentage points every five levels, capped at 50% from level
40. Selecting `legacy` instead uses the 10/20/30 milestones and, after level 30,
multiplies the remaining gap to `discount_maximum` by
`discount_remaining_gap_factor` every `discount_interval` levels. Native
coin-pack prices are multiplied by `paint_price_scale`, then discounted and
rounded down. Paid packs still cost at least one coin. Native IAP identifiers
are unaffected.

Rates and price scale accept 0–1,000,000. Discounts must increase monotonically
and stay below 1 (maximum 0.99); the gap factor is 0–1. The interval must be a
positive whole number. An invalid policy is rejected as a whole, logged when
enabled, and the default policy is used. Loading a new policy never prestiges or
resets a save. The next save records the effective balance revision.

### Changing the discount curve

The default interval policy gives 0% below level 10, 20% at 10, 25% at 15,
30% at 20, 35% at 25, 40% at 30, 45% at 35 and 50% from 40 onward. Increases
happen only at each interval; the final discount stays capped. `0.05` means five
percentage points, not five percent of the previous discount. Set
`discount_mode = legacy` to use the original 10/20/30 milestones instead.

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


## Singleplayer prestige details

Profile shows the native difficulty star beside the permanent level. The first
prestige uses a star alone, then x2, x3 and so on. It appears only on the level
section. First Prestige uses the originally hidden local achievement slot and has its
custom circular achievement artwork installed through the ReRiff assets mod.

### Rewards

Creator and race coin awards use **prestige count + 1**: ×1 initially, ×2 after
one prestige, ×3 after two. Quoted and credited amounts follow the same scoped
reward path. Purchases and unrelated credits are not multiplied.

Non-IAP paint packs use permanent-level discounts: 20% at level 10, then another
five percentage points every five levels, capped at 50% from level 40. Free
packs remain free and paid packs cost at least one coin. Native signed counters
are bounded.

### Rank achievements

Shipped in 1.4.1-beta.2 and later. The four original Rank milestones are
rechecked against permanent main level in completed-race results. At main level
33, that awards the level 5/10/15/20 milestones together without waiting for
level 34. The native popup queue displays their awards normally, and repeated
checks do not repeat earned awards. Creation alone does not run this extra
recheck.

The original global level getter and Rank CIL stay unchanged. Car unlocks,
cycle XP and level-up coins continue through the original cycle path. Live
testing confirmed all four Rank milestones after the completed race at main
level 33 while cycle level was still zero; subsequent full restarts retain the
applied milestones.

### Friend or Foe

A singleplayer normal-ghost win can also earn Friend or Foe. Beat the ghost's
score; ties and losses do not count. The original rounded score, achievement
award and popup paths are reused. Existing completion on a carried-over save is
retained and repeated wins do not duplicate it. This applies to ordinary
singleplayer too; prestige isolation is not required. Multiplayer conditions and
the existing recommended-ghost achievement remain unchanged. Shipped in
1.4.1-beta.2 and later; the regression covers the normal-ghost win path.

### Preserved native ghosts missing from Singleplayer

A native cached personal best can exceed a later Singleplayer race score. The
original save path then skips its ghost upload, leaving the new local database
without a corresponding ghost. Missing own records can now be imported on the
selector's normal query, using the original replay header and an unchanged
payload copy. Existing ghost/score records and native files are preserved.
Ambiguous owners and malformed or conflicting records are skipped. Leader
selection and replay downloads still use the original game paths.

## Multiplayer is configured separately

The server operator enables `RERIFF_PROGRESSION_MODE=trusted` and configures
`RERIFF_BALANCE_*` environment variables. Clients need matching progression
support; local Singleplayer settings cannot override server policy. This mode
trusts clients and is not anticheat.

The server's packaged default paint discount preset differs from Singleplayer's
fallback: it starts at 20% at level 10, increases five percentage points every
five levels, and caps at 50%. Consult the server policy rather than assuming
these Singleplayer defaults apply online.

See the [server balance policy](Server-administration#balance-policy) and
[multiplayer prestige](#multiplayer-prestige).

Singleplayer defaults are defined in the shipped
[ProgressionBalance implementation](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/ClientConfig/ProgressionBalance.cs).


## Multiplayer prestige

ReRiff 1.4.0 includes opt-in progression for trusted servers. It reuses the
native isolated-save hooks, original save serializer and manual Credits reset
flow. Use matching client and server packages, or
`ghcr.io/aftonstjarna/reriff:latest`. The protocol first shipped in client
1.4.0-beta.5; older clients do not support it.

### Account identity

Each server account has an immutable, randomly generated UUID. The server UUID
and account UUID determine its save domain. Username, display name, Steam ID,
launcher and credential changes do not determine ownership. There is no Steam
account requirement.

The client discovers the server UUID and automatically obtains its account UUID
on first connection. It creates a random credential and remembers it locally;
players do not enter IDs or tokens. The legacy Parse login/session stub does not
authorize progression. Credentials are stored atomically in
`localserver/accounts/<endpoint-hash>.json`; back up that private directory to
preserve accounts across reinstalls or devices. Each exact server URL gets a
separate credential. The server UUID is pinned on first connection; an
unexpected change stops startup instead of switching profiles.

### Test server

Use a separate Compose project and port with the repository's image-only Compose
file. Its named volume is project-scoped; do not reuse a production data volume.
Put these settings in `.env` beside that Compose file:

```dotenv
RERIFF_IMAGE=ghcr.io/aftonstjarna/reriff:latest
RERIFF_PORT=5145
RERIFF_PROGRESSION_MODE=trusted
```

```sh
docker compose -p reriff-prestige-test pull server
docker compose -p reriff-prestige-test up -d server
```

When updating an existing test server, retain its Compose project and volume,
set the image above, and add `RERIFF_PROGRESSION_MODE: trusted` under the server
service's `environment` (or use the updated Compose file with that setting in
`.env`). Pulling an image alone does not enable progression. Recreate the
service with `docker compose up -d server`; do not remove its volume.

Leave `RERIFF_SERVER_PASSWORD` blank for immediate connections. Set it in the
server environment to require a password when joining; the client prompts and
keeps the password in memory for that connection. Existing accounts must also
supply the current password. Password changes take effect after recreation.
This protects the progression APIs; discovery and the original song/Parse APIs
remain public. The password is not an account identifier or recovery credential.

The default port binding is localhost. Configure the existing proxy or
`RERIFF_BIND_ADDRESS` for a remote test client, and set `RERIFF_PUBLIC_URL` when
using a public origin. HTTPS is required for non-loopback credentials unless
`multiplayer_allow_http=1` is explicitly set for a trusted LAN test.

### Client setup

Select the server through the existing controls or `server.ini`:

```ini
[server]
external_url = http://192.0.2.10:5144
external_only = true
networking_enabled = true

[multiplayer_progression]
multiplayer_allow_http = 1
```

The HTTP opt-in is only needed for a trusted LAN without HTTPS. On an open
server, connection needs no additional prompt, account IDs, tokens or enabling
flag. A password-locked server prompts at startup; Cancel closes the game
without opening a multiplayer save. Incorrect passwords can be retried.

`multiplayer_enabled=0` explicitly disables automatic progression. Legacy
servers without discovery retain their existing behavior. If a server with an
existing cached account loses discovery, the client stops to protect its save.
Credentials are never forwarded to redirects or fallback URLs. A new account
starts a fresh native profile; original and singleplayer saves are not imported
or reset. Existing server progress is downloaded before native save access.

Earn all 38 achievements displayed by the original profile. Open Credits and
confirm the native prestige prompt. Cancel/Back changes nothing. Confirm saves
current changes, checks the server again, resets through the original native
methods and submits the reset checkpoint. The server preserves main XP, adds one
prestige and requires zero cycle XP/coins, cleared cycle achievements, First
Prestige and only the equipped car/paint ownership.

### Persistence and policy

The server atomically stores the opaque native save, validated observations,
permanent XP, cycle XP, prestige count and balance revision in
`/data/progression/profiles.sqlite3`. This is outside the public Parse classes
and files APIs. The local multiplayer save is a working cache, not authority.
Back up the entire data volume including the server UUID and database.

Requests authenticate with the provisioned account credential. Ordinary saves
cannot decrease cycle XP, clear achievements or supply a prestige count.
Prestige eligibility is checked against the last committed checkpoint. A request
ID and generation protect retries and competing sessions. A lost acknowledgement
can be retried without a second reset. After a failed save, the game stops;
reconnect restores the server's last complete generation. Gameplay since the
last acknowledged checkpoint may be lost on a disconnect.

Balance remains environment-controlled (`docker/server.env.example`). Trusted
mode currently requires native XP rates, native car unlock requirements,
`native_all` prestige achievements and `ANTI_CHEAT=disabled`. Unsupported policy
returns an error instead of silently using different rules. A balance change
requires reconnecting and does not reset progress.

The server trusts gameplay observations from authenticated test clients. It
cannot verify the opaque native save or prove achievements were earned.
Capabilities report `trustedClientProgression: true`, `serverCheckpoints: true`,
`prestigeReset: true`, but `progressionEnforced: false` and
`antiCheatVerified: false`. A stored credential or validated reset transition is
not anticheat verification.

To rotate a lost credential without changing account identity or progress:

```sh
docker compose -p reriff-prestige-test exec server python /app/Progression/multiplayer.py rotate-token --account-id ACCOUNT_UUID
```

Update the private account-cache token and restart, or the legacy INI token if
it has not yet been imported. To disable the feature, set
`RERIFF_PROGRESSION_MODE=disabled` and recreate the server. Stored progression
is retained. No automatic migration, season reset or account deletion is
performed.

### Admission and explicit import

`/reriff/progression/info` is public and reports password requirements without
secrets. `/reriff/progression/connect` accepts a 4 KiB request and a
client-created 256-bit random credential. Creation is atomic and idempotent for
that credential; known-account reconnects never recreate a revoked account. Each
process allows 600 connect attempts per minute, including wrong passwords, with
HTTP 429 on excess attempts.

Automatic new accounts normally start empty. To migrate a completed original
save for testing, close the game and back up its original save and the private
account cache. Set `importOriginalOnce` to JSON `true` in that account's
`localserver/accounts/<endpoint-hash>.json`. The account must have no server
checkpoint. The client copies the same original local/cloud save the native game
selects into the isolated multiplayer filename, loads it through the original
serializer and sends its native observations to
`/reriff/progression/import`. The server preserves the opaque bytes, XP,
achievements, ownership and coins, initializes permanent XP to the imported cycle
XP and starts at prestige zero. It rejects imports over an existing checkpoint.
This is a trusted-client test facility, not verification that the imported
progress was earned.

### Validation boundary

Automated tests cover discovery, automatic first connection and retry, password
checks, the protocol, credentials and rotation, immutable account identity,
atomic resets, conflicting sessions, bounded requests, policy mismatch,
retry/restart recovery and original singleplayer checkpoints. Native regression
fixtures cover save routing and server/account isolation. The feature shipped
as opt-in trusted progression in 1.4.0; it remains trusted-client and is not
anticheat. A live in-game trial of first-profile creation, earning, Credits
confirmation and reconnect is still recommended before enabling it on a shared
server.
