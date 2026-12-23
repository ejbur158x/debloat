# debloat

One command to run [Win11Debloat](https://github.com/Raphire/Win11Debloat) on any Windows 10 or 11 PC, from this copy.

**Open the menu and pick:**

```powershell
irm https://ejbur158x.github.io/debloat | iex
```

**Apply the preset, no menu:**

```powershell
irm https://ejbur158x.github.io/debloat/auto | iex
```

The second one makes changes as soon as you approve the admin prompt, including removing apps.

## How it works

- `index.html` and `auto/index.html` are the launchers. They are PowerShell scripts, not web pages.
- `files/` holds the latest unmodified Win11Debloat release and its checksum, updated automatically.
- `files/preset.txt` says `defaults` (Raphire's recommended settings). To use your own, export a config
  from the Win11Debloat menu, save it as `files/preset.json`, and change `preset.txt` to `custom`.

Win11Debloat is © Raphire, [MIT license](LICENSE). This is an unofficial copy.
