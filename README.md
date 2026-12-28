<a name="start"></a>

![Game Porting Toolkit 1.0](./image/banner.png)

**English**　|　[简体中文](./README.zh-CN.md)

# Windows games on Apple silicon

Set up Apple’s Game Porting Toolkit (GPTK), sign in to Steam or Battle.net, and launch a Windows game from Terminal. The guide includes alternative downloads for readers in mainland China.

> [!IMPORTANT]
> **2023 setup · GPTK 1.0 · M1 MacBook Pro**
>
> These steps describe the original Sonoma beta setup. Newer releases may use different packages, paths and commands. For a new installation, start with [Apple’s toolkit page](https://developer.apple.com/games/game-porting-toolkit/).

[Setup](#setup) · [Homebrew](#brew) · [Build GPTK](#build) · [Wine prefix](#prefix) · [Steam](#steam) · [Battle.net](#battle) · [Launch a game](#launch) · [Troubleshooting](#fixes) · [Game compatibility](#games)

<a name="setup"></a>

## Setup

[简体中文](./README.zh-CN.md#setup) · [↑ Top](#start)

GPTK combines Wine with Apple’s D3DMetal to run Windows software and translate DirectX 11 and 12 graphics calls. Games that require AVX or AVX2, anti-cheat software or certain DRM systems may fail on this setup.

1. The original guide used **macOS Sonoma** because Steam’s `steamwebhelper.exe` repeatedly crashed on Ventura.
2. Sign in to [Apple Developer Downloads](https://developer.apple.com/download/all/). The original setup used **Command Line Tools for Xcode 15 beta** and **Game Porting Toolkit 1.0**.
3. Install the command line tools. Open the toolkit disk image, run the included installer if present and leave the image mounted.

### Rosetta

Open Terminal with Spotlight (⌘ Space), install Rosetta and start an Intel shell.

```sh
softwareupdate --install-rosetta
arch -x86_64 zsh
```

Run the rest of the guide in that shell. Repeat `arch -x86_64 zsh` whenever you open a new Terminal window.

<a name="brew"></a>

## Homebrew

[简体中文](./README.zh-CN.md#brew) · [↑ Top](#start)

Keep any Apple silicon installation in `/opt/homebrew`. This guide uses the Intel installation at `/usr/local/bin/brew`. If it already exists, skip the installer. Otherwise, choose **one** source.

**Homebrew installer**

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

<details>
<summary>Alternative for mainland China · Gitee</summary>

The mirrors in this guide are third-party sources from the original article. Check the source and review the script before running it. Availability has not been verified.

```sh
/bin/bash -c "$(curl -fsSL https://gitee.com/ineo6/homebrew-install/raw/master/install.sh)"
```

</details>

Activate Intel Homebrew for this session. Repeat these checks after starting a new Intel shell.

```sh
eval "$(/usr/local/bin/brew shellenv)"
uname -m
which brew
```

Expect `x86_64` and `/usr/local/bin/brew`, in that order. If the path is wrong, run `export PATH="/usr/local/bin:$PATH"` and check again.

<a name="build"></a>

## Build GPTK

[简体中文](./README.zh-CN.md#build) · [↑ Top](#start)

Add Apple’s Homebrew repository (tap).

```sh
brew tap apple/apple https://github.com/apple/homebrew-apple.git
```

<details>
<summary>GitHub connection issues or a remote mismatch</summary>

If GitHub is unreachable, the original guide used the third-party GitClone mirror below. If Homebrew reports `Tap apple/apple remote mismatch`, check `brew tap-info apple/apple`. Only run `brew untap apple/apple` if you intend to replace the existing source, then add your chosen source again.

```sh
brew tap apple/apple https://gitclone.com/github.com/apple/homebrew-apple.git
```

</details>

Install the formula. Compiling its dependencies took over an hour on some Macs. If Homebrew reports an unsupported macOS version, run `brew update` and retry the install.

```sh
brew -v install apple/apple/game-porting-toolkit
```

Check the disk name in Finder. If it differs, edit the first line below. Copy the libraries and launcher scripts from the mounted image.

```sh
GPTK_VOLUME="/Volumes/Game Porting Toolkit-1.0"
ditto "$GPTK_VOLUME/lib/" "$(brew --prefix game-porting-toolkit)/lib/"
cp "$GPTK_VOLUME"/gameportingtoolkit* /usr/local/bin/
```

<a name="prefix"></a>

## Wine prefix

[简体中文](./README.zh-CN.md#prefix) · [↑ Top](#start)

A Wine prefix is a folder containing a virtual Windows C: drive and registry. This guide uses `~/my-game-prefix` for Steam and standalone games.

```sh
WINEPREFIX=~/my-game-prefix "$(brew --prefix game-porting-toolkit)/bin/wine64" winecfg
```

In **Wine configuration**, choose **Windows 10 → Apply → OK**. If no window or Dock icon appears, check the [Homebrew path](#brew) and confirm that `brew list --versions game-porting-toolkit` shows an installed version.

<a name="steam"></a>

## Steam

[简体中文](./README.zh-CN.md#steam) · [↑ Top](#start)

Save the [Windows installer](https://cdn.cloudflare.steamstatic.com/client/installer/SteamSetup.exe) to Downloads. Run the first command, finish installation, then use the second command to launch Steam and sign in.

```sh
gameportingtoolkit ~/my-game-prefix ~/Downloads/SteamSetup.exe
```

```sh
gameportingtoolkit ~/my-game-prefix 'C:\Program Files (x86)\Steam\steam.exe'
```

<details>
<summary>Steam shows a black window or only a Dock icon</summary>

Quit Steam and any open browsers, then retry. If the login window stays black, try launching Steam directly through Wine.

```sh
MTL_HUD_ENABLED=1 WINEESYNC=1 WINEPREFIX=~/my-game-prefix \
  "$(brew --prefix game-porting-toolkit)/bin/wine64" 'C:\Program Files (x86)\Steam\steam.exe'
```

The original author also tried copying `config`, `registry.vdf` and `userdata` from a signed-in Mac Steam installation into `~/my-game-prefix/drive_c/Program Files (x86)/Steam/`. Quit both clients and back up the destination first. These files may contain private account data. Only use your own local files.

</details>

<a name="battle"></a>

## Battle.net

[简体中文](./README.zh-CN.md#battle) · [↑ Top](#start)

On the original setup, Battle.net crashed when the primary macOS language was not English. If you encounter this, set English as the primary language in **System Settings → General → Language & Region**, then restart your Mac.

Save the [Windows installer](https://download.battle.net/en-gb/?platform=windows) as `Battle.net-Setup.exe` in Downloads. In an [Intel shell](#setup) with [Intel Homebrew](#brew), create a separate prefix and select **Windows 10 → Apply → OK**.

```sh
WINEPREFIX=~/battle-prefix "$(brew --prefix game-porting-toolkit)/bin/wine64" winecfg
```

For Diablo IV, see the [Windows build workaround](#fixes) before installing. Run the installer, then launch Battle.net.

```sh
gameportingtoolkit ~/battle-prefix ~/Downloads/Battle.net-Setup.exe
```

```sh
gameportingtoolkit ~/battle-prefix 'C:\Program Files (x86)\Battle.net\Battle.net.exe'
```

<details>
<summary>View the Battle.net sign-in screen on macOS</summary>

![Battle.net login on macOS](./image/battle.jpg)

</details>

If Battle.net won’t reopen, try running the installer again in the same prefix. Once Diablo IV is installed, you can also try its launcher directly.

```sh
arch -x86_64 gameportingtoolkit-no-hud ~/battle-prefix 'C:\Program Files (x86)\Diablo IV\Diablo IV Launcher.exe'
```

<a name="launch"></a>

## Launch a game

[简体中文](./README.zh-CN.md#launch) · [↑ Top](#start)

Open the virtual C: drive in Finder. For a portable game, copy the entire game folder here. In the examples below, replace `C:\Games\Example\Game.exe` with the Windows path to your executable.

```sh
open ~/my-game-prefix/drive_c
```

**Show the Metal performance overlay**

```sh
gameportingtoolkit ~/my-game-prefix 'C:\Games\Example\Game.exe'
```

**Hide the overlay**

```sh
gameportingtoolkit-no-hud ~/my-game-prefix 'C:\Games\Example\Game.exe'
```

**Disable Wine event synchronization (ESYNC)**

```sh
gameportingtoolkit-no-esync ~/my-game-prefix 'C:\Games\Example\Game.exe'
```

**Reopen Wine settings**

```sh
gameportingtoolkit ~/my-game-prefix winecfg
```

<a name="fixes"></a>

## Troubleshooting

[简体中文](./README.zh-CN.md#fixes) · [↑ Top](#start)

### Windows build 19042

If a game such as Diablo IV or Marvel’s Spider-Man Remastered reports an outdated Windows version, the original workaround changes two registry values in Wine. Save your work, quit all apps in the target prefix and back it up first. For Steam games, change the first line to `prefix=~/my-game-prefix`.

```sh
prefix=~/battle-prefix
bin="$(brew --prefix game-porting-toolkit)/bin"
key='HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion'
WINEPREFIX="$prefix" "$bin/wine64" reg add "$key" /v CurrentBuild /t REG_SZ /d 19042 /f
WINEPREFIX="$prefix" "$bin/wine64" reg add "$key" /v CurrentBuildNumber /t REG_SZ /d 19042 /f
WINEPREFIX="$prefix" "$bin/wineserver" -k
```

### Crashes and freezes

- **Steam quits immediately.** Try using one display and disconnecting the others.
- **Anti-cheat or DRM errors.** Compatibility varies by game. The original guide reported issues with Easy Anti-Cheat and Denuvo.
- **Wine stops responding.** The command below stops all Wine processes in the selected prefix. Unsaved progress may be lost. Substitute `~/battle-prefix` for Battle.net.

```sh
WINEPREFIX=~/my-game-prefix "$(brew --prefix game-porting-toolkit)/bin/wineserver" -k
```

<a name="games"></a>

## Game compatibility

[简体中文](./README.zh-CN.md#games) · [↑ Top](#start)

These 38 entries preserve the original reports. **Perfect** means no issues were reported, **Playable** means the game was playable with limitations, and **Runs** only confirms that it started. Results may vary with game updates and hardware.

| Game | Reported status |
| --- | --- |
| Age of Empires II | Playable |
| Astroneer | Perfect |
| Batman: Arkham Knight | Perfect |
| BioShock Infinite | Runs |
| Codename: Loop | Perfect |
| Cogmind | Perfect |
| Control | Perfect |
| Cyberpunk 2077 | Perfect |
| Diablo IV | Perfect |
| Disco Elysium | Perfect |
| Elden Ring | Perfect |
| EVE Online | Perfect |
| Fallout: New Vegas | Playable |
| Final Fantasy VII Remake Intergrade | Perfect |
| Final Fantasy XIV | Perfect |
| Freeways | Perfect |
| Genshin Impact | Perfect |
| Grand Theft Auto V | Perfect |
| Halo 3 | Playable |
| Hatsune Miku: Project DIVA Mega Mix+ | Perfect |
| Hogwarts Legacy | Playable |
| Jazz Jackrabbit 2 | Perfect |
| L.A. Noire | Runs |
| Magicite | Perfect |
| One Piece Odyssey | Perfect |
| osu! | Perfect |
| Outer Wilds | Playable |
| Portal | Playable |
| Portal 2 | Playable |
| Q.U.B.E. | Perfect |
| Risk of Rain 2 | Perfect |
| Rocket League | Playable |
| Satisfactory | Playable |
| Spore | Perfect |
| The Sims 4 | Perfect |
| The Witcher 3 | Playable |
| Valheim | Playable |
| XIII | Perfect |

---

**English**　|　[简体中文](./README.zh-CN.md)
