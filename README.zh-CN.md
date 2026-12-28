<a name="start"></a>

![Game Porting Toolkit 1.0](./image/banner.png)

[English](./README.md)　|　**简体中文**

在 Apple 芯片 Mac 上运行 Windows 游戏

本指南介绍如何安装 Apple 的游戏移植工具包（GPTK）、登录 Steam 或战网，以及如何从终端启动 Windows 游戏。针对中国大陆的网络环境，文中也提供了备用下载地址。

> [!IMPORTANT]
> **2023 年的配置 · GPTK 1.0 · M1 MacBook Pro**
>
> 本文记录的是 macOS Sonoma 测试版时期的安装方法。新版工具包的软件包、路径和命令可能已有变化。首次安装新版时，请先查看 [Apple 工具包页面](https://developer.apple.com/games/game-porting-toolkit/)。

[安装准备](#setup) · [安装 Homebrew](#brew) · [构建与配置 GPTK](#build) · [创建 Wine 前缀](#prefix) · [Steam](#steam) · [战网](#battle) · [启动游戏](#launch) · [常见问题](#fixes) · [游戏兼容性](#games)

<a name="setup"></a>

## 安装准备

[English](./README.md#setup) · [↑ 返回顶部](#start)

GPTK 使用 Wine 运行 Windows 程序，并通过 Apple 的 D3DMetal 转译 DirectX 11 和 12 图形调用。在这套配置下，依赖 AVX、AVX2、反作弊软件或某些数字版权管理系统的游戏可能无法运行。

1. 原作者使用 **macOS Sonoma**，因为 Steam 的 `steamwebhelper.exe` 在 Ventura 上频繁崩溃。
2. 登录 [Apple 开发者下载页面](https://developer.apple.com/download/all/)。原教程使用 **Command Line Tools for Xcode 15 beta** 和 **Game Porting Toolkit 1.0**。
3. 安装命令行工具。打开工具包的磁盘映像，如果其中有安装包，请运行它。安装后保留映像的挂载状态。

### Rosetta

按 ⌘ 空格键，通过聚焦搜索打开「终端」，安装 Rosetta 并启动 Intel 架构的 shell。

```sh
softwareupdate --install-rosetta
arch -x86_64 zsh
```

后续命令都在这个 shell 中执行。每次新开终端窗口时，请重新运行 `arch -x86_64 zsh`。

<a name="brew"></a>

## 安装 Homebrew

[English](./README.md#brew) · [↑ 返回顶部](#start)

可保留 `/opt/homebrew` 下的 Apple 芯片版 Homebrew。本教程使用 `/usr/local/bin/brew` 下的 Intel 版。若已安装 Intel 版，请跳过安装命令，否则请从下列来源中**任选一个**。

**Homebrew 官方安装脚本**

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

<details>
<summary>中国大陆备用方案 · Gitee 镜像</summary>

文中的镜像均为原文收录的第三方来源，尚未验证可用性。运行前请确认来源可信并检查脚本内容。

```sh
/bin/bash -c "$(curl -fsSL https://gitee.com/ineo6/homebrew-install/raw/master/install.sh)"
```

</details>

在当前会话中启用 Intel 版 Homebrew。每次进入新的 Intel shell 后，请重新执行以下命令。

```sh
eval "$(/usr/local/bin/brew shellenv)"
uname -m
which brew
```

后两条命令应依次输出 `x86_64` 和 `/usr/local/bin/brew`。若路径有误，请运行 `export PATH="/usr/local/bin:$PATH"` 后再次检查。

<a name="build"></a>

## 构建与配置 GPTK

[English](./README.md#build) · [↑ 返回顶部](#start)

添加 Apple 的 Homebrew 软件仓库（tap）。

```sh
brew tap apple/apple https://github.com/apple/homebrew-apple.git
```

<details>
<summary>无法连接 GitHub 或提示 remote mismatch</summary>

若无法访问 GitHub，原教程使用了下方的第三方 GitClone 镜像。若出现 `Tap apple/apple remote mismatch`，请先用 `brew tap-info apple/apple` 检查现有来源。仅在确定要更换来源时运行 `brew untap apple/apple`，然后重新添加选定的仓库。

```sh
brew tap apple/apple https://gitclone.com/github.com/apple/homebrew-apple.git
```

</details>

安装工具包。部分 Mac 编译依赖项需要一个多小时。如果 Homebrew 提示不支持当前 macOS 版本，请运行 `brew update` 后重试安装。

```sh
brew -v install apple/apple/game-porting-toolkit
```

在「访达」中核对磁盘名称。若名称不同，请修改下面的第一行。接着从挂载的映像复制库文件和启动脚本。

```sh
GPTK_VOLUME="/Volumes/Game Porting Toolkit-1.0"
ditto "$GPTK_VOLUME/lib/" "$(brew --prefix game-porting-toolkit)/lib/"
cp "$GPTK_VOLUME"/gameportingtoolkit* /usr/local/bin/
```

<a name="prefix"></a>

## 创建 Wine 前缀

[English](./README.md#prefix) · [↑ 返回顶部](#start)

Wine 前缀是存放虚拟 Windows C 盘和注册表的文件夹。本教程用 `~/my-game-prefix` 安装 Steam 和独立游戏。

```sh
WINEPREFIX=~/my-game-prefix "$(brew --prefix game-porting-toolkit)/bin/wine64" winecfg
```

在 **Wine 配置** 窗口中选择 **Windows 10 → 应用 → 确定**。如果没有窗口或程序坞图标，请检查 [Homebrew 路径](#brew)，并确认 `brew list --versions game-porting-toolkit` 能显示已安装的版本。

<a name="steam"></a>

## Steam

[English](./README.md#steam) · [↑ 返回顶部](#start)

将 [Windows 安装程序](https://cdn.cloudflare.steamstatic.com/client/installer/SteamSetup.exe) 保存到「下载」文件夹。执行第一条命令并完成安装，再执行第二条命令启动 Steam 并登录。

```sh
gameportingtoolkit ~/my-game-prefix ~/Downloads/SteamSetup.exe
```

```sh
gameportingtoolkit ~/my-game-prefix 'C:\Program Files (x86)\Steam\steam.exe'
```

<details>
<summary>Steam 黑屏或仅显示程序坞图标</summary>

退出 Steam 和浏览器后重试。若登录窗口仍然黑屏，请尝试通过 Wine 直接启动 Steam。

```sh
MTL_HUD_ENABLED=1 WINEESYNC=1 WINEPREFIX=~/my-game-prefix \
  "$(brew --prefix game-porting-toolkit)/bin/wine64" 'C:\Program Files (x86)\Steam\steam.exe'
```

原作者还尝试过从已登录的 Mac 版 Steam 复制 `config`、`registry.vdf` 和 `userdata` 到 `~/my-game-prefix/drive_c/Program Files (x86)/Steam/`。请先退出两个客户端并备份目标目录。这些文件可能包含私人账户信息，仅使用自己的本地文件。

</details>

<a name="battle"></a>

## 战网

[English](./README.md#battle) · [↑ 返回顶部](#start)

在原作者的环境中，macOS 首选语言为非英语时，战网会反复崩溃。若遇到此问题，请在**系统设置 → 通用 → 语言与地区**中将英语设为首选语言，然后重启 Mac。

将 [Windows 安装程序](https://download.battle.net/en-gb/?platform=windows) 保存到「下载」文件夹，文件名为 `Battle.net-Setup.exe`。进入 [Intel shell](#setup) 并启用 [Intel 版 Homebrew](#brew)，创建独立前缀，然后选择 **Windows 10 → 应用 → 确定**。

```sh
WINEPREFIX=~/battle-prefix "$(brew --prefix game-porting-toolkit)/bin/wine64" winecfg
```

如果要玩《暗黑破坏神 IV》，请先查看 [Windows 版本号设置](#fixes)。运行安装程序，安装完成后启动战网。

```sh
gameportingtoolkit ~/battle-prefix ~/Downloads/Battle.net-Setup.exe
```

```sh
gameportingtoolkit ~/battle-prefix 'C:\Program Files (x86)\Battle.net\Battle.net.exe'
```

<details>
<summary>查看 macOS 上的战网登录界面</summary>

![macOS 上的战网登录界面](./image/battle.jpg)

</details>

若战网无法再次打开，可尝试在同一前缀中重新运行安装程序。安装《暗黑破坏神 IV》后，也可以尝试直接运行游戏启动器。

```sh
arch -x86_64 gameportingtoolkit-no-hud ~/battle-prefix 'C:\Program Files (x86)\Diablo IV\Diablo IV Launcher.exe'
```

<a name="launch"></a>

## 启动游戏

[English](./README.md#launch) · [↑ 返回顶部](#start)

在「访达」中打开虚拟 C 盘。如果是免安装游戏，请复制整个游戏文件夹。将下方示例中的 `C:\Games\Example\Game.exe` 替换为游戏可执行文件的 Windows 路径。

```sh
open ~/my-game-prefix/drive_c
```

**显示 Metal 性能面板**

```sh
gameportingtoolkit ~/my-game-prefix 'C:\Games\Example\Game.exe'
```

**隐藏性能面板**

```sh
gameportingtoolkit-no-hud ~/my-game-prefix 'C:\Games\Example\Game.exe'
```

**关闭 Wine 事件同步（ESYNC）**

```sh
gameportingtoolkit-no-esync ~/my-game-prefix 'C:\Games\Example\Game.exe'
```

**重新打开 Wine 配置**

```sh
gameportingtoolkit ~/my-game-prefix winecfg
```

<a name="fixes"></a>

## 常见问题

[English](./README.md#fixes) · [↑ 返回顶部](#start)

### Windows 内部版本号 19042

若《暗黑破坏神 IV》或《漫威蜘蛛侠：重制版》等游戏提示 Windows 版本过旧，可尝试原文中修改 Wine 注册表两项数值的方法。请先保存进度，退出目标前缀中的所有程序并备份该前缀。对于 Steam 游戏，请将第一行改为 `prefix=~/my-game-prefix`。

```sh
prefix=~/battle-prefix
bin="$(brew --prefix game-porting-toolkit)/bin"
key='HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion'
WINEPREFIX="$prefix" "$bin/wine64" reg add "$key" /v CurrentBuild /t REG_SZ /d 19042 /f
WINEPREFIX="$prefix" "$bin/wine64" reg add "$key" /v CurrentBuildNumber /t REG_SZ /d 19042 /f
WINEPREFIX="$prefix" "$bin/wineserver" -k
```

### 崩溃与卡死

- **Steam 启动后立即退出。** 尝试只保留一台显示器，断开其他显示器。
- **反作弊或数字版权管理报错。** 兼容性因游戏而异。原文提到 Easy Anti-Cheat 和 Denuvo 可能导致游戏无法运行。
- **Wine 无响应。** 以下命令会停止指定前缀中的所有 Wine 进程，未保存的进度可能丢失。战网用户请将路径替换为 `~/battle-prefix`。

```sh
WINEPREFIX=~/my-game-prefix "$(brew --prefix game-porting-toolkit)/bin/wineserver" -k
```

<a name="games"></a>

## 游戏兼容性

[English](./README.md#games) · [↑ 返回顶部](#start)

以下 38 条记录沿用原文评级。**完美**表示未报告问题，**可玩**表示存在限制但可以游玩，**能运行**仅表示可以启动。游戏更新和硬件差异都可能影响结果。

| 游戏 | 原文评级 |
| --- | --- |
| 帝国时代 II | 可玩 |
| Astroneer | 完美 |
| Batman: Arkham Knight | 完美 |
| BioShock Infinite | 能运行 |
| Codename: Loop | 完美 |
| Cogmind | 完美 |
| Control | 完美 |
| 赛博朋克 2077 | 完美 |
| 暗黑破坏神 IV | 完美 |
| Disco Elysium | 完美 |
| 艾尔登法环 | 完美 |
| EVE Online | 完美 |
| Fallout: New Vegas | 可玩 |
| 最终幻想 VII 重制版 Intergrade | 完美 |
| 最终幻想 XIV | 完美 |
| Freeways | 完美 |
| 原神 | 完美 |
| GTA V | 完美 |
| 光环 3 | 可玩 |
| Hatsune Miku: Project DIVA Mega Mix+ | 完美 |
| Hogwarts Legacy | 可玩 |
| Jazz Jackrabbit 2 | 完美 |
| L.A. Noire | 能运行 |
| Magicite | 完美 |
| One Piece Odyssey | 完美 |
| osu! | 完美 |
| Outer Wilds | 可玩 |
| 传送门 | 可玩 |
| 传送门 2 | 可玩 |
| Q.U.B.E. | 完美 |
| Risk of Rain 2 | 完美 |
| Rocket League | 可玩 |
| Satisfactory | 可玩 |
| Spore | 完美 |
| 模拟人生 4 | 完美 |
| 巫师 3 | 可玩 |
| Valheim | 可玩 |
| XIII | 完美 |

---

[English](./README.md)　|　**简体中文**
