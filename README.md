# app-audit

**Environment-agnostic Linux application & CLI tool usage tracker and uninstaller.**

`app-audit` tracks when you last used every installed application, CLI tool, and cloned GitHub repository on your Linux machine — regardless of desktop environment (**Sway, Hyprland, GNOME, KDE, i3, X11, Wayland, or headless**) and regardless of how it was installed.

Zero external Python dependencies (pure Python 3 standard library + SQLite).

---

## Features

- **System-Wide Discovery Across Every Source:**
  - **APT GUI apps** (`.desktop` entries) & **user-installed APT CLI tools** (automatically filters out root OS/systemd daemons)
  - **Flatpak** & **Snap** user applications
  - **`uv tool`**, **`pipx`**, and **`npm -g`** global packages
  - **AppImages** (`~/Applications`, `~/Downloads`, `~`)
  - **Local binaries & scripts** (`~/.local/bin`, `/usr/local/bin`, `~/go/bin`, `~/.cargo/bin`, `~/pentest-tools/bin`)
  - **Cloned GitHub repositories** (`~`, `~/tools`, `~/CustomScripts`, `/opt`)
- **4-Layer Usage Detection:**
  1. **Live `/proc` daemon** — polls user processes every 15s (matches `comm`, `exe`, `cmdline`, `cwd`, Snap paths, and Flatpak `cgroup` scopes).
  2. **Zero-lag Zsh `preexec` hook** — logs sub-second CLI invocations directly to `live_cmds.log` in pure Zsh (~0 ms overhead).
  3. **Shell history parsing** — reads `~/.zsh_history` (exact timestamps) and `~/.bash_history`.
  4. **Day-1 heuristics** — seeds initial timestamps from `~/.config/`, `~/.cache/`, `~/.local/share/`, and `~/.var/app/`.
- **Disk Size Reporting:** Shows real installed size per app/package/repo with `--sort size`.
- **Safe Package-Manager-Aware Removal:** `app-audit remove` and interactive `app-audit clean` (with optional `fzf` multi-select) run the right uninstaller (`apt purge`, `flatpak uninstall`, `snap remove`, `uv tool uninstall`, `pipx uninstall`, `npm uninstall -g`, or file/repo deletion) after confirmation.
- **Protect / Ignore List:** Hide and protect critical tools from reports and accidental removal.

---

## Requirements

- Linux with Python 3.10+
- `systemd --user` (optional, for background tracking)
- `fzf` (optional, for `app-audit clean --fzf`)

---

## Installation

```bash
git clone https://github.com/<your-username>/app-audit.git ~/app-audit
chmod +x ~/app-audit/app-audit
mkdir -p ~/.local/bin
ln -sf ~/app-audit/app-audit ~/.local/bin/app-audit
```

Ensure `~/.local/bin` is in your `PATH`, then run the initial scan:

```bash
app-audit scan
```

### Enable Background Tracking (`systemd --user`)

Create `~/.config/systemd/user/app-audit.service`:

```ini
[Unit]
Description=app-audit — Environment-agnostic application & CLI tool usage tracker
After=default.target

[Service]
Type=simple
ExecStart=%h/app-audit/app-audit daemon --interval 15
Restart=on-failure
RestartSec=5
Nice=19
IOSchedulingClass=idle

[Install]
WantedBy=default.target
```

Enable and start it:

```bash
systemctl --user daemon-reload
systemctl --user enable --now app-audit.service
```

### Optional: Zero-Lag Zsh CLI Tracking

Add to `~/.zshrc` to log even sub-second CLI commands immediately without spawning Python on every command:

```zsh
_app_audit_preexec() {
  [[ -d "$HOME/app-audit" ]] && print -r -- "${EPOCHSECONDS}\t$1" >>! "$HOME/app-audit/live_cmds.log"
}
autoload -Uz add-zsh-hook
add-zsh-hook preexec _app_audit_preexec
```

Reload your shell (`source ~/.zshrc`).

---

## Usage

```bash
# Show tracker status and source breakdown
app-audit status

# List all apps, longest-unused first
app-audit report

# Show apps unused for 30+ days, sorted by disk size
app-audit report --days 30 --sort size

# Show apps never detected as used
app-audit report --never

# Filter by install source
app-audit report --source flatpak
app-audit report --source apt-cli
app-audit report --source github

# Export machine-readable JSON
app-audit report --days 60 --json

# Interactive cleanup wizard ([r]emove / [i]gnore / [s]kip / [q]uit)
app-audit clean --days 60

# Interactive multi-select cleanup with fzf
app-audit clean --days 60 --fzf

# Remove a specific app/tool/repo (use --dry-run to preview)
app-audit remove nmap --dry-run
app-audit remove vlc

# Protect/ignore an app from reports and cleanup
app-audit ignore <name-or-key>
app-audit unignore <name-or-key>
```

### Supported `--source` Values

`all`, `apt`, `apt-cli`, `flatpak`, `snap`, `uv-tool`, `pipx`, `npm-global`, `local-bin`, `usr-local-bin`, `go-bin`, `cargo-bin`, `pentest-bin`, `github`, `appimage`, `custom`

---

## Example Output

```text
LAST USED                SIZE  SOURCE       DETECTED  RUNS NAME                       TARGET / BINARY
----------------------------------------------------------------------------------------------------------------
3mo (106d) ago         5.7 GB  github       history   0    Hiring_task                /home/user/Hiring_task
1mo (36d) ago        475.4 MB  flatpak      heuristic 0    LibreWolf                  io.gitlab.librewolf-community
3mo (96d) ago        468.3 MB  apt          heuristic 0    Caido                      caido
3mo (105d) ago       139.4 MB  flatpak      heuristic 0    VLC media player           org.videolan.VLC
```

---

## Privacy & Data Storage

All data stays local in `~/app-audit/`:

- `~/app-audit/usage.db` — SQLite database of discovered apps and usage timestamps (gitignored)
- `~/app-audit/live_cmds.log` — transient buffer drained into SQLite by the daemon (gitignored)

---

## Limitations

- **Initial `heuristic` timestamps** are estimates from config/cache directory modification times; accuracy improves automatically as `live` tracking accumulates.
- **Root-owned system services** are filtered out by default so they don't appear as unused, and non-interactive sub-15-second commands (e.g., cron jobs) may run between `/proc` polls.

---

## License

MIT
