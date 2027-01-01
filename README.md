> [!IMPORTANT]
> **CS:GO VR · PORTABLE LAUNCHER R112**
>
> **[Download CS:GO VR Launcher (.exe)](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r112/CSGO_VR_Launcher_R112.exe)** · [Mod package (ZIP)](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r112/CSGO_VR_R112.zip) · [Release notes](https://github.com/Monsterdeadwood/CSGOVR/releases/tag/csgo-vr-r112)
>
> Run the EXE to open the launcher. It searches Steam libraries and remembers your chosen CS:GO Legacy folder. Use **Browse** if needed, select **csgo.exe** and play. Weather tools and their Python runtime are included.
>
> **SIEGE VR → Get launcher** downloads the latest [Siege VR launcher](https://github.com/Monsterdeadwood/SiegeVR/releases/latest) and verifies the file. The package also includes launcher 1.2.57 in `extras`.
>
> **New in R112.** Tap **Grip** to keep your support hand on the gun through recoil, adjust each weapon from your wrist and save servers by IP. [Controls and playtest notes](https://github.com/Monsterdeadwood/CSGOVR/releases/tag/csgo-vr-r112).
>
> **[Join Flat2VR Discord](https://discord.gg/P4q9zt7ek)** · **[Open the CS:GO VR thread](https://discord.com/channels/747967102895390741/1561970983575887952)**

<p align="center">
  <img src="assets/vr-banner.png" alt="NOVA · Counter-Strike: Global Offensive (Legacy) VR" width="710">
</p>

## Launcher

[![CS:GO VR Portable Launcher R103 with the game-folder field and Browse button](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r103/CSGO_VR_Launcher_R103.png)](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r103/CSGO_VR_Launcher_R103.png)

The window and taskbar use the CS:GO icon and a separate Windows app identity.

Keep the EXE wherever you want. It opens the launcher directly, including when a game folder has not been selected yet. **Browse** selects the game; **Use folder** also accepts a pasted folder path or a path to **csgo.exe**. Maps and modes load from the selected game, and the same path is used when you play.

**Required GitHub updates:** the launcher checks on startup and immediately before Play. If a new launcher or VR package is available, it downloads and verifies the update automatically, then restarts. Play stays blocked until the check and any required update succeed. If the check or download fails, use **Check updates / Retry**.

Choose a bot match, host a room, join by IP or open **Servers** to find compatible community servers. Set per-eye resolution, antialiasing, FSR and controller options from the launcher.

<a name="features"></a>

## Features

**6DoF head tracking · Left- or right-hand aiming · Two-handed weapons · Optional manual magazine reloads · Dual Berettas · Haptic recoil**

### <img src="assets/feature-icons/fire.png" width="20" height="20" alt=""> Aim with either hand and steady your weapon with both

Enable **Two-hand grip** and **Virtual Gripping**. Put your support hand on the handguard and tap **Grip** to lock it through recoil. Tap again to release. Move away and back to resume automatic support. With **Virtual Gripping** off, hold **Grip** to keep supporting the weapon.

### <img src="assets/feature-icons/aim.png" width="20" height="20" alt=""> Aim each Dual Beretta independently and use the original optics

Each pistol follows its own tracked hand. Bring a supported optic up to your eye and line up your shot.

### <img src="assets/feature-icons/inventory.png" width="20" height="20" alt=""> Reload with a magazine from your belt

With manual magazines enabled, press **X** to eject the magazine. Grab a fresh one at your waist to free your support hand, then seat the magazine. Manual magazines are off by default. Join mode uses native reload.

### Save a community server

In **Servers**, select a row or enter a public IPv4 address and port, then click **Save IP**. Open **Saved servers** or search by IP to see why a server is unavailable. Saved entries still go through the usual checks before joining.

### Switching weapons on servers

The **right stick** is the default when joining through **Servers** or an Internet IP address. Move it up or down to switch weapons. Let it return to center between selections. Left and right still turn.

For **physical holsters**, open **Controllers → Buttons**, enable **Body holsters on servers** and click **Save settings** before joining. On the next launch, use **Grip** at your right shoulder for your primary, right hip for your pistol, right chest for the knife or behind your left shoulder for C4. You must already have the item. Release Grip between draws. Local games, hosting and direct LAN games keep physical holsters.

### Adjust weapons, hands and bots from your wrist

Relax both grips and triggers and look at your right forearm near the elbow. Hold your left index finger on the arrow until you feel a short pulse, then slide toward your wrist. Press **X** to change pages and **B** to close.

- **Weapon** — with a supported gun equipped, press **X** through the pages to reach its settings. Use the right stick to adjust position and angle. Six scoped rifles support a 10–150 m zero. **Reset Gun** applies to the selected weapon. Changes last for the current session.
- **Hands** — press **Y** to pick the hand to adjust. Use the right stick for 2 mm or 1° steps. Reset either hand independently. The launcher keeps your defaults for the next session.
- **Play with Bots** — select the bot row. Push left to remove one bot or right to add one. Press **A** twice within 2.2 seconds to confirm.

### Wrist radar, ammo and laser sight

Raise your free wrist to check radar, cash, health and armor. The ammo counter beside the weapon turns orange at five rounds or fewer. **Servers** and **Join by IP** share a laser sight option. Local bot games and hosting have a separate switch. Check the rules of the server you join.

### Playtest notes

**R112 playtest.** Three local sessions on Dust II and Mirage with simulated OpenXR controllers confirmed 94 shots and four reloads from the pouch. We tested the server browser offline. Physical headset use and live online play still need confirmation. Please include your headset, weapon, dominant hand and grip settings in any report.

**HUD opacity** ranges from 0% to 100% and starts at 40%. Join mode hides the fixed screen crosshair. The desktop mirror keeps the original HUD.

- **Servers** lists community games. Use servers that allow modified clients. Hold R3 for about 0.4 seconds, then release to open the number wheel. Select with the right stick, confirm with RT or cancel with B.
- **Optics** engage when either eye lines up with a held scope. Click the left stick for the next zoom level.
- **Weather & Time** starts bot matches with random weather and a random hour by default. One day takes five minutes. Turn off either option independently. Switch both off to play the original map. Share the complete room invite with a player on the same version to synchronize the clock.

[Release notes and test limits](https://github.com/Monsterdeadwood/CSGOVR/releases/tag/csgo-vr-r112)

<a name="installation"></a>

## Installation

1. Install [**CS:GO Legacy**](https://store.steampowered.com/app/4465480/) on Steam and connect your headset to your PC OpenXR runtime.
2. Open [**CSGO_VR_Launcher_R112.exe**](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r112/CSGO_VR_Launcher_R112.exe). Steam detection runs first. If needed, choose **Browse** and select **csgo.exe**, or paste its folder path and choose **Use folder**.
3. Choose **Bots**, **Host**, **Join by IP** or **Servers**, then launch your session. The selected folder is saved for the next run.

The EXE already contains the mod. The [separate ZIP](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r112/CSGO_VR_R112.zip) is the update package used by the launcher. For a first install, download only the EXE.

The launcher starts the game with **-insecure**. Use local play or servers that permit insecure clients. Keep the previous package separately when updating.

> [!WARNING]
> **Your antivirus may flag the launcher or some mod files.**

Use the launcher to collect a **REPORTS** ZIP when reporting a problem. [Release notes and checksums](https://github.com/Monsterdeadwood/CSGOVR/releases/tag/csgo-vr-r112) · [Earlier releases](https://github.com/Monsterdeadwood/CSGOVR/releases).

<a name="screenshots"></a>

## In-game screenshots

<p align="center">
  <a href="assets/gameplay/controller-aim-ak47.jpg"><img src="assets/gameplay/controller-aim-ak47.jpg" alt="Aiming the AK-47 with the controller" width="48%" align="top"></a>
  <a href="assets/gameplay/aug-in-local-match.jpg"><img src="assets/gameplay/aug-in-local-match.jpg" alt="Tracked AUG with its optic in a local bot match" width="48%" align="top"></a>
</p>

[Tester credits](TESTERS.md)

## Other VR mods

[All projects by MonsterDeadWood](https://github.com/Monsterdeadwood?tab=repositories) · Each download opens the latest release for that game.

| Game | What to try | Release |
| --- | --- | --- |
| [Alone in the Dark (2008) VR](https://github.com/Monsterdeadwood/AloneInTheDark2008VR) | Hand contact, doors and close combat in the GOG edition. | [Download](https://github.com/Monsterdeadwood/AloneInTheDark2008VR/releases/latest) |
| [American McGee’s Alice OpenXR](https://github.com/Monsterdeadwood/American-McGees-Alice-OpenXR) | Explore Wonderland in stereo with motion controls. | [Download](https://github.com/Monsterdeadwood/American-McGees-Alice-OpenXR/releases/latest) |
| [Assassin’s Creed VR](https://github.com/Monsterdeadwood/AC1VR) | The original campaign, first-person climbing and weapon handling. | [Download](https://github.com/Monsterdeadwood/AC1VR/releases/latest) |
| [Assassin’s Creed II VR](https://github.com/Monsterdeadwood/AC2VR) | Climb the rooftops of Venice, swim and fight with tracked hands. | [Download](https://github.com/Monsterdeadwood/AC2VR/releases/latest) |
| [Battlefield 3 VR · Campaign](https://github.com/Monsterdeadwood/BF3VR) | Play the single-player campaign with tracked weapons. | [Download](https://github.com/Monsterdeadwood/BF3VR/releases/latest) |
| [Battlefield 3 VR · Multiplayer](https://github.com/Monsterdeadwood/BF3VR-PvP) | Host or join matches in Venice Unleashed. | [Download](https://github.com/Monsterdeadwood/BF3VR-PvP/releases/latest) |
| [Battlefield 3 VRevamp](https://github.com/Monsterdeadwood/Battlefield-3-VRevamp) | Choose between the campaign and multiplayer builds. | [Download](https://github.com/Monsterdeadwood/Battlefield-3-VRevamp/releases/latest) |
| [Burnout Paradise Remastered VR](https://github.com/Monsterdeadwood/BUrnOutPvr) | Cockpit view, steering and boost in Paradise City. | [Download](https://github.com/Monsterdeadwood/BUrnOutPvr/releases/latest) |
| [Crysis 2 VRedux VR](https://github.com/Monsterdeadwood/C2VR) | Telekinesis, weapon handling and time-of-day transitions. | [Download](https://github.com/Monsterdeadwood/C2VR/releases/latest) |
| [INSIDE VR](https://github.com/Monsterdeadwood/INSIDEVR) | A first-person perspective on Playdead’s world. | [Download](https://github.com/Monsterdeadwood/INSIDEVR/releases/latest) |
| [LIMBO VR](https://github.com/Monsterdeadwood/LIMBOVR) | OpenXR and a portable launcher for the original PC game. | [Download](https://github.com/Monsterdeadwood/LIMBOVR/releases/latest) |
| [Metro 2033 VR](https://github.com/Monsterdeadwood/Metro2033VR) | The original 2010 campaign with VR weapons and movement. | [Download](https://github.com/Monsterdeadwood/Metro2033VR/releases/latest) |
| [MORDHAU VR](https://github.com/Monsterdeadwood/MordhauVR) | Practice melee combat with a bot on PC. | [Download](https://github.com/Monsterdeadwood/MordhauVR/releases/latest) |
| [Rainbow Six Siege VR](https://github.com/Monsterdeadwood/SiegeVR) | Shadow Legacy with solo PvE and LAN PvE or PvP. | [Download](https://github.com/Monsterdeadwood/SiegeVR/releases/latest) |
| [Rainbow Six Siege VR · Chimera](https://github.com/Monsterdeadwood/SiegeVR-Chimera) | A separate PC launcher for build 11726982 and an experimental Quest 3 helper. | [Download](https://github.com/Monsterdeadwood/SiegeVR-Chimera/releases/latest) |
| [Rainbow Six Vegas VR](https://github.com/Monsterdeadwood/Vegas1VR) | Play the 2006 game’s Mexico missions with tracked controls. | [Download](https://github.com/Monsterdeadwood/Vegas1VR/releases/latest) |
| [Shadowrun (2007) VR](https://github.com/Monsterdeadwood/ShadowrunVR) | Stereo rendering, tracked weapons and controller-driven buy menus. | [Download](https://github.com/Monsterdeadwood/ShadowrunVR/releases/latest) |
| [Splinter Cell Double Agent VR · PC](https://github.com/Monsterdeadwood/DoubleAgentPCVR) | The GOG Next Gen campaign with first-person stealth and two-handed rifle control. | [Download](https://github.com/Monsterdeadwood/DoubleAgentPCVR/releases/latest) |
| [Splinter Cell Double Agent VR · Xbox](https://github.com/Monsterdeadwood/DoubleAgentVR) | Play the original Xbox campaign on PC using your own disc image. | [Download](https://github.com/Monsterdeadwood/DoubleAgentVR/releases/latest) |
| [Star Wars: The Force Unleashed II VR](https://github.com/Monsterdeadwood/TFU2VR) | Tracked lightsabers and Force Grip. | [Download](https://github.com/Monsterdeadwood/TFU2VR/releases/latest) |
| [TimeShift VR](https://github.com/Monsterdeadwood/TimeShiftVR) | Slow, stop and reverse time in the single-player campaign. | [Download](https://github.com/Monsterdeadwood/TimeShiftVR/releases/latest) |
| [Titanfall 1 VR](https://github.com/Monsterdeadwood/Titanfall1VR) | Pilot movement and Titan cockpits using R1Delta. | [Download](https://github.com/Monsterdeadwood/Titanfall1VR/releases/latest) |
| [You Are Empty VRedux](https://github.com/Monsterdeadwood/YouAreEmptyAEVR) | The original campaign with atmospheric changes and OpenXR support. | [Download](https://github.com/Monsterdeadwood/YouAreEmptyAEVR/releases/latest) |
