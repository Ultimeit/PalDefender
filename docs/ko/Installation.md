# 설치

PalDefender는 Windows 전용 서버에서 실행되며, **v1.9.4부터는 Linux 전용 서버에서도 네이티브로 실행됩니다**. Linux에서 Wine 또는 Proton을 통해 Windows용 서버와 PalDefender를 실행하는 방법도 계속 사용할 수 있습니다.

Palworld 서버 자체의 설치 방법은 여기서 다루지 않습니다. [할인 적용 안내](./Partnerships.md#permanent-discount)를 따라 Qonzer 서버를 이용하는 것을 권장합니다.

---

## Windows

1. <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub 릴리스</a>에서 <span class="file">PalDefender_Windows.zip</span>을 다운로드하세요.
2. <span class="file">PalDefender_Windows.zip</span>의 압축을 풀고 내용(<span class="file">PalDefender.dll</span>과 <span class="file">d3d9.dll</span>)을 다음 PalServer 하위 디렉터리에 넣으세요.
<span class="path">.../Pal/Binaries/Win64/</span>
3. 디렉터리 구조는 다음과 같아야 합니다.
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Win64
│   │       ├── config/
│   │       ├── PalDefender/                      // 4단계에서 생성됨
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.dll                   << 여기에 넣기 (2단계)
│   │       ├── d3d9.dll                          << 여기에 넣기 (2단계)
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
4. 서버를 한 번 실행하여 <span class="path">.../Pal/Binaries/Win64/PalDefender/</span>에 위에서 안내한 PalDefender 파일 구조를 생성하세요.
5. `Config.json`을 확인하고 서버에 맞게 수정하세요. 플레이어 허용 목록은 기본적으로 꺼져 있습니다. 비공개 서버나 승인된 플레이어만 접속할 수 있는 서버를 운영하려면 켜세요.

---

## Linux

!!! note "요구 사항"
    - **PalDefender v1.9.4 이상.** 이전 버전은 Linux에서 [Wine 또는 Proton](#linux-wineproton)을 통해서만 실행됩니다.
    - **x86-64**용 Linux 전용 서버. ARM64 서버 빌드는 지원하지 않습니다.
    - 하트비트와 Discord 웹훅을 위한 `libcurl4` (예: Debian 및 Ubuntu에서는 `sudo apt install libcurl4`). 없어도 서버와 PalDefender는 실행되지만, 이 두 기능은 꺼진 상태로 남습니다.

1. <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub 릴리스</a>에서 <span class="file">PalDefender_Linux.zip</span>을 다운로드하세요.
2. <span class="file">PalDefender_Linux.zip</span>의 압축을 풀고 <span class="file">PalDefender.so</span>를 다음 PalServer 하위 디렉터리에 넣으세요.
<span class="path">.../Pal/Binaries/Linux/</span>
3. 디렉터리 구조는 다음과 같아야 합니다.
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Linux
│   │       ├── PalDefender/                      // 5단계에서 생성됨
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.so                    << 여기에 넣기 (2단계)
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
4. PalDefender를 미리 로드한 상태로 서버를 실행하세요. `LD_PRELOAD`에는 <span class="file">PalDefender.so</span>의 **전체 경로**가 필요합니다.

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    PalDefender는 Palworld 서버 자체 안에서만 시작되므로 `PalServer.sh`가 실행하는 보조 프로그램에는 영향을 주지 않습니다. systemd로 서버를 실행한다면 대신 유닛의 `[Service]` 섹션에 변수를 추가하세요.

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. 처음 실행하면 <span class="path">.../Pal/Binaries/Linux/PalDefender/</span>에 위에서 안내한 PalDefender 파일 구조가 생성됩니다. PalDefender는 <span class="file">PalDefender.so</span>와 같은 폴더에 파일을 저장하므로, 서버를 실행하는 사용자에게 해당 폴더의 **쓰기 권한**이 있어야 합니다.
6. `Config.json`을 확인하고 서버에 맞게 수정하세요. 플레이어 허용 목록은 기본적으로 꺼져 있습니다. 비공개 서버나 승인된 플레이어만 접속할 수 있는 서버를 운영하려면 켜세요.

!!! tip "PalDefender가 실행 중인가요?"
    PalDefender가 시작되면 서버 콘솔에 `PalDefender Anti Cheat v<version> loaded!`가 표시됩니다. `PalDefender failed to run on this server.`가 표시되면 보통 PalDefender가 자신의 폴더를 만들지 못했다는 뜻입니다. 5단계의 쓰기 권한을 확인하세요.

---

## Linux (Wine/Proton)

Wine 또는 Proton을 통해 Linux에서 **Windows**용 서버를 실행하는 경우에도 PalDefender는 모든 버전에서 작동합니다.

Wine 또는 Proton이 **반드시** 설치되어 있어야 합니다. 설치되어 있지 않으면 다음 절차를 진행할 수 없습니다.

Linux의 Palworld 서버 설정은 **PalDefender가 관리하지 않습니다**. Wine/Proton 설정, 서버 실행 등의 작업은 직접 진행해야 합니다.

Wine 또는 Proton에서 서버가 정상적으로 실행되면 **Windows 설치 절차를 그대로 따르면 됩니다**. PalDefender 자체의 설치 방법은 동일합니다.
