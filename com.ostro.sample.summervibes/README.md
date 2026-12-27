# Summer Vibes 3D LUTs (6 Grades)

6 warm coastal color grades: Beach Haze, Pool Cyan, Golden Sand, Sunburn, Tropical Mist, and Lemonade.

| Field | Value |
| :--- | :--- |
| **ID / Slug** | `com.ostro.sample.summervibes` |
| **Type** | `filters` (`filter`) |
| **Version** | `2.0.0` |
| **Category** | `filters` |
| **Publisher** | Ostro Official |
| **Tier** | Tier 1 · 3D LUT Bundle |
| **Platforms** | macos, windows, linux |
| **Signature** | `Ed25519+SHA-256` |

## Permissions

- `render:pass`
- `ui:slot`
- `timeline:write`

## Package Contents

- `manifest.json`
- `README.md`
- `ostroext.json`

## Install in OstroClip

Deep link:

```text
ostroclip://install?type=filters&slug=com.ostro.sample.summervibes
```

Or fetch directly from the local Studio Store registry:

```bash
curl -s http://127.0.0.1:4110/api/registry/filters/com.ostro.sample.summervibes | jq .
```

## Republish

```bash
node scripts/publish-all-extensions.mjs filters/com.ostro.sample.summervibes
```
