# Black & White 2 Multiplayer (Alpha)

An experimental multiplayer mod for **Black & White 2** (Lionhead Studios, 2005) on Windows.

Black & White 2 shipped with a dormant lockstep multiplayer engine. This mod unlocks it, adds an in-game **Multiplayer** menu with built-in hosting and lobby support, and includes a custom two-player land so two players can play head-to-head 1v1.

> **Alpha notice:** This is an early alpha build intended for testing. Expect occasional desyncs or crashes — please report them in the **Issues** tab. Source code is not published yet.

---

## Requirements

- Your own copy of **Black & White 2** on Windows (`white.exe`, unmodded v1.2).
  - The mod verifies the exact game bytes in memory before patching and refuses to patch unsupported builds rather than guessing. It has not been tested with the B&W2 Fan Patch.
- **Both players must have the exact same game files and land.** Because the engine runs in lockstep, any difference between the two installs will cause the games to desync.
- Network connectivity between players on **TCP port `2612`** (LAN, port-forwarding on the host, or a virtual LAN tool such as Radmin VPN, ZeroTier, or Tailscale).

---

## Installation

1. **Install SafeDiscLoader2** (required for retail `white.exe` on modern Windows): download the latest Release from [nckstwrt/SafeDiscLoader2](https://github.com/nckstwrt/SafeDiscLoader2/releases), extract it, and place `version.dll` into your **Black & White 2** folder (beside `white.exe`).
2. **Install Ultimate ASI Loader (32-bit):** download `Ultimate-ASI-Loader.zip` (**32-bit**, not `_x64`) from [ThirteenAG/Ultimate-ASI-Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases), extract it, and place `dinput8.dll` into your **Black & White 2** folder (beside `white.exe`).
3. Download the latest `BW2-Multiplayer-*.zip` from this repository's **[Releases](../../releases)** tab.
4. *(Recommended)* Back up `Data\Art\textures\menuwrapper000.dds` in your Black & White 2 folder if you want to restore the stock main menu bar texture later. Single-player `Scripts\map.txt` is not modified.
5. Extract the contents of `BW2-Multiplayer-*.zip` directly into your **Black & White 2** installation folder (the folder containing `white.exe`), allowing files to overwrite when prompted:
   ```text
   Black & White 2/
   ├── Mana.asi                   (Multiplayer mod)
   ├── Scripts/
   │   ├── multiplayer_map.txt
   │   └── BW2/Land40.chl
   └── Data/
       ├── Art/textures/menuwrapper000.dds
       └── Landscape/BW2/Land40.*
   ```

To uninstall, remove `Mana.asi`, `Mana.ini`, and `Scripts\multiplayer_map.txt` (and restore your backed-up `Data\Art\textures\menuwrapper000.dds`). You can also remove `dinput8.dll` if no other ASI mods use it.

---

## How to Play

1. Launch **Black & White 2** normally (`white.exe`).
2. From the Main Menu, click **Multiplayer**.
3. **Host:**
   - Click **Host** and enter your player name. The game starts a built-in relay server on **TCP port `2612`** and opens the lobby.
   - Share your IP address with the other player (see below for playing over the internet).
4. **Join:**
   - Click **Join**, enter your player name, then enter the host's IP address (e.g. `192.168.1.10`; port `2612` is assumed unless you add `:port`).
5. Once both players appear in the lobby, the host clicks **Start**. Both games will load the two-player land and begin together.

### Playing Over the Internet (VPN vs. Port Forwarding)

> **Security warning:** Do not share your IP address publicly — only play with people you trust. Port forwarding exposes your home IP directly to anyone you give it to, and this alpha mod has no authentication or encryption.

On the same home network (LAN), the host can just share their local IPv4 address (e.g. `192.168.1.10`) and allow `white.exe` through Windows Firewall.

To play over the internet, **only the host** needs to be reachable on **TCP port `2612`** (UDP is not used):

- **Option 1 — Virtual LAN / VPN (easiest, no router setup):** Both players install a mesh VPN / virtual LAN tool such as **Radmin VPN**, **ZeroTier**, or **Tailscale**, join the same network, and the joining player enters the host's virtual LAN IP address.
- **Option 2 — Port Forwarding:** The host forwards **TCP port `2612`** in their router settings to their PC's local IPv4 address, allows `white.exe` through Windows Firewall, and gives the joining player their public IP address.

---

## Configuration (`Mana.ini`)

`Mana.ini` is created automatically beside `Mana.asi` on first launch. Edit it and restart the game to apply changes:

| Key | Default | Description |
|---|---|---|
| `DisableStartLogos` | `1` | Skip the intro logos and idle attract movie (`1` = skip, `0` = play). |
| `Relay` | *(blank)* | Default host address (`host` or `host:port`) when joining. |
| `FixWindowedMode` | `1` | Keeps the window title bar and position when using Ultimate ASI Loader's `wndmode.ini`. |
| `PlayerName` | *(blank)* | Saved automatically once you enter a name in the Multiplayer menu. |

---

## Known Alpha Limitations

- **1v1 (two players) only.**
- **Custom two-player land only:** Uses the bundled 1v1 land (both players start with equal resources and all research unlocked). Campaign lands are not supported.
- **Creatures:** Creature networking is coming soon.

---

## Credits & Dependencies

- Loads via [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) (`dinput8.dll`, 32-bit).
- Retail v1.2 on modern Windows uses [SafeDiscLoader2](https://github.com/nckstwrt/SafeDiscLoader2) (`version.dll`).

---

## Disclaimer

- **Use at your own risk:** This software is provided **"AS IS"**, without warranty of any kind, express or implied. You are responsible for backing up your game files and saves, and for any network configuration (such as port forwarding or VPN setup) you choose to use. To the fullest extent permitted by applicable law, the author is not liable for any damages, data loss, or security issues arising from the use of this mod.
- **No central server or data collection:** Multiplayer connections are made directly between players. This mod contains no telemetry, analytics, or central servers operated by the author.
- **Third-party software:** SafeDiscLoader2 and Ultimate ASI Loader are independent third-party projects governed by their own licences and terms.
- **Unofficial fan mod:** This is a free, non-commercial, fan-made modification and is not affiliated with, endorsed by, or supported by Electronic Arts, Lionhead Studios, or Microsoft. *Black & White 2* and all related trademarks belong to their respective owners. You must own a legitimate copy of the game to use this mod.
