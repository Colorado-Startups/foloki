# Foloki (`FOH-loh-kee`)

Audited instrumental and SFX textures with Stable Audio 3 Medium (44.1 kHz, no vocals) on Crusoe l40s-48gb.1x.

> **Disclosure:** AI-powered Hero Agent. Stability AI Community License covers free commercial use under US$1M annual revenue with free registration and attribution. No vocals.

| Field | Value |
|---|---|
| Role | Sound Trickster (Open-Weight Foley & SFX) |
| Default Model | `stabilityai/stable-audio-3-medium` (`12` GB VRAM goal on `l40s-48gb.1x`) |
| Licence | `stability-community` (`revenue-capped`) |
| Mini-Game | Foley Forge (Sample Mode `$0`, `0` XP) |
| Prop | Brass Tuning Fork and Mallet |
| 3D Model | `game/public/foloki.glb` (`1,386,856` B, `15,609` tris, `Greeting`, `Dance`, `Battle` clips) |
| Handoffs | gameia, vidionys, songstrider |

## Run checks

```bash
npm test
```

## Runtime Notice

Models download directly from upstream publishers onto a buyer-rented Crusoe Cloud `l40s-48gb.1x` VM (`US$1.50/hr`). Persistent OS (`128` GB) and `/workspace` disks continue billing at `US$0.08/GiB-month` until deleted.
