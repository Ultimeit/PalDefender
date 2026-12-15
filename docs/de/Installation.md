# Installation

PalDefender läuft auf Windows-Dedicated-Servern und **seit v1.9.4 auch nativ auf Linux-Dedicated-Servern**. Den Windows-Server samt PalDefender unter Linux über Wine oder Proton zu betreiben, funktioniert weiterhin.

Die Installation des Palworld-Servers selbst wird hier nicht behandelt. Wir empfehlen einen Server von Qonzer; folge dafür diesen [Schritten](./Partnerships.md).

---

## Windows

1. Lade <span class="file">PalDefender_Windows.zip</span> von <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub/releases</a> herunter.
2. Entpacke den Inhalt von <span class="file">PalDefender_Windows.zip</span> (<span class="file">PalDefender.dll</span> und <span class="file">d3d9.dll</span>) und lege ihn in dein PalServer-Unterverzeichnis:
<span class="path">.../Pal/Binaries/Win64/</span>
3. Deine Struktur sollte so aussehen:
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Win64
│   │       ├── config/
│   │       ├── PalDefender/                      // Wird generiert (Schritt 4)
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.dll                   << Hier ablegen (Schritt 2)
│   │       ├── d3d9.dll                          << Hier ablegen (Schritt 2)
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
4. Starte deinen Server einmal, damit PalDefender die Dateistruktur unter <span class="path">.../Pal/Binaries/Win64/PalDefender/</span> erzeugt (siehe oben).
5. Passe die Konfiguration nach deinen Wuenschen an. Wir empfehlen, die Whitelist zu aktivieren.

---

## Linux

!!! note "Voraussetzungen"
    - **PalDefender v1.9.4 oder neuer.** Ältere Versionen laufen unter Linux nur über [Wine oder Proton](#linux-wineproton).
    - Der **x86-64**-Linux-Dedicated-Server. Der ARM64-Build des Servers wird nicht unterstützt.
    - `libcurl4` für den Heartbeat und die Discord-Webhooks, z. B. `sudo apt install libcurl4` unter Debian und Ubuntu. Ohne `libcurl4` laufen Server und PalDefender trotzdem, nur diese beiden Funktionen bleiben aus.

1. Lade <span class="file">PalDefender_Linux.zip</span> von <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub/releases</a> herunter.
2. Entpacke <span class="file">PalDefender.so</span> aus <span class="file">PalDefender_Linux.zip</span> und lege die Datei in dein PalServer-Unterverzeichnis:
<span class="path">.../Pal/Binaries/Linux/</span>
3. Deine Struktur sollte so aussehen:
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Linux
│   │       ├── PalDefender/                      // Wird generiert (Schritt 5)
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.so                    << Hier ablegen (Schritt 2)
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
4. Starte den Server mit vorgeladenem PalDefender. `LD_PRELOAD` braucht den **vollständigen Pfad** zu <span class="file">PalDefender.so</span>:

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    PalDefender startet nur im Palworld-Server selbst, die Hilfsprogramme, die `PalServer.sh` aufruft, sind also nicht betroffen. Wenn du den Server über systemd startest, trage die Variable stattdessen im Abschnitt `[Service]` deiner Unit ein:

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. Beim ersten Start erzeugt PalDefender die Dateistruktur unter <span class="path">.../Pal/Binaries/Linux/PalDefender/</span> (siehe oben). PalDefender legt seine Dateien neben <span class="file">PalDefender.so</span> ab, deshalb braucht der Benutzer, unter dem der Server läuft, **Schreibrechte** für diesen Ordner.
6. Passe die Konfiguration nach deinen Wuenschen an. Wir empfehlen, die Whitelist zu aktivieren.

!!! tip "Läuft PalDefender?"
    Die Serverkonsole zeigt `PalDefender Anti Cheat v<version> loaded!`, sobald PalDefender gestartet ist. `PalDefender failed to run on this server.` bedeutet meist, dass PalDefender seinen Ordner nicht anlegen konnte; prüfe dann die Schreibrechte aus Schritt 5.

---

## Linux (Wine/Proton)

Wenn du den **Windows**-Server unter Linux über Wine oder Proton betreibst, funktioniert PalDefender dort ebenfalls, mit jeder Version.

Wine oder Proton **muss** installiert sein, sonst funktionieren die folgenden Schritte nicht.

Die Palworld-Servereinrichtung unter Linux wird **nicht von PalDefender verwaltet** und muss von dir manuell vorgenommen werden (Wine-/Proton-Konfiguration, Serverstart usw.).

Sobald der Server korrekt unter Wine oder Proton läuft, kannst du **exakt der Windows-Installationsanleitung folgen**, da die PalDefender-Einrichtung identisch ist.
