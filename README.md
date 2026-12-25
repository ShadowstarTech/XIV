<p align="center">
  <img src="images/icon.png" width="160" alt="Shadowstar mark: a four-point star, half gold and half in shadow" />
</p>

<h1 align="center">Shadowstar XIV</h1>

<p align="center">
  <img alt="Dalamud plugins: 2" src="https://img.shields.io/badge/Dalamud-2%20plugins-4a6fd8?style=flat-square">
  <img alt="Umbra plugins: 2" src="https://img.shields.io/badge/Umbra-2%20plugins-2bb3b0?style=flat-square">
  <a href="https://github.com/ShadowstarTech/xiv/actions/workflows/sync.yml"><img alt="Catalog sync" src="https://img.shields.io/github/actions/workflow/status/ShadowstarTech/xiv/sync.yml?style=flat-square&label=catalog%20sync"></a>
</p>

<p align="center">
  <em>FFXIV plugins by Shadowstar, in one catalog.</em>
</p>

<p align="center">
  <a href="https://github.com/ShadowstarTech/LightsOn"><img src="https://raw.githubusercontent.com/ShadowstarTech/LightsOn/main/images/icon.png" width="64" alt="LightsOn"></a>&nbsp;
  <a href="https://github.com/ShadowstarTech/Starflow"><img src="https://raw.githubusercontent.com/ShadowstarTech/Starflow/star/images/icon.png" width="64" alt="Starflow"></a>&nbsp;
  <a href="https://github.com/XozaShadow/Umbra.Candybars"><img src="https://raw.githubusercontent.com/XozaShadow/Umbra.Candybars/main/images/icon.png" width="64" alt="Candybars"></a>&nbsp;
  <a href="https://github.com/XozaShadow/Umbra.Horizon"><img src="https://raw.githubusercontent.com/XozaShadow/Umbra.Horizon/main/images/icon.png" width="64" alt="Horizon"></a>
</p>

<p align="center">
  <a href="#dalamud"><b>Dalamud plugins</b></a> ·
  <a href="#umbra">Umbra plugins</a> ·
  <a href="https://shadowstar.tech">shadowstar.tech</a>
</p>

---

Plugin list for [Shadowstar](https://shadowstar.tech) FFXIV plugins. Dalamud plugins install from `repo.json`. Umbra plugins install from their own GitHub releases. Source stays in each plugin repo.

## Dalamud

In game: `/xlsettings` → **Experimental** → **Custom Plugin Repositories**, add:

```
https://raw.githubusercontent.com/ShadowstarTech/XIV/main/repo.json
```

Save, then `/xlplugins`. Search **LightsOn** or **Starflow**. For the next Starflow early, turn on **Get plugin testing builds** in **Experimental**, then right-click Starflow in the plugin installer and pick **Receive plugin testing versions**.

Do not also add each plugin’s own `repo.json`. Same `InternalName` in two catalogs duplicates in the installer.

The old `XozaShadow/XIV` URL still redirects. Use this one going forward.

| Plugin | What | Source |
| --- | --- | --- |
| **LightsOn** | Occupancy for listed venues and short outdoor scenes | [LightsOn](https://github.com/ShadowstarTech/LightsOn) |
| **Starflow** | When the realm changes, your setup follows: zone, duty, party, chat, and more drive settings, commands, mods, and travel. Still in testing. | [Starflow](https://github.com/ShadowstarTech/Starflow) |

Zips come from each plugin’s GitHub Releases. This file only points at them.

A scheduled Action refreshes `repo.json` from those repos. Run **Sync plugin catalog** on Actions if a release just dropped and the list is stale.

### Retired

**AndThen** and **StatusShift** are no longer supported and are no longer listed here. Starflow replaces both and imports their rules. Their repos stay up for reference: [AndThen](https://github.com/XozaShadow/AndThen), [StatusShift](https://github.com/XozaShadow/StatusShift).

## Umbra

These are toolbar plugins, not Dalamud plugins. In Umbra: **Settings → Plugins**, then add the owner and repository. Umbra installs the latest GitHub release.

| Plugin | What | Owner | Repository |
| --- | --- | --- | --- |
| **Candybars** | One bar per person. Stack them into a party, target, or raid HUD. | `XozaShadow` | `Umbra.Candybars` |
| **Horizon** | One compass strip: heading, map icons, world markers, weather, and distance. | `XozaShadow` | `Umbra.Horizon` |

- [Candybars](https://github.com/XozaShadow/Umbra.Candybars)
- [Horizon](https://github.com/XozaShadow/Umbra.Horizon)
