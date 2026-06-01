# Sudan Administrative Divisions / السودان



## Overview

| Item | Details |
|------|---------|
| State | 19 |
| Locality | 189 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-06-01 |
| Website | [openadmindata.org/sd](https://openadmindata.org/sd/) |
| API | [openadmindata.org/api/sd](https://openadmindata.org/api/sd/) |

## Browse by State

| # | State | Localitys | Link |
|---|----|----|------|
| 1 | إدارية أبيي (Abyei PCA) | 1 | [Browse](divisions/abyei-pca-sd19/) |
| 2 | الجزيرة (Aj Jazirah) | 8 | [Browse](divisions/aj-jazirah-sd15/) |
| 3 | النيل الأزرق (Blue Nile) | 7 | [Browse](divisions/blue-nile-sd08/) |
| 4 | وسط دارفور (Central Darfur) | 9 | [Browse](divisions/central-darfur-sd06/) |
| 5 | شرق دارفور (East Darfur) | 9 | [Browse](divisions/east-darfur-sd05/) |
| 6 | القضارف (Gedaref) | 12 | [Browse](divisions/gedaref-sd12/) |
| 7 | كسلا (Kassala) | 11 | [Browse](divisions/kassala-sd11/) |
| 8 | الخرطوم (Khartoum) | 7 | [Browse](divisions/khartoum-sd01/) |
| 9 | شمال دارفور (North Darfur) | 17 | [Browse](divisions/north-darfur-sd02/) |
| 10 | شمال كردفان (North Kordofan) | 8 | [Browse](divisions/north-kordofan-sd13/) |
| 11 | الشمالية (Northern) | 7 | [Browse](divisions/northern-sd17/) |
| 12 | البحر الأحمر (Red Sea) | 10 | [Browse](divisions/red-sea-sd10/) |
| 13 | نهر النيل (River Nile) | 7 | [Browse](divisions/river-nile-sd16/) |
| 14 | سنار (Sennar) | 7 | [Browse](divisions/sennar-sd14/) |
| 15 | جنوب دارفور (South Darfur) | 21 | [Browse](divisions/south-darfur-sd03/) |
| 16 | جنوب كردفان (South Kordofan) | 17 | [Browse](divisions/south-kordofan-sd07/) |
| 17 | غرب دارفور (West Darfur) | 8 | [Browse](divisions/west-darfur-sd04/) |
| 18 | غرب كردفان (West Kordofan) | 14 | [Browse](divisions/west-kordofan-sd18/) |
| 19 | النيل الأبيض (White Nile) | 9 | [Browse](divisions/white-nile-sd09/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-state.json](data/all-state.json) | JSON | All 19 state records |
| [all-locality.json](data/all-locality.json) | JSON | All 189 locality records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-state.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['locality']} localitys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-state.json", "utf-8"));
console.log(`Total: ${data.length} states`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=state, 2=locality |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{state-slug}/
```

Localitys are listed inline in each state's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-state links
- [Per-state data](docs/llms-full/) — Full data by state

## Citation

```
Sudan Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/sudan-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
