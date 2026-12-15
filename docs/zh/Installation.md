# 安装

PalDefender 可在 Windows 专用服务器上运行，并且**自 v1.9.4 起也可原生运行在 Linux 专用服务器上**。在 Linux 上通过 Wine 或 Proton 运行 Windows 服务器和 PalDefender 的方式仍然可用。

这里不介绍 Palworld 服务器本身的安装。我们建议使用 Qonzer 服务器，并按照这些[步骤](./Partnerships.md)操作。

---

## Windows

1. 从 <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub/releases</a> 下载 <span class="file">PalDefender_Windows.zip</span>。
2. 解压 <span class="file">PalDefender_Windows.zip</span>，并将内容（<span class="file">PalDefender.dll</span> 和 <span class="file">d3d9.dll</span>）放入 PalServer 子目录：
<span class="path">.../Pal/Binaries/Win64/</span>
3. 目录结构应如下所示：
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Win64
│   │       ├── config/
│   │       ├── PalDefender/                      // 将会生成（步骤 4）
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.dll                   << 放在这里（步骤 2）
│   │       ├── d3d9.dll                          << 放在这里（步骤 2）
│   │       ├── PalServer-Win64-Shipping-Cmd.exe
│   │       └── PalServer-Win64-Shipping.exe
│   ├── Content/
│   ├── Plugins/
│   └── Saved/
│       ├── Config/
│       │   ├── CrashReportClient/
│       │   └── WindowsServer/
│       │       ├── GameUserSettings.ini
│       │       ├── <...>
│       │       └── PalWorldSettings.ini
│       ├── Crashes/
│       ├── <...>
│       └── SaveGames/
│           ├── 0/<WorldGUID>/
│           │     ├── backup/
│           │     ├── Players/
│           │     ├── Level.sav
│           │     └── LevelMeta.sav
├── PalServer.exe
├── steamclient.dll
└── <...>
```
4. 启动服务器一次，让 PalDefender 在 <span class="path">.../Pal/Binaries/Win64/PalDefender/</span> 生成文件结构（见上方）。
5. 按你的需求编辑配置。我们建议启用白名单。

---

## Linux

!!! note "要求"
    - **PalDefender v1.9.4 或更新版本。** 更早的版本在 Linux 上只能通过 [Wine 或 Proton](#linux-wineproton) 运行。
    - **x86-64** 版 Linux 专用服务器。不支持 ARM64 版服务器。
    - 心跳和 Discord Webhook 需要 `libcurl4`，例如在 Debian 和 Ubuntu 上运行 `sudo apt install libcurl4`。没有它，服务器和 PalDefender 依然可以运行，只是这两项功能不可用。

1. 从 <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub/releases</a> 下载 <span class="file">PalDefender_Linux.zip</span>。
2. 从 <span class="file">PalDefender_Linux.zip</span> 中解压出 <span class="file">PalDefender.so</span>，并将其放入 PalServer 子目录：
<span class="path">.../Pal/Binaries/Linux/</span>
3. 目录结构应如下所示：
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Linux
│   │       ├── PalDefender/                      // 将会生成（步骤 5）
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.so                    << 放在这里（步骤 2）
│   │       └── PalServer-Linux-Shipping
│   ├── Content/
│   └── Saved/
│       ├── Config/
│       │   └── LinuxServer/
│       │       ├── GameUserSettings.ini
│       │       ├── <...>
│       │       └── PalWorldSettings.ini
│       ├── <...>
│       └── SaveGames/
├── PalServer.sh
└── <...>
```
4. 以预加载 PalDefender 的方式启动服务器。`LD_PRELOAD` 需要 <span class="file">PalDefender.so</span> 的**完整路径**：

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    PalDefender 只会在 Palworld 服务器本身中启动，因此 `PalServer.sh` 运行的辅助程序不受影响。如果你通过 systemd 启动服务器，请改为在 unit 文件的 `[Service]` 部分添加该变量：

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. 首次启动时，PalDefender 会在 <span class="path">.../Pal/Binaries/Linux/PalDefender/</span> 生成文件结构（见上方）。PalDefender 会把文件保存在 <span class="file">PalDefender.so</span> 所在的文件夹中，因此运行服务器的用户需要对该文件夹拥有**写入权限**。
6. 按你的需求编辑配置。我们建议启用白名单。

!!! tip "PalDefender 是否在运行？"
    PalDefender 启动后，服务器控制台会显示 `PalDefender Anti Cheat v<version> loaded!`。如果显示 `PalDefender failed to run on this server.`，通常表示它无法创建自己的文件夹，请检查第 5 步中的写入权限。

---

## Linux (Wine/Proton)

如果你在 Linux 上通过 Wine 或 Proton 运行 **Windows** 服务器，PalDefender 在那里同样可用，适用于所有版本。

必须安装 Wine 或 Proton，否则以下步骤无法工作。

Linux 上的 Palworld 服务器设置**不由 PalDefender 管理**，需要你手动处理（Wine/Proton 配置、服务器启动等）。

当服务器能在 Wine 或 Proton 下正常运行后，你可以**完全按照 Windows 安装说明操作**，因为 PalDefender 本身的设置流程相同。
