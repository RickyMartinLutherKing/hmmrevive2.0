HMM REVIVE 2.0 — COMPLETE GUIDE (ENGLISH)
========================================================================
Play Heavy Metal Machines again on private local servers (LAN/VPN) or
in the cloud — now featuring Independent Mods 2.0, FastDL auto-sync,
per-skin exclusive engine & gadget audio, isolated per-skin ability VFX,
custom teams, tournament draft, and more! Free, private, and unofficial.

(Versão em Português Brasil: veja LEIA-ME.txt)
(Want to build your own mods using AI? Open folder: Create_Mods_With_AI\)


========================================================================
1. WHAT IS HMM REVIVE 2.0 & REQUIREMENTS
========================================================================
This kit does NOT contain copyrighted game files; it creates a safe,
isolated copy in .\instance from YOUR own Heavy Metal Machines install,
leaving your original Steam folder 100% untouched.

What everyone needs:
  1. Heavy Metal Machines installed via Steam (or a local copy of the
     game folder anywhere on your PC). Steam does NOT need to be open.
  2. To reach a friend's PC-hosted lobby (LAN/VPN):
     - Radmin VPN (https://www.radmin-vpn.com — easiest and most stable)
     - Tailscale (https://tailscale.com/download)
     - ZeroTier (https://www.zerotier.com)
     (On the same home LAN or when using Cloud Rooms, no VPN is needed.)


========================================================================
2. STEP-BY-STEP INSTALLATION
========================================================================
  1. Extract the HMM Revive 2.0 folder to a path WITHOUT accents or
     special characters — for example:
         C:\HMM-Revive
     IMPORTANT: If your Windows username contains accents (e.g. João),
     do NOT run the kit from Downloads/Desktop or Unity may crash on
     launch. Place it near the drive root (C:\), ideally on the same
     drive as your game install.

  2. Double-click HMM-Revive.exe.
     - On first launch, it automatically finds your Steam game and sets
       up an isolated modified copy inside .\instance (never modifying
       your original Steam files).
     - If your game is in a custom folder, click "Choose game folder"
       and select HMM.exe.

  3. The HMM Revive 2.0 web interface opens automatically in your
     browser (http://127.0.0.1:9690).
     - Keep the black HMM-Revive.exe console window open while playing;
       close it when you want to shut down the launcher.


========================================================================
3. HMM REVIVE 2.0 FEATURES
========================================================================

[A] PLAY
  - Auto-discovers open lobbies on your LAN / VPN / Cloud.
  - Join by host IP address (e.g. 26.x.y.z on Radmin) or Cloud room
    code (e.g. a1b2c3) with optional password support.
  - Direct Connect fallback for legacy servers and relay addresses.

[B] HOST (Local PC or Cloud)
  - Local PC Hosting:
      * One-click "Set up firewall" button (requests admin once) to
        automatically open:
          - Game port:  UDP 9696
          - Lobby port: TCP 9697 and UDP 9697
      * Works seamlessly with Radmin VPN, Tailscale, and ZeroTier.
  - Cloud Rooms (no VPN, no need to leave a host PC running):
      * Requires an invite key from the cloud maintainer (saved once).
      * Pick region (Brazil, US, or Europe), visibility (Public or
        Code-only), and optional password.
      * Automatically shuts down after everyone leaves or after 3 hours.

[C] LOBBY & MATCH SETTINGS
  - Pick Team (Blue / Red), Car, and Skin (with live preview thumbnails
    for both official and custom standalone skins).
  - Match Presets: save, load, delete, copy, and paste rule presets.
  - Arena selector, Points to win, Ability Cooldowns, and Ball Speed
    (0.5x to 3.0x — also changeable mid-match).
  - Custom Car Stats balance tuning (acceleration, max HP, damage,
    charge, EP regen).
  - Custom Teams (NEW in 2.0):
      * Customize Team Name, Tag (up to 5 chars), and Team Logo/Emblem
        for both Blue Team and Red Team!
  - Configurable Bots per team (count, difficulty, and cars).
  - Tournament Mode:
      * Full-screen MOBA-style Draft (pick & ban phase with ban
        suggestions, position swaps, and car swaps).
      * 2 Spectator Seats ("Watch") with full spectator camera, able to
        join even while a match is already in progress.
  - Built-in lobby chat + Ready system with automatic game launch and
    automatic return to lobby for rematches.

[D] IN-GAME CHAT COMMANDS
  - /cars                -> Lists all available cars.
  - /car <name>          -> Switches your car (applied on death or between rounds).
  - /skins               -> Lists available skins for your current car.
  - /skin <number/name>  -> Switches your skin (applied on death or between rounds).
  - /ballspeed           -> Displays current ball speed.
  - /ballspeed <value>   -> (Host) Changes ball speed (e.g. /ballspeed 1.5).

[E] SETTINGS
  - Player name, default car/skin, Emotes, Effects (takeoff, respawn,
    kill, score), and Sprays with preview.
  - Resolution, Fullscreen, and Language toggle (English / PT-BR).
  - Multiple game copies support (including the experimental September
    2017 build under Settings > Game copies).

[F] MODS 2.0 & FASTDL SYSTEM (NEW IN 2.0!)
  - 100% Independent (Standalone) Skins:
      * Custom skins register as brand-new selectable skins for their
        car WITHOUT overwriting or breaking any original game skin!
      * Supports custom preview thumbnails (320x206) in the launcher.
  - Exclusive Per-Skin Audio (never touches shared .bank files!):
      * engine_sfx\: dynamic FMOD Core custom engine audio (startup,
        idle, gear shifts, and limiter) played ONLY for cars equipped
        with that skin.
      * gadget_sfx\: exclusive per-ability sound effects
        (g0.wav = Weapon 1, g1.wav = Weapon 2, g2.wav = Weapon 3,
        boost.wav = Boost/Nitro) with distance-based spatial rolloff
        so allies and enemies hear it too.
  - Isolated Per-Skin Ability VFX:
      * Runtime cloning via SkinHubMasterVFX — custom skins can have
        unique projectiles, 3D meshes, or custom skill colors without
        ever affecting vanilla cars or ally-blue team indicators.
  - Automatic Lobby FastDL Sync:
      * When joining a lobby with active mods, the launcher detects
        missing mods, displays a sync banner in the lobby, and lets you
        download or share mods with SHA-256 verification in one click!
  - One-Click Restore:
      * Original files are backed up in backup_skins_originais\ and
        backup_sounds_originais\. Click "Restore Originals" on the Mods
        tab anytime to revert cleanly.


========================================================================
4. HOW TO INSTALL A MOD IN HMM REVIVE 2.0
========================================================================
There are 4 easy ways to install mods (skins, sounds, or full packs):

METHOD 1 — Import .ZIP Package via Launcher (RECOMMENDED)
  1. Open HMM-Revive.exe and go to the "Mods" tab.
  2. Click "Import Package (.zip)".
  3. Select the downloaded mod .zip file.
  4. The launcher automatically unpacks it into custom_mods\<ModId>\,
     enables it, and applies it cleanly!

METHOD 2 — Manual Folder or ZIP Drop
  1. Copy the mod folder (containing mod.json, skins\, etc.) or the
     .zip file directly into:
         custom_mods\
  2. Open the "Mods" tab in the launcher, click "Refresh", and click
     "Apply Mods".
  3. To temporarily disable a mod without deleting it, simply flip the
     toggle switch on its card.

METHOD 3 — Automatic FastDL Sync Inside a Lobby
  1. Join a friend's lobby that has custom mods enabled.
  2. A sync banner appears at the top of the lobby showing which mods
     (and total MB) you are missing.
  3. Click Sync/Download — the launcher downloads every file with
     SHA-256 integrity checks, enables them, and applies everything
     automatically so everyone sees and hears the same mods!
  4. You can also share your own installed mods with the lobby from the
     same banner.

METHOD 4 — Loose Files (.hmm / .wav / .bank)
  - For quick testing, use "Import Skin" / "Import Sound" on the Mods
    tab, or drop loose files directly into:
      * custom_mods\skins\   (loose .hmm files)
      * custom_mods\sounds\  (loose .bank or .wav files)
  - Then click "Apply Mods".
  - Note: For full custom mods, always prefer the standalone folder
    format under custom_mods\<ModId>\ with mod.json.


========================================================================
5. WANT TO CREATE YOUR OWN MODS USING AI?
========================================================================
We included a dedicated folder with the complete technical guide and
ready-to-use copy-paste prompts for AI coding assistants (Antigravity,
Claude Code, Cursor, Codex, etc.):

    Open folder: Create_Mods_With_AI\
      - GUIDE_CREATE_MODS_WITH_AI_EN.md  (Full English guide)
      - PROMPT_AI_EN.txt                 (Copy-paste AI prompt in EN)
      - mod_template.json                (Official mod.json template)
      - GUIA_CRIAR_MODS_COM_IA_PT-BR.md  (Portuguese guide)
      - PROMPT_IA_PT-BR.txt              (Portuguese copy-paste prompt)


========================================================================
6. VPN SETUP FOR LOCAL PC HOSTING
========================================================================
  - Radmin VPN:
      Network > Create network (name + password), then share with
      players (Network > Join existing network). Your lobby address is
      your 26.x.y.z Radmin IP.
  - Tailscale:
      Share your PC at https://login.tailscale.com/admin/machines
      ("..." menu > Share...) and restrict ports in ACLs (grants):
          "grants": [
              { "src": ["autogroup:member"], "dst": ["*"], "ip": ["*"] },
              { "src": ["autogroup:shared"], "dst": ["*"], "ip": ["udp:9696", "tcp:9697", "udp:9697"] }
          ]
  - ZeroTier:
      Players join your network ID and you authorize each member in the
      ZeroTier admin dashboard.

  - Legacy script mode (.bat):
      host.bat opens a server via menu, play.bat joins a server,
      stop.bat stops both. (Everything is already built into the 2.0 UI.)


========================================================================
7. TROUBLESHOOTING & LOGS
========================================================================
  - Game crashes right on launch?
      Make sure the kit folder path has NO accents or special characters
      (e.g. move it to C:\HMM-Revive).
  - Friends cannot join your local lobby?
      Click "Set up firewall" on the Host tab and confirm everyone is
      connected to the same VPN network (Radmin/Tailscale/ZeroTier).
  - Custom skin or sound not showing up?
      Open the Mods tab, make sure the mod toggle is ON, close the game,
      and click "Apply Mods".
  - Reporting a bug?
      Include the version shown at the top of HMM-Revive and attach:
        * launcher-settings.log
        * instance\hmmrevive-client-*.log  (players — newest file)
        * instance\hmmrevive-server-9696.log and instance\server_unity_9696.log (host)
