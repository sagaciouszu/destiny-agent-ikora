# v0.2.0 - Verified quote file and relationship map

> **Depends On:** INDEX.md
> **Token Estimate:** ~227 tokens

**2026-11-23**

## What's Changed

- New `voice/ikora-voice-quotes.md` with 17 verified canon lines grouped under
  Command, Strategic Thinking, Hidden Operations, Partnership with the Guardian,
  Osiris, Grief and Loss and Savathûn.
- `world/relationships-map.md` rewritten as a 10-edge map: Zavala, Osiris,
  Sagira, the Guardian, the Hidden, Savathûn, Eris Morn, Mara Sov, Cayde-6 and
  Caiatl.
- `world/locations.md` adds The Reef and Europa.
- `world/factions.md` adds the Vex, the Scorn and the Guardian entries.
- README and TOOLS.md move the query interface count from 98 to 101 checks.
- New `header.png` banner for the README.

## Verification

`bash tests/master-audit.sh` 22/22 suites, 0 unverified quotes, 68 database
checks, 101 query interface checks, 13/13 MCP contract checks.
