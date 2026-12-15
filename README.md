<p align="center">
  <img src="packaging/icons/hicolor/256x256/apps/io.github.luohoa97.Cordial.png" alt="RokoriCordial" width="160">
</p>

# RokoriCordial — FIX MADE BY VDX (`Discord: @vd5x`)

**RokoriCordial** is a Linux-native Rokori client based on [Cordial](https://github.com/luohoa97/cordial) (`0.34.1`), fixed and packaged by **VDX** (`@vd5x` on Discord). It runs Rokori's Android x86-64 engine natively on Linux via a ported AOSP bionic linker, `libjnivm`, and a GTK4 / libadwaita / WebKitGTK shell — no emulator or VM required.

GPL-3.0-or-later.

---

## What's Fixed in This Fork

- **Rokori Session & Cookie Handling (`RBXSID` + `.ROBLOSECURITY`)**:
  - Recognizes both `RBXSID` and `.ROBLOSECURITY` across `.rokori.com`, `rokori.com`, `www.rokori.com`, `apis.rokori.com`, `auth.rokori.com`, and `assetdelivery.rokori.com`.
  - Automatically hydrates user identity from `https://users.rokori.com/v1/users/authenticated` when cookies are restored or injected, preventing `nobody signed in` on launch.
  - Chunks oversized Secret Service entries (such as large `cf_clearance` tokens) and falls back cleanly to a `0600` profile file if the keyring rejects an item.
- **WebView, COOP, Cloudflare & Passkeys**:
  - Cross-origin popups (Help, external auth, Cloudflare) open without `related-view` opener linkage and recover automatically from `Cross-Origin-Opener-Policy` blocks.
  - Every WebView dialog includes an **Open in Browser** button for Cloudflare Turnstile challenges and WebAuthn passkeys.
  - Includes `--web-login` and `--inject-cookie` CLI flows.
- **Universal Linux Launcher & Browser URI Integration**:
  - Handles `rokori:`, `roblox-player:`, and `roblox:` links out of the box across Chrome, Brave, Firefox, Edge, Vivaldi, Opera, and Chromium.
  - Includes [`./run.sh`](run.sh) for automatic dependency detection/installation, `.desktop` + XDG MIME registration, FUSE-less AppImage fallback, and clean log filtering.

---

## Quick Start (Prebuilt AppImage)

Download `RokOri_fix_vdx.AppImage` (and optionally `run.sh`) from the **Releases** page:

```bash
chmod +x RokOri_fix_vdx.AppImage
./RokOri_fix_vdx.AppImage
```

Or launch using the included [`run.sh`](run.sh) helper:

```bash
chmod +x run.sh
./run.sh --install-deps       # Install runtime dependencies for your distro
./run.sh --register-handlers  # Register rokori:, roblox-player:, roblox: URI handlers
./run.sh                      # Launch RokoriCordial
```

On first launch, `RokOri_fix_vdx.AppImage` automatically checks/installs missing runtime dependencies, prints `FIX MADE BY VDX (Discord: @vd5x)`, and registers `~/.local/share/applications/io.github.luohoa97.Cordial.desktop` plus XDG MIME handlers (`rokori:`, `roblox-player:`, `roblox:`). If FUSE is unavailable on your system, run with `APPIMAGE_EXTRACT_AND_RUN=1 ./RokOri_fix_vdx.AppImage` or use `./run.sh`.

---

## Install Dependencies by Distro

`./run.sh --install-deps` detects your package manager automatically. If you prefer to install packages manually:

### Debian / Ubuntu / Linux Mint / Pop!_OS (`apt`)

```bash
sudo apt-get update
sudo apt-get install -y \
  libsecret-1-0 libsecret-tools \
  libgtk-4-1 libadwaita-1-0 libwebkitgtk-6.0-4 \
  libvulkan1 mesa-vulkan-drivers libegl1 libgl1 \
  xdg-utils desktop-file-utils curl jq python3 fuse3
```

### Fedora / RHEL / Nobara (`dnf`)

```bash
sudo dnf install -y \
  libsecret \
  gtk4 libadwaita webkitgtk6.0 \
  vulkan-loader mesa-vulkan-drivers mesa-libEGL mesa-libGL \
  xdg-utils desktop-file-utils curl jq python3 fuse fuse-libs
```

### Arch Linux / CachyOS / EndeavourOS / SteamOS (`pacman`)

```bash
sudo pacman -Sy --needed \
  libsecret \
  gtk4 libadwaita webkitgtk-6.0 \
  vulkan-icd-loader mesa libglvnd \
  pipewire libpulse bubblewrap xdg-dbus-proxy \
  xdg-utils desktop-file-utils curl jq python fuse2
```

### Gentoo (`emerge`)

```bash
sudo emerge --noreplace \
  app-crypt/libsecret gui-libs/gtk gui-libs/libadwaita net-libs/webkit-gtk \
  media-libs/vulkan-loader media-libs/mesa media-video/pipewire \
  sys-apps/bubblewrap sys-apps/xdg-dbus-proxy \
  x11-misc/xdg-utils dev-util/desktop-file-utils net-misc/curl app-misc/jq sys-fs/fuse
```

### openSUSE (`zypper`)

```bash
sudo zypper install -y \
  libsecret-1-0 libsecret-tools \
  gtk4 libadwaita-1-0 libwebkitgtk-6_0-4 \
  libvulkan1 Mesa-vulkan-drivers \
  xdg-utils desktop-file-utils curl jq python3 fuse
```

### Alpine Linux (`apk`)

```bash
sudo apk add \
  libsecret gtk4.0 libadwaita webkit2gtk-6.0 \
  vulkan-loader xdg-utils desktop-file-utils curl jq python3 fuse
```

---

## Signing In & CLI Options

If Cloudflare Turnstile or WebAuthn passkeys prevent signing in inside the embedded WebView:

1. **Standalone WebView Login**:
   ```bash
   ./run.sh --web-login
   ```
2. **Cookie Injection (from your regular browser)**:
   Copy your `RBXSID` (and optionally `.ROBLOSECURITY` / `cf_clearance`) cookie from browser DevTools and inject it:
   ```bash
   ./run.sh --inject-cookie "RBXSID=<value>; .ROBLOSECURITY=<value>"
   ```
   Or pipe via stdin to avoid shell history:
   ```bash
   printf 'RBXSID=...\n' | ./run.sh --inject-cookie -
   ```

Useful `./run.sh` flags:
- `./run.sh --doctor` — Check display, GPU/Vulkan, audio, keyring, and Rokori build status.
- `./run.sh --clean-logs` — Filter noisy `Fontconfig warning:` lines.
- `./run.sh --profile P2 --play --place-id 1818` — Launch a specific profile directly into a place.

---

## Distribution & Source Availability

RokoriCordial is **closed-source** and distributed exclusively as a prebuilt universal Linux AppImage via GitHub Releases (built against `glibc 2.39` to run across Debian, Ubuntu, Fedora, RedHat/RHEL, Arch, Gentoo, openSUSE, and Alpine). Building from source is not supported.

---

## Troubleshooting

- **Browser Play button does not launch RokoriCordial**: Run `./run.sh --register-handlers` and verify with:
  ```bash
  xdg-mime query default x-scheme-handler/rokori
  xdg-mime query default x-scheme-handler/roblox-player
  ```
- **AppImage won't start without FUSE**: Run `APPIMAGE_EXTRACT_AND_RUN=1 ./RokOri_fix_vdx.AppImage` or launch via `./run.sh`.
- **Diagnostics**: Run `./run.sh --doctor` or `./run.sh --diagnostics`.
