# 🟣 Jani's Arch Linux — GNOME Edition

> **Full GNOME. Fast. Cool-and-quiet.** A fully reproducible Arch Linux + GNOME desktop setup, built for daily creative work (video editing, TTS, YouTube) on modest hardware.

---

## ✨ Overview

A pure, unadulterated **FULL GNOME** setup on Arch Linux. 

- ❌ No bloat, no snaps, no Ubuntu patches.
- ✅ Full GNOME (shell + extras, complete app set).
- ✅ Tuned for cool thermals, fast performance, and daily productivity.

GNOME on Arch feels **noticeably faster than Ubuntu's GNOME** — newer libraries, native Wayland, plus custom `auto-cpufreq` tuning keeps thermals low.

---

## 🎯 Philosophy

| Principle | Meaning |
|-----------|---------|
| **Only what I use** | No bloat, no leftover packages, no "just in case" installs |
| **Cool & quiet** | `auto-cpufreq` (powersave + turbo never) keeps the CPU cold and fan silent |
| **Fast** | GNOME on Wayland + tuned kernel + hardware video encode |
| **Reproducible** | One script rebuilds the whole machine on any laptop |

---

## 💻 Hardware Target

- **CPU:** Intel Core i7 (8 threads)
- **GPU:** Intel UHD Graphics 
- **RAM:** 16 GB + 16 GB swapfile
- **Storage:** NVMe SSD

---

## 🧰 What's Inside

| Area | Choice |
|------|--------|
| **Desktop** | `gnome` + `gnome-extra` (full app set) |
| **Login** | `gdm` (GNOME native Wayland/X11 greeter) |
| **Portals** | `xdg-desktop-portal-gnome` + `xdg-desktop-portal-gtk` |
| **File Manager** | Nautilus (built into `gnome` group) |
| **Editor** | GNOME Text Editor (built into `gnome-extra`) |
| **Terminal** | `gnome-terminal` (default) + Alacritty + Kitty |
| **Browser** | Google Chrome (AUR) + Gemini flags + system titlebar |
| **Screenshot** | `gnome-screenshot` (via `gnome-extra`) |
| **System Monitor** | `btop` (TUI) + `gnome-system-monitor` (GUI) |
| **Archive** | `file-roller` |
| **Image Viewer** | `gThumb` |
| **Backends** | `gvfs`, `gvfs-mtp`, `ffmpegthumbnailer` |
| **Theme / Icons** | Native `gsettings` → dark + Papirus |
| **Secrets** | `gnome-keyring` + `libsecret` (auto-unlock via PAM) |
| **Audio** | PipeWire + ALSA 100% + Auto-Mute OFF (permanent) |
| **Firewall** | UFW (deny in / allow out) + GUFW GUI |
| **Thermals** | `auto-cpufreq` (powersave, turbo never) |
| **Video** | Mesa + `intel-media-driver` + VAAPI (`mpv` hwdec, Shotcut `h264_vaapi`) |
| **Network** | NetworkManager + Wi-Fi powersave OFF + Cloudflare / Google DNS |
| **AUR Helper** | `yay` |
| **CLI Agent** | OpenCode |
| **Disk Utility** | `gnome-disks` (via `gnome-extra`) |
| **Tweaks** | `gnome-tweaks` (customise fonts, themes, extensions) |

---

## 🚀 Installation

### Prerequisites

1. Install Arch Linux base using `archinstall` — choose **Minimal (No DE)** profile.
2. Boot, connect to Wi-Fi.

### One-Command Setup

~~~bash
curl -fsSL https://raw.githubusercontent.com/Dua1432/arch-minimal-gnome-setup/refs/heads/main/arch-minimal-gnome-setup.sh -o setup.sh && bash setup.sh
~~~

The script will:
- Update the system
- Install FULL GNOME + all utilities
- Configure thermals, audio, firewall, DNS, swap, Chrome, terminals
- Reboot automatically into `gdm`

> **⚠️ Important:** Run with `bash setup.sh` (NOT `sudo bash setup.sh`). The script uses `sudo` internally where needed. Running it as root will break `makepkg` (yay install) and user-level configs.

### 🔄 Re-running After a Timeout or Crash

The entire script is **idempotent** — every `pacman -S` uses `--needed`, every config write checks before overwriting. If the script was interrupted (network timeout, laptop sleep, Ctrl+C), you have two safe options:

**Option A — File downloaded completely, script crashed halfway:**
~~~bash
bash setup.sh
~~~
Just re-run. It will skip already-installed packages and pick up where it left off. No re-download needed.

**Option B — File is partial or corrupted (rare, but happens on flaky Wi-Fi):**
~~~bash
rm setup.sh
curl -fsSL https://raw.githubusercontent.com/Dua1432/arch-minimal-gnome-setup/refs/heads/main/arch-minimal-gnome-setup.sh -o setup.sh && bash setup.sh
~~~
Delete and re-fetch. Still safe — even a partially-configured system will cleanly finish.

**How to tell:** If `bash setup.sh` fails immediately with a syntax error or "file not found" before doing anything, it's corrupted → use Option B. If it runs partway and then stops mid-step → use Option A.

### Post-Install

1. Log in via **GDM** → GNOME session starts.
2. **Chrome:** Gemini side panel + native titlebar already configured.
3. **Audio:** 100% volume + Auto-Mute disabled — persists across reboots.
4. **Shotcut:** Use `h264_vaapi` (hardware encode) for cool, fast renders.
5. **Thermals:** Verify with `auto-cpufreq --stats` (expect ~40 °C idle, fan 0 RPM).

---

## 📝 Customization Notes
* **Username:** The script targets the user `huzidua` for group permissions and config paths (`~/.config/`). If you use a different username, replace `huzidua` in `setup.sh` before running.
* **Terminal Copy/Paste Shortcuts:** Both **Alacritty** (`~/.config/alacritty/alacritty.toml`) and **Kitty** (`~/.config/kitty/kitty.conf`) are configured to use `Shift + C` for Copy and `Shift + V` for Paste. If you prefer standard `Ctrl + Shift + C/V` shortcuts, simply edit those two config files after installation.
* **CPU Turbo:** `auto-cpufreq` sets `turbo = never` on both battery and charger to keep temperatures low. You can change `turbo = auto` under `[charger]` in `/etc/auto-cpufreq.conf` if you want maximum boost clocks while plugged in.

---
## 📝 Notes

- **Pure GNOME environment** — greeter is `gdm`, no conflicting desktop environments.
- Secrets use `gnome-keyring` (auto-unlocks via PAM at login — no extra agent needed on GNOME).
- Icons default to **Papirus**; switch to Adwaita in `gnome-tweaks` if preferred.
- Swap is **filesystem-aware** (`ext4` fallocate / `btrfs` mkswapfile) and idempotent.
- `turbo = never` in `auto-cpufreq.conf` — intentional choice for cool, quiet operation. Accept slightly longer render times in exchange for silence and thermals.
- `gnome-extra` pulls the full default app set (calculator, calendar, clocks, weather, maps, music, disks, tweaks, etc.) — same "everything just works" feel as Ubuntu.

---

## 📄 License

Personal setup script — use / adapt freely.
