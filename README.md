# nebula-offsets

Single source of truth for Roblox FFlag offsets consumed by **NebulaStrap**.

| File | What it is |
| --- | --- |
| `FFlags.hpp` | Newest sanity-gated offset dump (Format A, embeds `ClientVersion`) |
| `meta.json` | Source URL, fetch time, target client version, entry count |

## Refresh cadence

`.github/workflows/mirror.yml` runs every 6 hours (`17 */6 * * *`) and on manual dispatch:

1. Tries upstream dumpers in order: imtheo stable → imtheo dev → Roblox-Offsets-ALL
   imtheo mirror → FFMChild → workers.dev → NtReadVirtualMemory → souloveryall.
2. Sanity gate: body must contain `namespace FFlagOffsets` **and** at least 500
   `uintptr_t` declarations.
3. Gate pass → commit `FFlags.hpp` + `meta.json` only when content changed.
   Gate fail on every source → workflow fails, previous good copy stays (a folder
   never regresses to a broken snapshot).

## Consumers

NebulaStrap reads exactly one URL — this repo's raw `FFlags.hpp`
(`v3/core/constants.py` → `OFFSET_ENDPOINTS`). No other endpoint links ship in
the app. Local fallbacks (memory cache, disk cache, bundled baseline) are
offline resilience, not sources.

## Credit

Offsets originate from public community dumpers (imtheo and the public mirror
ecosystem). This repo exists so Nebula has one stable, gated, own-hosted URL
instead of chasing upstream links that move or die.
