# Установка

PalDefender работает на выделенных серверах Windows и, **начиная с v1.9.4, нативно на выделенных серверах Linux**. Запуск сервера Windows и PalDefender на Linux через Wine или Proton по-прежнему работает.

Установка самого сервера Palworld здесь не рассматривается. Мы предлагаем приобрести сервер у Qonzer, следуя [инструкциям по получению скидки](./Partnerships.md).

---

## Windows

1. Загрузите <span class="file">PalDefender_Windows.zip</span> из <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub Releases</a>.
2. Извлеките содержимое <span class="file">PalDefender_Windows.zip</span> (<span class="file">PalDefender.dll</span> и <span class="file">d3d9.dll</span>) и поместите его в подкаталог PalServer:
<span class="path">.../Pal/Binaries/Win64/</span>
3. Ваша структура должна выглядеть так:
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
4. Запустите сервер один раз, чтобы сгенерировать файловую структуру PalDefender по адресу <span class="path">.../Pal/Binaries/Win64/PalDefender/</span> (см. выше).
5. Просмотрите `Config.json` и отредактируйте его для своего сервера. Белый список игроков по умолчанию отключен; включите его, если вы собираетесь использовать сервер private/approved-player.

---

## Linux

!!! note "Требования"
    - **PalDefender v1.9.4 или новее.** Более старые версии работают на Linux только через [Wine или Proton](#linux-wineproton).
    - Выделенный сервер Linux для **x86-64**. Сборка сервера для ARM64 не поддерживается.
    - `libcurl4` для heartbeat и вебхуков Discord, например `sudo apt install libcurl4` в Debian и Ubuntu. Без неё сервер и PalDefender всё равно работают, отключаются только эти две функции.

1. Загрузите <span class="file">PalDefender_Linux.zip</span> из <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub Releases</a>.
2. Извлеките <span class="file">PalDefender.so</span> из <span class="file">PalDefender_Linux.zip</span> и поместите его в подкаталог PalServer:
<span class="path">.../Pal/Binaries/Linux/</span>
3. Ваша структура должна выглядеть так:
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
4. Запустите сервер с предварительно загруженным PalDefender. Для `LD_PRELOAD` нужен **полный путь** к <span class="file">PalDefender.so</span>:

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    PalDefender запускается только внутри самого сервера Palworld, поэтому вспомогательные программы, которые запускает `PalServer.sh`, не затрагиваются. Если вы запускаете сервер через systemd, вместо этого добавьте переменную в раздел `[Service]` вашего юнита:

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. При первом запуске PalDefender создаст свою файловую структуру в <span class="path">.../Pal/Binaries/Linux/PalDefender/</span> (см. выше). PalDefender хранит свои файлы рядом с <span class="file">PalDefender.so</span>, поэтому пользователю, от имени которого работает сервер, нужны **права на запись** в эту папку.
6. Просмотрите `Config.json` и отредактируйте его для своего сервера. Белый список игроков по умолчанию отключен; включите его, если вы собираетесь использовать сервер private/approved-player.

!!! tip "PalDefender запущен?"
    Когда PalDefender запустится, в консоли сервера появится `PalDefender Anti Cheat v<version> loaded!`. Сообщение `PalDefender failed to run on this server.` обычно означает, что PalDefender не смог создать свою папку; проверьте права на запись из шага 5.

---

## Linux (Wine/Proton)

Если вы запускаете сервер **Windows** на Linux через Wine или Proton, PalDefender работает и там, с любой версией.

Wine или Proton **должны** быть установлены, иначе следующие шаги не будут работать.

Настройка сервера Palworld на Linux **не управляется PalDefender** и должна выполняться вами вручную (конфигурация Wine/Proton, запуск сервера и т. д.).

Как только сервер будет корректно работать под Wine или Proton, вы сможете **точно следовать инструкциям по установке Windows**, поскольку сама настройка PalDefender идентична.
