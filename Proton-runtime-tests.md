> [Home](Home) · [Development and Decomp](Home#development-and-decomp) · Proton runtime tests

# Proton runtime tests

Controlled Proton compatibility results for Riff Racer song generation under Wine Mono without a manual Microsoft .NET 4.5.2 installation.

| At a Glance | Details |
| --- | --- |
| **Category** | Development and Decomp |
| **Verified Against** | Tested 2026-11-16 on depot `351991` / build `1687655` / manifest `8951408038967536554` |
| **Key Files / Config** | Steam App `351990` prerequisites (`228985`, `228990`, `229004`), `ParseOctane.dll`, `mscoree.dll` |
| **Status** | Point-in-time song-generation verification |

**Contents:** [Test results](#test-results) · [What Steam installs](#what-steam-installs) · [Game and server scope](#game-and-server-scope) · [Limits and interpretation](#limits-and-interpretation) · [See also](#see-also)

---

**An additional Microsoft .NET 4.5.2 install was not needed for the successful stock Proton Experimental test.**

## Test results

| Proton Build | Prefix and Runtime | Result |
| --- | --- | --- |
| GE-Proton11-6 | Clone of working Steam `351990` prefix; loaded Wine Mono `11.2.0` | User confirmed successful generation and arrival at the race screen |
| Proton `10.0-4b` | Fresh prefix; bundled Wine Mono `10.4.1` | Reached menus and connected to the local server, then stalled before song generation finished |
| Stock Proton Experimental `experimental-11.0-20261105c-x86_64` | Fresh prefix; loaded Wine Mono `11.3.0`; Steam-declared prerequisite commands | User confirmed the same track reached the race screen |

The test track was Adele's "Someone Like You". Server logs for the successful runs show the `FileData` upload completing past the point where Proton 10 stalled. These runs tested song generation rather than extended multi-hour session stability.

---

## What Steam installs

Steam app `351990` declares shared prerequisites for Visual C++ 2013, DirectX June 2010, and .NET Framework 4.5.2 (depots `228985`, `228990`, and `229004`). In the fresh Experimental prefix, Proton already set the .NET 4.5.2 `HasRunKey` completion marker, so Steam's prerequisite logic treats that step as done while the game actually loads Wine Mono `11.3.0`.

The declared Visual C++ x86/x64 and DirectX installer commands were reproduced and returned exit code `0`, while honoring the existing .NET completion marker without forcing the Microsoft installer or Winetricks (Steam's first-run dispatcher itself was not exercised). A `.NET` registry version or marker alone never proves Microsoft .NET is present: auditing the working prefix found Wine's builtin `mscoree.dll` loading Mono `11.2.0` with no native Microsoft CLR 4 runtime.

---

## Game and server scope

The tested copy came from original Windows depot `351991`, build `1687655`, manifest `8951408038967536554`. File comparisons confirmed only `ParseOctane.dll` differed—via a same-length server-address replacement pointing to an unmodified [Rebane local server](https://github.com/rebane2001/riffapi-local)—with no ReRiff client features active. Disposable prefixes left the installed game and its active prefix untouched.

This shows that the original client's tested generation and server flow can complete without an extra Microsoft .NET install; it does not cover every ReRiff feature or restore the defunct official online service.

---

## Limits and interpretation

- These tests do not establish a minimum working Proton or Wine Mono version.
- The GE-Proton test changed both Proton and inherited prefix state, so it does not isolate Mono as the single cause; the fresh Experimental pass avoids depending on that prefix clone.
- A stream-seeking exception appeared in the failing Mono log as well as during successful startup requests, leaving its role in the stall unproven.
- Attempts to install Microsoft .NET into separate disposable prefixes failed during setup, preventing a direct native-.NET A/B comparison.
- Reports of older setups needing `dotnet452` remain plausible for those builds while not applying to the tested Experimental build.

Keep an already working Proton configuration; for new setups or generation stalls, try stock Proton Experimental before attempting manual `.NET` installs.

---

## See also

- [Installation](Installation)
- [Troubleshooting](Troubleshooting)
- [Steam launch options](Steam-launch-options)
