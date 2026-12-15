# Installation

PalDefender runs on Windows dedicated servers and, **since v1.9.4, natively on Linux dedicated servers**. Running the Windows server and PalDefender through Wine or Proton on Linux still works as well.

Installing a Palworld server itself is not covered here. We suggest getting a server from Qonzer by following the [discount instructions](./Partnerships.md#how-to-get-the-permanent-15-discount).

---

## Windows

1. Download <span class="file">PalDefender_Windows.zip</span> from <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub Releases</a>.
2. Extract the contents of <span class="file">PalDefender_Windows.zip</span> (<span class="file">PalDefender.dll</span> and <span class="file">d3d9.dll</span>) and place them into your PalServer sub-directory:
<span class="path">.../Pal/Binaries/Win64/</span>
3. Your structure should look like this:
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Win64
│   │       ├── config/
│   │       ├── PalDefender/                      // Will be generated (Step 4)
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.dll                   << Put here (Step 2)
│   │       ├── d3d9.dll                          << Put here (Step 2)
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
4. Start your server once to generate the PalDefender file structure at <span class="path">.../Pal/Binaries/Win64/PalDefender/</span> (see above)
5. Review `Config.json` and edit it for your server. The player whitelist is disabled by default; enable it if you intend to operate a private/approved-player server.

---

## Linux

!!! note "Requirements"
    - **PalDefender v1.9.4 or newer.** Older versions only run on Linux through [Wine or Proton](#linux-wineproton).
    - The **x86-64** Linux dedicated server. The ARM64 server build is not supported.
    - `libcurl4` for the heartbeat and Discord webhooks, e.g. `sudo apt install libcurl4` on Debian and Ubuntu. Without it the server and PalDefender still run, only those two features stay off.

1. Download <span class="file">PalDefender_Linux.zip</span> from <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub Releases</a>.
2. Extract <span class="file">PalDefender.so</span> from <span class="file">PalDefender_Linux.zip</span> and place it into your PalServer sub-directory:
<span class="path">.../Pal/Binaries/Linux/</span>
3. Your structure should look like this:
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Linux
│   │       ├── PalDefender/                      // Will be generated (Step 5)
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.so                    << Put here (Step 2)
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
4. Start the server with PalDefender preloaded. `LD_PRELOAD` needs the **full path** to <span class="file">PalDefender.so</span>:

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    PalDefender only starts inside the Palworld server itself, so the helper programs `PalServer.sh` runs are not affected. If you start the server through systemd, add the variable to the `[Service]` section of your unit instead:

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. The first start generates the PalDefender file structure at <span class="path">.../Pal/Binaries/Linux/PalDefender/</span> (see above). PalDefender keeps its files next to <span class="file">PalDefender.so</span>, so the user that runs the server needs **write access** to that folder.
6. Review `Config.json` and edit it for your server. The player whitelist is disabled by default; enable it if you intend to operate a private/approved-player server.

!!! tip "Is PalDefender running?"
    The server console shows `PalDefender Anti Cheat v<version> loaded!` once PalDefender has started. `PalDefender failed to run on this server.` usually means it could not create its folder; check the write access from step 5.

---

## Linux (Wine/Proton)

If you run the **Windows** server on Linux through Wine or Proton, PalDefender works there too, with every version.

Wine or Proton **must** be installed, otherwise the following steps will not work.

The Palworld server setup on Linux is **not managed by PalDefender** and must be handled manually by you (Wine/Proton configuration, server startup, etc.).

Once the server is running correctly under Wine or Proton, you can **follow the Windows installation instructions exactly**, as the PalDefender setup itself is identical.
