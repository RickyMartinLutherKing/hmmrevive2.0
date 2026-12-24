<div align="center">

# HMM Revive 2.0

**Play *Heavy Metal Machines* again — Cloud Rooms (SP-XXXX), LAN/VPN, Classic 2021 / 2017 / 2016 Builds, Mods 2.0, Replays with Chat & Emotes, 3D Map Editor & More.**

[![Latest Release](https://img.shields.io/github/v/release/RickyMartinLutherKing/hmmrevive2.0?color=f59e0b&label=release&style=for-the-badge)](https://github.com/RickyMartinLutherKing/hmmrevive2.0/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-2563eb?style=for-the-badge)](#requirements)
[![Cloud Server](https://img.shields.io/badge/Cloud%20SP-Online%20Relay%20%2B%20P2P-16a34a?style=for-the-badge)](#cloud-rooms--lanvpn)
[![Discord](https://img.shields.io/badge/Discord-Metal%20City%20BR-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/abJ3sMm5AF)

**[🇧🇷 Leia em Português (LEIA-ME.md)](LEIA-ME.md)** · **[⬇️ Download Latest Release](https://github.com/RickyMartinLutherKing/hmmrevive2.0/releases/latest)** · **[💬 Join Metal City BR Discord](https://discord.gg/abJ3sMm5AF)** · **[🛠️ Build Mods & Cars with AI](#create-your-own-mods--cars-with-ai)**

</div>

---

## About

**HMM Revive 2.0** brings *Heavy Metal Machines* back to life on private community servers — free and unofficial.  
It does **not** redistribute copyrighted game files: it creates a safe, isolated copy inside `.\instance` using **your own** Heavy Metal Machines install, keeping your original Steam folder 100% untouched.

---

## Highlights (v2.0.8.8)

| Feature | Description |
| --- | --- |
| **☁️ Cloud Rooms (`SP-XXXX`) + Auto P2P** | Dedicated São Paulo relay with automatic per-player UDP hole-punching — no VPN needed. Verified across **2021, Sep 2017, and Oct 2016** (remote `clockSync` fixed). |
| **🔒 Password ≠ Hide Room** | Password-protected rooms **stay visible** in *Play → Matches* with a lock icon (`🔒 password`) by default. Check **Hide room** only for `SP-XXXX` code-only entry. Hosts also see **Your lobby** at the top of *Matches*. |
| **🔄 Live Lobby Sync** | `/car` swaps, human skins, and every bot's live **name, car & skin** sync automatically to the lobby during a match. |
| **🎥 Replays (`.hmm`) with Emotes & Chat** | Fixed emote playback in HORTA replays (works even on older `.hmm` files), plus newly recorded replays save and replay **in-game chat** (All/Team tags + team colors) and `/car` swaps. |
| **🕰️ Classic 2021, Sep 2017 & Oct 2016** | Play 2021 car variants **side by side** with current cars, plus optional **Sep 2017** (FPS/fullscreen fixed) and **Oct 2016** (20 FPS cap fixed, optional WASD steering) builds. |
| **🧩 Optional External Custom Cars** | The core build stays 100% clean, official, and lag-free. Custom cars are supported strictly as **optional external mods** dropped into `custom_cars\`. |
| **🚫 Host Car Filters & Bans** | Toggle current cars, 2021 cars, and custom cars, and ban specific cars across Draft, `/car`, and bots. |
| **👀 10 Spectator Slots & Team Swap** | Watch live matches with up to 10 spectators, or swap teams / take over bots mid-match (reconnect visibility fixed after `/car` + team switch). |
| **🗺️ 3D Map Editor** | Customize arenas with native HMM assets using `HMM_Mapa_Editor.exe` (`custom_maps\`), opening cleanly in the foreground. |
| **🤖 Insane Bots & Solo Practice** | Reworked A* Insane AI, configurable bot catch-up (`0%` default), and Solo mode with 0 enemy bots. |
| **🎨 Mods 2.0 & FastDL** | Standalone skins, per-skin FMOD engine/ability SFX, isolated VFX (`palette_v1`), loading cards, PNG sprays & SHA-256 auto-sync. |
| **💬 Launcher UX & Discord** | Built-in **Metal City BR** Discord button in the top bar & Help card, updated 2.0 Help/FAQ, clean room-exit prompt, version rollback, and 1-click SHA-256 GitHub updates. |

---

## Requirements

1. **Heavy Metal Machines** installed via Steam (or a local copy of the game folder). Steam does **not** need to be running.
2. **Optional VPN** *(only needed if joining a friend's PC-hosted lobby — not needed for Cloud Rooms, home LAN, or Solo)*:
   - [Radmin VPN](https://www.radmin-vpn.com) *(easiest)*
   - [Tailscale](https://tailscale.com/download)
   - [ZeroTier](https://www.zerotier.com)

---

## Installation

### Option A — Windows Installer *(Recommended)*
1. Download **`HMM-Revive-Setup-2.0.8.8.exe`** from the [Releases](https://github.com/RickyMartinLutherKing/hmmrevive2.0/releases/latest) page.
2. Run the installer:
   - Automatically detects your Steam install and any existing HMM Revive folder (clean upgrade without losing settings or mods).
   - Creates a Desktop shortcut and offers optional initial setup (nickname, emotes, preferences).
   - Always choose a simple path **without accents or special characters** (e.g. `C:\HMM-Revive`).

### Option B — Portable Archive (`.zip`)
1. Download **`HMM-Revive-2.0.8.8.zip`** and extract it to a plain path like `C:\HMM-Revive`.
   > **Important:** If your Windows username contains accents (e.g. `João`), do **not** run from `Downloads` or `Desktop` — Unity may close on launch.
2. Double-click **`HMM-Revive.exe`**. On first run it creates an isolated copy in `.\instance` without touching Steam.

The launcher opens in **windowed mode** by default. Closing it while inside a room asks whether you want to leave the room and exit completely so no background process stays open.

---

## Cloud Rooms & LAN/VPN

- **Cloud Rooms (`SP-XXXX`):** Create or join directly from **Host / Play** — no Radmin or port forwarding needed. Works for **2021**, **Sep 2017**, and **Oct 2016**. If a player's router allows direct P2P, packets flow peer-to-peer; otherwise they automatically route through the São Paulo relay in the same match.
- **Password vs. Hide Room:** Check **Require password** to protect your room while keeping it visible in *Matches* (`🔒 password`). Check **Hide room** only when you want code-only entry via `SP-XXXX`.
- **Local PC Hosting:** Click **"Set up firewall"** once in the Host tab to open:
  - Game port: `UDP 9696`
  - Lobby ports: `TCP 9697` / `UDP 9697`
- **Tailscale ACL snippet** *(if using Tailscale share)*:
  ```json
  "grants": [
    { "src": ["autogroup:member"], "dst": ["*"], "ip": ["*"] },
    { "src": ["autogroup:shared"], "dst": ["*"], "ip": ["udp:9696", "tcp:9697", "udp:9697"] }
  ]
  ```

---

## Lobby Features

- **Simple vs. Custom Room:** Rooms start streamlined (Arena, Bots, Auto-start). Toggle **Custom room** to unlock all advanced rules.
- **Arena & Match Rules:** Santa God Arena, Metal God Arena 2021, optional **Own-Goal Protection** on all maps, Points to win, Respawn Time (`0–15s`), Starting Grid (`#1–#4`), Heal Orbs toggle, Ball Speed (`0.5x–3.0x`), optional **2017 Mode**, Out-of-Combat Auto-Repair, and full Match Presets (save/copy/paste).
- **Per-Skill Balance:** Exact global/individual cooldowns, numeric damage & heal tuning, and car stat sliders.
- **Tournament Draft:** Full-screen pick & ban with ban suggestions, position/car swaps, and role-balanced bot autofill.
- **Custom Teams & Sprays:** Custom Team Name, Tag, and Logo for Blue & Red teams, plus PNG Custom Sprays (`F1–F3`, `F9`, or `/spray`).
- **Discord Rich Presence:** Displays current build, arena, mode, and room on your Discord profile.

---

## In-Game Chat Commands

| Command | Action |
| --- | --- |
| `/cars` | List all available cars |
| `/car <name>` | Switch car (applies on death or between rounds; syncs live to lobby) |
| `/skins` | List skins for your current car |
| `/skin <number/name>` | Switch skin (applies on death or between rounds; syncs live to lobby) |
| `/ballspeed` | Show current ball speed |
| `/ballspeed <value>` | *(Host)* Change ball speed live (e.g. `/ballspeed 1.5`) |
| `/sprays` | List available sprays (or `/sprays <filter>`) |
| `/spray <name/number>` | Switch equipped spray live in match |

---

## Mods 2.0 & Optional Custom Cars

### Installing a Mod
1. **Via Launcher *(Recommended)*:** Open **Mods** → **Import Package (`.zip`)**.
2. **Via FastDL:** Join a friend's lobby with active mods and click **Sync** on the banner (automatic SHA-256 verification).
3. **Manual:** Drop a mod folder (with `mod.json`) into `custom_mods\`, refresh in **Mods**, and click **Apply Mods**.

### Installing an Optional Custom Car
- Custom cars are **not** bundled into the official core in v2.0.8.8.
- Drop any compatible car folder (containing `car.json`) into `custom_cars\`.
- The launcher verifies which players in the lobby have each custom car before starting the match. *(For security, FastDL never auto-downloads external `.dll` files.)*

---

## Create Your Own Mods & Cars with AI

Every release includes ready-to-use AI rules, guides, and templates so coding assistants (**Antigravity, Claude Code, Cursor, Codex**, etc.) build clean, lag-free, update-safe content:

- **`AGENTS.md` & `CLAUDE.md`** *(root)* — Mandatory rules for shadows, team colors, zero-GC performance, respawn safety, HUD guards, and forbidden files.
- **`Create_Mods_With_AI\`**:
  - `GUIA_CRIAR_CARROS_COM_IA_PT-BR.md` — New playable cars guide (`IDs 24..199`, `car.json`, `OnBotTick`)
  - `GUIDE_CREATE_MODS_WITH_AI_EN.md` / `GUIA_CRIAR_MODS_COM_IA_PT-BR.md` — Skins, FMOD audio, VFX & loading cards
  - `PROMPT_AI_EN.txt` / `PROMPT_IA_PT-BR.txt` — Ready-to-paste master prompts
  - `car_template.json`, `mod_template.json`, `audio_config_template.json`, `vfx_palette_template.txt`

> **Golden Rule:** Never modify `HmmRevive.dll`, `HMM-Revive.exe`, `Patcher.exe`, `skins.txt`, shared `*_content.hmm` / `.bank` files, or your Steam folder.

---

## Troubleshooting & Logs

- **Game closes right on launch?** Move the folder to a path with **no accents** (e.g. `C:\HMM-Revive`).
- **Friends can't join a local lobby?** Click **"Set up firewall"** on Host and confirm everyone is on the same VPN (or use a Cloud Room).
- **Mod didn't show up?** Make sure the toggle is ON in **Mods**, close the game, and click **Apply Mods**.
- **Need help or found a bug?** Join **[Metal City BR on Discord](https://discord.gg/abJ3sMm5AF)** and share your launcher version along with:
  - `launcher-settings.log`
  - `instance\hmmrevive-client-*.log` *(newest file)*
  - `instance\hmmrevive-server-9696.log` & `instance\server_unity_9696.log` *(host)*

---

<div align="center">
  <sub>Community revival project — unaffiliated with Hoplon Infotainment or Steam. All original game assets belong to their respective owners.</sub>
</div>
