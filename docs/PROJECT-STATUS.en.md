# Project Belcost GTA6 Compatibility

**Belcost Port** is an independent, experimental Windows launcher and performance-testing project developed in Brazil by Serginho Belcost with the Menor Ódio community. The project is unaffiliated with Rockstar Games and Take-Two Interactive.

## Public evidence

| Area | Documented status |
| --- | --- |
| Belcost Hub 2.0.2 | Windows installer with engine selection, graphics profiles, save migration, diagnostics and optional presence sharing. Installation requires compatible, authorized components. |
| Verification | Automated Hub checks covered installation, updating, save recovery, shader-cache preservation and package integrity. |
| Memory and rendering diagnostics | The launcher records session and memory telemetry. Typical investigation areas include shader compilation, texture streaming, frame-time spikes and shared GPU memory pressure. |
| Gameplay evidence | The developer reported 26 FPS during a stable segment, 38 FPS on average and 54 FPS peak on a Core i7-14700 and GeForce RTX 4070 SUPER with 12 GB VRAM. Frame Generation was disabled. |

The exact runtime revision, scene, duration, resolution and upscaling settings for the reported benchmark are unconfirmed. The Hub's installation checks cover the launcher and its package. Independent gameplay validation is pending.

The team requested a PortWatch VI Watchlist review on 4 December 2026. Follow the [public submission](https://github.com/4lwayz/portwatch-vi/issues/444) for the review status.

[English README](../README.en.md) · [Benchmark methodology](BENCHMARK.md) · [Changelog](../CHANGELOG.md) · [Compatibility](COMPATIBILITY.md) · [Known issues](KNOWN-ISSUES.md) · [Upstream credits](../THIRD-PARTY-NOTICES.md)
