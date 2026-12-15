# Instalacja

PalDefender działa na serwerach dedykowanych Windows, a **od wersji v1.9.4 także natywnie na serwerach dedykowanych Linux**. Uruchamianie windowsowej wersji serwera i PalDefender w systemie Linux przez Wine lub Proton nadal działa.

Ta strona nie opisuje instalacji samego serwera Palworld. Polecamy serwer w Qonzer — skorzystaj z [instrukcji uzyskania rabatu](./Partnerships.md#permanent-discount).

---

## Windows

1. Pobierz <span class="file">PalDefender_Windows.zip</span> ze strony <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">wydań na GitHubie</a>.
2. Rozpakuj <span class="file">PalDefender_Windows.zip</span> i umieść jego zawartość (<span class="file">PalDefender.dll</span> i <span class="file">d3d9.dll</span>) w podkatalogu PalServer:
<span class="path">.../Pal/Binaries/Win64/</span>
3. Struktura katalogów powinna wyglądać następująco:
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Win64
│   │       ├── config/
│   │       ├── PalDefender/                      // Zostanie utworzony (krok 4)
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.dll                   << Umieść tutaj (krok 2)
│   │       ├── d3d9.dll                          << Umieść tutaj (krok 2)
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
4. Uruchom serwer raz, aby utworzyć strukturę plików PalDefender w <span class="path">.../Pal/Binaries/Win64/PalDefender/</span> (patrz wyżej).
5. Sprawdź `Config.json` i dostosuj go do swojego serwera. Lista dozwolonych graczy jest domyślnie wyłączona. Włącz ją, jeśli serwer ma być prywatny lub dostępny tylko dla zatwierdzonych graczy.

---

## Linux

!!! note "Wymagania"
    - **PalDefender v1.9.4 lub nowszy.** Starsze wersje działają w systemie Linux tylko przez [Wine lub Proton](#linux-wineproton).
    - Serwer dedykowany Linux w wersji **x86-64**. Wersja serwera na ARM64 nie jest obsługiwana.
    - `libcurl4` do heartbeatu i webhooków Discorda, np. `sudo apt install libcurl4` w Debianie i Ubuntu. Bez tej biblioteki serwer i PalDefender nadal działają, wyłączone pozostają tylko te dwie funkcje.

1. Pobierz <span class="file">PalDefender_Linux.zip</span> ze strony <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">wydań na GitHubie</a>.
2. Rozpakuj <span class="file">PalDefender.so</span> z <span class="file">PalDefender_Linux.zip</span> i umieść ten plik w podkatalogu PalServer:
<span class="path">.../Pal/Binaries/Linux/</span>
3. Struktura katalogów powinna wyglądać następująco:
```yaml
Palworld_Server/
├── Engine/
├── Pal/
│   ├── Binaries/
│   │   └── Linux
│   │       ├── PalDefender/                      // Zostanie utworzony (krok 5)
│   │       │   ├── Banlist.json
│   │       │   ├── Config.json
│   │       │   ├── Pals/
│   │       │   └── RESTAPI/
│   │       ├── <...>
│   │       ├── PalDefender.so                    << Umieść tutaj (krok 2)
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
4. Uruchom serwer ze wstępnie załadowanym PalDefender. `LD_PRELOAD` wymaga **pełnej ścieżki** do <span class="file">PalDefender.so</span>:

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    PalDefender uruchamia się tylko w samym serwerze Palworld, więc nie wpływa na programy pomocnicze uruchamiane przez `PalServer.sh`. Jeśli uruchamiasz serwer przez systemd, dodaj zamiast tego zmienną w sekcji `[Service]` pliku jednostki:

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. Przy pierwszym uruchomieniu PalDefender utworzy strukturę plików w <span class="path">.../Pal/Binaries/Linux/PalDefender/</span> (patrz wyżej). PalDefender przechowuje swoje pliki obok <span class="file">PalDefender.so</span>, dlatego użytkownik, na którym działa serwer, potrzebuje **uprawnień do zapisu** w tym folderze.
6. Sprawdź `Config.json` i dostosuj go do swojego serwera. Lista dozwolonych graczy jest domyślnie wyłączona. Włącz ją, jeśli serwer ma być prywatny lub dostępny tylko dla zatwierdzonych graczy.

!!! tip "Czy PalDefender działa?"
    Gdy PalDefender się uruchomi, konsola serwera wyświetli `PalDefender Anti Cheat v<version> loaded!`. Komunikat `PalDefender failed to run on this server.` zwykle oznacza, że PalDefender nie mógł utworzyć swojego folderu. Sprawdź wtedy uprawnienia do zapisu z kroku 5.

---

## Linux (Wine/Proton)

Jeśli uruchamiasz **windowsową** wersję serwera w systemie Linux przez Wine lub Proton, PalDefender działa tam również, w każdej wersji.

Wine lub Proton **musi** być zainstalowany. Bez niego poniższe kroki nie zadziałają.

PalDefender **nie zarządza konfiguracją serwera Palworld w systemie Linux**. Konfigurację Wine/Proton, uruchamianie serwera i pozostałe czynności musisz wykonać samodzielnie.

Gdy serwer działa poprawnie przez Wine lub Proton, **wykonaj te same kroki instalacji co w systemie Windows**. Instalacja samego PalDefender przebiega identycznie.
