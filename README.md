# nebula-offsets

Single source of truth for Roblox FFlag offsets consumed by **NebulaStrap**.

| File | What it is |
| --- | --- |
| `FFlags.hpp` | Newest sanity-gated offset dump (Format A, embeds `ClientVersion`) |
| `meta.json` | Source URL, fetch time, target client version, entry count |

## Refresh cadence

`.github/workflows/mirror.yml` runs every 6 hours (`17 */6 * * *`) and on manual dispatch:

1. Tries 8 audited sources in order (live audit 2026-12-10 — dead endpoints removed):
   imtheo origin → RAO imtheo mirror → FFMChild → RAO imtheo-dev → workers.dev →
   NtReadVirtualMemory → RAO souloveryall → RAO workers-dev.
2. Sanity gate per source: body must contain `namespace FFlagOffsets` **and** at
   least 500 `uintptr_t` declarations.
3. **Winner rule:** among gate-passers, prefer a source that embeds
   `ClientVersion` (the app's version-mismatch guard needs it), then the one
   with the most `uintptr_t` entries (flags accumulate → more ≈ newer dump).
4. Winner committed as `FFlags.hpp` + `meta.json` only when content changed.
   All sources failing the gate → workflow fails, previous good copy stays
   (the repo never regresses to a broken snapshot).

## Consumers

NebulaStrap reads exactly one URL — this repo's raw `FFlags.hpp`
(`v3/core/constants.py` → `OFFSET_ENDPOINTS`). No other endpoint links ship in
the app. Local fallbacks (memory cache, disk cache, bundled baseline) are
offline resilience, not sources.

## Credit

Offsets originate from public community dumpers (imtheo and the public mirror
ecosystem). This repo exists so Nebula has one stable, gated, own-hosted URL
instead of chasing upstream links that move or die.
