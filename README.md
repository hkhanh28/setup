# dotfiles

My Windows 11 + WSL Ubuntu setup: tiling with **GlazeWM**, a top bar from **Zebar**,
and a small Ubuntu shell config with the **yazi** file manager.

| Path | What it is | Where it goes |
| --- | --- | --- |
| `glazewm/config.yaml` | GlazeWM tiling WM: 9 workspaces, vim-style `alt+h/j/k/l`, light-blue focus border, gaps sized to sit under Zebar | `%USERPROFILE%\.glzr\glazewm\config.yaml` |
| `zebar/settings.json` | Zebar bar using the `srcthird.frigid-zebar` widget pack (Zebar marketplace) | `%USERPROFILE%\.glzr\zebar\settings.json` |
| `ubuntu/.bashrc` | Ubuntu default `.bashrc` plus yazi setup, `ls` color fix, VS Code on PATH, and aliases to open Zen, Chrome and Telegram from WSL | `~/.bashrc` |
| `ubuntu/.gitconfig` | Git name, `main` as default branch, GitHub CLI as credential helper | `~/.gitconfig` |
| `ubuntu/yazi/` | yazi theme with the Catppuccin Mocha flavor | `~/.config/yazi/` |

## GlazeWM key bindings

| Keys | Action |
| --- | --- |
| `alt+enter` | Windows Terminal (WSL Ubuntu) |
| `alt+shift+enter` | Windows Terminal (PowerShell) |
| `alt+h/j/k/l` or arrows | Focus left/down/up/right |
| `alt+shift+h/j/k/l` | Move window |
| `alt+1..9` / `alt+shift+1..9` | Go to / move window to workspace |
| `alt+f` | True fullscreen (covers the bar) |
| `alt+shift+space` | Toggle floating |
| `alt+r` | Resize mode (hjkl/arrows, `esc` to exit) |
| `alt+shift+q` | Close window |
| `alt+shift+r` | Reload config |

## Install

Windows (PowerShell):

```powershell
winget install glzr-io.glazewm
Copy-Item glazewm\config.yaml "$HOME\.glzr\glazewm\config.yaml"
Copy-Item zebar\settings.json "$HOME\.glzr\zebar\settings.json"
```

Ubuntu (WSL):

```bash
cp ubuntu/.bashrc ubuntu/.gitconfig ~/
mkdir -p ~/.config/yazi && cp -r ubuntu/yazi/. ~/.config/yazi/
```
