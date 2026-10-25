**English** | [中文](Home-zh)

# Skill Atlas Wiki

Skill Atlas is an editable skill tree mod with categories, point pools, multi-level skills, prerequisites, choice groups and persistent rewards.

This wiki documents the **built-in KubeJS integration**. Since this version the former standalone addon *Skill Atlas KubeJS* is merged into Skill Atlas itself. Install KubeJS and the integration turns on by itself.

## KubeJS integration

| Page | Content |
| --- | --- |
| [Getting Started](KubeJS-Getting-Started) | Requirements, supported versions, installation and migration from the standalone addon |
| [Events](KubeJS-Events) | `SkillAtlasEvents` server events, cancellation, sources and point tracking |
| [Server API](KubeJS-Server-API) | `SkillAtlas` global queries and the per-player helper |
| [Atlas Builder](KubeJS-Atlas-Builder) | Creating and modifying nodes, categories and pools from scripts |
| [Custom Types and Costs](KubeJS-Custom-Types) | Custom conditions, rewards, acquisition types and dynamic learning costs |
| [Client API](KubeJS-Client-API) | Tooltip extension, opening the atlas and focusing a skill |
| [Reload and Editor](KubeJS-Reload-and-Editor) | How script overlays interact with `atlas.json`, reloads and the in-game editor |
| [Examples](KubeJS-Examples) | Complete example scripts |

## Supported versions

| Minecraft | Loader | KubeJS |
| --- | --- | --- |
| 1.20.1 | Forge 47.4+ | 2001.6.x (requires Rhino and Architectury) |
| 1.21.1 | NeoForge 21.1+ | 2101.7.x |
| 26.1.2 | NeoForge 26.1.2+ | 26.1.2-8.0.x |

KubeJS is an **optional** dependency. Without KubeJS, Skill Atlas runs normally and none of the integration code is loaded.
