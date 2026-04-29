# Country Coverage Audit — Step 5

## Result
- Target coverage: 195 entities = 193 UN member states + 2 UN observer states.
- Covered target entities: 195 / 195.
- Missing target entities after repair: None.
- Extra non-UN/non-observer ISO-like entities in dataset: EQ, HK, TW, XK.

## Repair applied
- Added `KP` and `KR` back into the UN entry.
- Ensured `VA` and `PS` remain as UN observer states.
- Added fallback country search using ISO codes, so countries can be found even if tiny states are absent or difficult to resolve in the map geometry.
- Confirmed Malta (`MT`) appears in 11 tracked grouping relationships.

## Malta memberships found
- emea (member)
- asem (member)
- commonwealth (member)
- osce (member)
- ufm (member)
- council_europe (member)
- un (member)
- eu (member)
- eureka (member)
- cost (member)
- energy_charter (member)
