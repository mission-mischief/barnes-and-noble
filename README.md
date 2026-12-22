# barnes-and-noble

Standalone data repo for [Mission Mischief](https://missionmischief.online) — a community discovery game that sends players on real-world missions at real nearby locations.

**Live data:** https://mission-mischief.github.io/barnes-and-noble/data/barnes-noble.json

**Records:** <!-- RECORD_COUNT_START -->1016<!-- RECORD_COUNT_END -->

---

## Schema

```json
{
  "id": "barnes_noble_ny_new_york_a1b2c3",
  "name": "Barnes & Noble",
  "brand": "Barnes & Noble",
  "type": "barnes_noble",
  "subtype": "bookstore",
  "address": "97 Warren St",
  "city": "New York",
  "state": "NY",
  "zip": "10007",
  "lat": 40.7145,
  "lng": -74.0124,
  "phone": "+12125551234",
  "website": "https://stores.barnesandnoble.com/...",
  "hasEvents": false,
  "overtureId": "abc123-...",
  "lastUpdated": "2025-01-06"
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | string | `barnes_noble_{state}_{city}_{suffix}` |
| `name` | string | |
| `brand` | string | Always `Barnes & Noble` |
| `type` | string | Always `barnes_noble` |
| `subtype` | string | Always `bookstore` |
| `address` | string\|null | |
| `city` | string\|null | |
| `state` | string\|null | |
| `zip` | string\|null | |
| `lat` | number | |
| `lng` | number | |
| `phone` | string\|null | |
| `website` | string\|null | |
| `hasEvents` | boolean | Always `false` |
| `overtureId` | string\|null | Overture Maps place ID |
| `lastUpdated` | string | ISO date |

> Future fields to consider: `verified`, `active`, `flagged`, `flagCount`, `ratingAvg`, `ratingCount` — for moderation and user ratings once that system is built.

---

## Refresh schedule

GitHub Action runs monthly. Validates ≥ 500 records before committing.

---

## Data source

Location data sourced from the **Overture Maps Foundation Places dataset** via **AWS Athena**.

> Overture Maps Foundation — [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/)

---

## License

MIT © 2026 Loyal9 LLC
