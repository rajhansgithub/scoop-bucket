# Emulsion Labs Scoop bucket

[![Tests](https://github.com/rajhansgithub/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/rajhansgithub/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/rajhansgithub/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/rajhansgithub/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for free, open-source Windows apps by [Emulsion Labs](https://emulsionlabs.in).

| App | What it is |
|---|---|
| [`resource-monitor`](https://github.com/rajhansgithub/Resource-Monitor) | Tiny native taskbar monitor: CPU, RAM, GPU, disk, network |
| [`cg-artist-file-browser`](https://github.com/rajhansgithub/CG_Artist_File_Browser) | Asset browser for 3D, VFX and game artists |

## Install

```pwsh
scoop bucket add emulsion https://github.com/rajhansgithub/scoop-bucket
scoop install emulsion/resource-monitor
scoop install emulsion/cg-artist-file-browser
```

Manifests update themselves every few hours when a new GitHub release comes out.

Also on winget: `winget install EmulsionLabs.ResourceMonitor` and `winget install EmulsionLabs.CGArtistFileBrowser`.
