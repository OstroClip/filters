# Kodak 2383 Film Print .cube LUT

Authentic theatrical Kodak Vision3 2383 print film emulation 3D .cube LUT with halation roll-off.

| Field | Value |
| :--- | :--- |
| **ID / Slug** | `com.ostro.ext.cinematicLut` |
| **Type** | `filters` (`filter`) |
| **Version** | `2.0.0` |
| **Category** | `filters` |
| **Publisher** | Ostro Official |
| **Tier** | Tier 1 · ACEScct .cube LUT |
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
- `lut/com.ostro.ext.cinematicLut.cube`

## Install in OstroClip

Deep link:

```text
ostroclip://install?type=filters&slug=com.ostro.ext.cinematicLut
```

Or fetch directly from the local Studio Store registry:

```bash
curl -s http://127.0.0.1:4110/api/registry/filters/com.ostro.ext.cinematicLut | jq .
```

## Republish

```bash
node scripts/publish-all-extensions.mjs filters/com.ostro.ext.cinematicLut
```
