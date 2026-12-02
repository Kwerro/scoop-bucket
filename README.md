# Kwerro Scoop bucket

[![Tests](https://github.com/Kwerro/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Kwerro/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/Kwerro/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Kwerro/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [Kwerro Studio](https://kwerro.com), a free, open-source GUI for
MongoDB.

```pwsh
scoop bucket add kwerro https://github.com/Kwerro/scoop-bucket
scoop install kwerro/kwerro-studio
```

Update with `scoop update kwerro-studio`. The manifest installs the portable x64 or Arm build from the
[GitHub release](https://github.com/Kwerro/kwerro-studio/releases) and adds a Start menu shortcut.
The Excavator workflow checks for new releases every few hours and updates the manifest itself.

Problems with the app itself: [Kwerro Studio issues](https://github.com/Kwerro/kwerro-studio/issues).
