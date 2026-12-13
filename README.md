# scoop-bucket-viai-editor

[![Tests](https://github.com/todashuta/scoop-bucket-viai-editor/actions/workflows/ci.yml/badge.svg)](https://github.com/todashuta/scoop-bucket-viai-editor/actions/workflows/ci.yml) [![Excavator](https://github.com/todashuta/scoop-bucket-viai-editor/actions/workflows/excavator.yml/badge.svg)](https://github.com/todashuta/scoop-bucket-viai-editor/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [ViAI (Vim Advanced Integrated)](https://github.com/viai-editor/viai), using Windows builds from [viai-editor/viai-win32-installer](https://github.com/viai-editor/viai-win32-installer).

## Installation

```pwsh
scoop bucket add viai-editor https://github.com/todashuta/scoop-bucket-viai-editor
scoop install viai-editor/viai
```

## Manifests

- `viai`: ViAI (Vim Advanced Integrated) — installs `viai`, `rviai`, `viaidiff`, `gviai`, `eviai`, `rgviai`, and `gviaidiff` shims along with a Start Menu shortcut for GViAI.

## Context Menu

To add "Edit with ViAI" to the Windows Explorer right-click menu, run the generated registry script shown after installation:

```pwsh
reg import "$(scoop prefix viai)\install-context.reg"
```

To remove it, run `uninstall-context.reg` (also executed automatically when running `scoop uninstall viai`).

## Auto-update

Manifest updates are checked automatically every 4 hours via GitHub Actions (`Excavator`). You can also trigger an update locally:

```pwsh
.\bin\checkver.ps1 -u
```
