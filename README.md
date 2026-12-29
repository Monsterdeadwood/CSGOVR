> [!IMPORTANT]
> **CS:GO VR · PORTABLE LAUNCHER R101**
>
> **[Download CS:GO VR Launcher (.exe)](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r101/CSGO_VR_Launcher_R101.exe)** · [Mod package (ZIP)](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r101/CSGO_VR_R101.zip) · [Release notes](https://github.com/Monsterdeadwood/CSGOVR/releases/tag/csgo-vr-r101)
>
> Run the EXE to open the launcher. It searches Steam libraries and remembers your chosen CS:GO Legacy folder. Use **Browse** if needed, select **csgo.exe** and play. Weather tools and their Python runtime are included.
>
> **SIEGE VR → Get launcher** downloads the latest [Siege VR launcher](https://github.com/Monsterdeadwood/SiegeVR/releases/latest) and verifies the file. The package also includes launcher 1.2.57 in `extras`.
>
> **Experimental public playtest.** XR simulator sessions on Dust II and Mirage showed occasional frame stalls. Please report your map, mode and headset if a problem occurs.
>
> **[Join Flat2VR Discord](https://discord.gg/P4q9zt7ek)** · **[Open the CS:GO VR thread](https://discord.com/channels/747967102895390741/1561970983575887952)**

<p align="center">
  <img src="assets/vr-banner.png" alt="NOVA · Counter-Strike: Global Offensive (Legacy) VR" width="710">
</p>

## Launcher

[![CS:GO VR Portable Launcher R101 with the game-folder field and Browse button](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r101/CSGO_VR_Launcher_R101.png)](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r101/CSGO_VR_Launcher_R101.png)

The window and taskbar use the CS:GO icon and a separate Windows app identity.

Keep the EXE wherever you want. It opens the launcher directly, including when a game folder has not been selected yet. **Browse** selects the game; **Use folder** also accepts a pasted folder path or a path to **csgo.exe**. Maps and modes load from the selected game, and the same path is used when you play.

**Required GitHub updates:** the launcher checks on startup and immediately before Play. If a new launcher or VR package is available, it downloads and verifies the update automatically, then restarts. Play stays blocked until the check and any required update succeed. If the check or download fails, use **Check updates / Retry**.

Choose a bot match, host a room, join by IP or open **Servers** to find compatible community servers. Set per-eye resolution, antialiasing, FSR and controller options from the launcher.

<a name="features"></a>

## Features

**6DoF head tracking · Left- or right-hand aiming · Two-handed weapons · Optional manual magazine reloads · Dual Berettas · Haptic recoil**

### <img src="assets/feature-icons/fire.png" width="20" height="20" alt=""> Aim with either hand and steady your weapon with both

Choose your weapon hand, grip the front of the weapon with your other hand and aim it yourself. Shots kick the weapon and vibrate your controller.

### <img src="assets/feature-icons/aim.png" width="20" height="20" alt=""> Aim each Dual Beretta independently and use the original optics

Each pistol follows its own tracked hand. Bring a supported optic up to your eye and line up your shot.

### <img src="assets/feature-icons/inventory.png" width="20" height="20" alt=""> Reload with a magazine from your belt

Enable optional manual magazines in the launcher, pull a replacement from your belt and seat it by hand. Manual magazines are off by default; join mode uses native reload.

### Switching weapons on servers

The **right stick** is the default when joining through **Servers** or an Internet IP address. Move it up or down to switch weapons. Let it return to center between selections. Left and right still turn.

For **physical holsters**, open **Controllers → Buttons**, enable **Body holsters on servers** and click **Save settings** before joining. On the next launch, use **Grip** at your right shoulder for your primary, right hip for your pistol, right chest for the knife or behind your left shoulder for C4. You must already have the item. Release Grip between draws. Local games, hosting and direct LAN games keep physical holsters.

### Wrist radar, ammo and laser sight

Raise your free wrist to check radar, cash, health and armor. The ammo counter beside the weapon turns orange at five rounds or fewer. **Servers** and **Join by IP** share a laser sight option. Local bot games and hosting have a separate switch. Check the rules of the server you join.

### Playtest notes

**R101 playtest.** Physical holster draws on live servers and physical headset testing are still open. When you report a problem, include your control layout and the item you tried to draw.

**HUD opacity** ranges from 0% to 100% and starts at 40%. Join mode hides the fixed screen crosshair. The desktop mirror keeps the original HUD.

- **Servers** lists community games. Use servers that allow modified clients. Hold R3 for about 0.4 seconds, then release to open the number wheel. Select with the right stick, confirm with RT or cancel with B.
- **Optics** engage when either eye lines up with a held scope. Click the left stick for the next zoom level.
- **Weather & Time** starts bot matches with random weather and a random hour by default. One day takes five minutes. Turn off either option independently. Switch both off to play the original map. Share the complete room invite with a player on the same version to synchronize the clock.

[Release notes and test limits](https://github.com/Monsterdeadwood/CSGOVR/releases/tag/csgo-vr-r101)

<a name="installation"></a>

## Installation

1. Install [**CS:GO Legacy**](https://store.steampowered.com/app/4465480/) on Steam and connect your headset to your PC OpenXR runtime.
2. Open [**CSGO_VR_Launcher_R101.exe**](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r101/CSGO_VR_Launcher_R101.exe). Steam detection runs first. If needed, choose **Browse** and select **csgo.exe**, or paste its folder path and choose **Use folder**.
3. Choose **Bots**, **Host**, **Join by IP** or **Servers**, then launch your session. The selected folder is saved for the next run.

The EXE already contains the mod. The [separate ZIP](https://github.com/Monsterdeadwood/CSGOVR/releases/download/csgo-vr-r101/CSGO_VR_R101.zip) is the update package used by the launcher. For a first install, download only the EXE.

The launcher starts the game with **-insecure**. Use local play or servers that permit insecure clients. Keep the previous package separately when updating.

> [!WARNING]
> **Your antivirus may flag the launcher or some mod files.**

Use the launcher to collect a **REPORTS** ZIP when reporting a problem. [Release notes and checksums](https://github.com/Monsterdeadwood/CSGOVR/releases/tag/csgo-vr-r101) · [Earlier releases](https://github.com/Monsterdeadwood/CSGOVR/releases).

<a name="screenshots"></a>

## In-game screenshots

<p align="center">
  <a href="assets/gameplay/controller-aim-ak47.jpg"><img src="assets/gameplay/controller-aim-ak47.jpg" alt="Aiming the AK-47 with the controller" width="48%" align="top"></a>
  <a href="assets/gameplay/aug-in-local-match.jpg"><img src="assets/gameplay/aug-in-local-match.jpg" alt="Tracked AUG with its optic in a local bot match" width="48%" align="top"></a>
</p>

[Tester credits](TESTERS.md)

## Other VR mods

More PCVR projects by MonsterDeadWood.

| Game | What to look for |
| --- | --- |
| [Alone in the Dark (2008) VR](https://github.com/Monsterdeadwood/AloneInTheDark2008VR) | Tracked flashlight, item handling and stereo rendering. |
| [American McGee’s Alice OpenXR](https://github.com/Monsterdeadwood/American-McGees-Alice-OpenXR) | Wonderland in stereo and a stained-glass launcher for campaign presets. |
| [Assassin’s Creed 1 VR](https://discord.com/channels/747967102895390741/1561892823492595742) | Altaïr’s movement, first-person views and cinematic experiments. |
| [Battlefield 3 VRevamp](https://github.com/Monsterdeadwood/Battlefield-3-VRevamp) | Campaign VR, tracked weapon handling and day/night testing. |
| [Burnout Paradise Remastered VR](https://github.com/Monsterdeadwood/BUrnOutPvr) | Stereo driving, VR camera and controller input for steering and boost. |
| Counter-Strike: Source VR | Early research into stereo rendering and head tracking. Private project. |
| [Crysis 2 VR](https://github.com/Monsterdeadwood/C2VR) | Tracked weapon handling, telekinesis and time-of-day transitions. |
| Insurgency VR | Early PCVR research project. Private project. |
| [Metro 2033 (2010) VR](https://github.com/Monsterdeadwood/Metro2033VR) | The original PC release with VR weapon and physics experiments. |
| [Rainbow Six Siege VR](https://github.com/Monsterdeadwood/SiegeVR) | Shadow Legacy PCVR alpha with a Windows launcher, solo PvE and LAN testing. |
| [Shadowrun (2007) VR](https://github.com/Monsterdeadwood/ShadowrunVR) | Experimental OpenXR stereo, tracked weapons and controller-driven buy menus. |
| [Splinter Cell: Double Agent VR](https://github.com/Monsterdeadwood/DoubleAgentVR) | Original Xbox campaign, OpenXR and a launcher that imports your disc image. |
| [Star Wars: The Force Unleashed II VR](https://github.com/Monsterdeadwood/TFU2VR) | Tracked lightsabers and Force-grab experiments. |
| [TimeShift VR](https://github.com/Monsterdeadwood/TimeShiftVR) | Slow, stop and reverse time from the VR controllers. |
| [Titanfall 1 VR](https://github.com/Monsterdeadwood/Titanfall1VR) | Pilot gameplay and Titan cockpits, using the R1Delta launcher. |
| [You Are Empty VRedux](https://github.com/Monsterdeadwood/YouAreEmptyAEVR) | A rework of the original game with an OpenXR playtest and atmospheric changes. |
