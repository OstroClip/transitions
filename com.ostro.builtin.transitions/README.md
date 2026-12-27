# WGSL Smooth Transitions (24 Shaders)

24 cross-platform GPU transitions including Dissolve, Luma Wipe, Cross Zoom, Cube 3D, and RGB Glitch.

| Field | Value |
| :--- | :--- |
| **ID / Slug** | `com.ostro.builtin.transitions` |
| **Type** | `transitions` (`transition`) |
| **Version** | `2.0.0` |
| **Category** | `transitions` |
| **Publisher** | Ostro Official |
| **Tier** | Tier 1 · WGSL Transitions |
| **Platforms** | macos, windows, linux |
| **Signature** | `Ed25519+SHA-256` |

## Permissions

- `render:pass`
- `gpu:shader`
- `ui:slot`
- `timeline:write`

## Package Contents

- `manifest.json`
- `README.md`
- `ostroext.json`
- `shaders/main.wgsl`

## Install in OstroClip

Deep link:

```text
ostroclip://install?type=transitions&slug=com.ostro.builtin.transitions
```

Or fetch directly from the local Studio Store registry:

```bash
curl -s http://127.0.0.1:4110/api/registry/transitions/com.ostro.builtin.transitions | jq .
```

## Republish

```bash
node scripts/publish-all-extensions.mjs transitions/com.ostro.builtin.transitions
```
