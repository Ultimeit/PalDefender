# インストール

PalDefender は Windows の専用サーバーで動作し、**v1.9.4 からは Linux の専用サーバーでもネイティブに動作します**。Linux 上で Wine または Proton を介して Windows サーバーと PalDefender を実行する方法も引き続き使えます。

Palworld サーバー自体のインストールについては、ここでは説明しません。[割引手順](./Partnerships.md)に従って、Qonzer からサーバーを入手することをお勧めします。

---

## Windows

1. <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub リリース</a> から <span class="file">PalDefender_Windows.zip</span> をダウンロードします。
2. <span class="file">PalDefender_Windows.zip</span> の内容 (<span class="file">PalDefender.dll</span> と <span class="file">d3d9.dll</span>) を抽出し、PalServer サブディレクトリに配置します。
<span class="path">.../Pal/Binaries/Win64/</span>
3. 構造は次のようになります。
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
4. サーバーを一度起動して、<span class="path">.../Pal/Binaries/Win64/PalDefender/</span> に PalDefender ファイル構造を生成します (上記を参照)。
5. `Config.json` を確認し、サーバーに合わせて編集します。プレーヤーのホワイトリストはデフォルトでは無効になっています。プライベート/承認済みプレーヤーサーバーを操作する場合は、これを有効にしてください。

---

## Linux

!!! note "必要条件"
    - **PalDefender v1.9.4 以降。** それより古いバージョンは、Linux では [Wine または Proton](#linux-wineproton) を介してのみ動作します。
    - **x86-64** 版の Linux 専用サーバー。ARM64 版のサーバーには対応していません。
    - ハートビートと Discord Webhook 用の `libcurl4` (Debian や Ubuntu では `sudo apt install libcurl4` など)。これがなくてもサーバーと PalDefender は動作しますが、この 2 つの機能は無効になります。

1. <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub リリース</a> から <span class="file">PalDefender_Linux.zip</span> をダウンロードします。
2. <span class="file">PalDefender_Linux.zip</span> から <span class="file">PalDefender.so</span> を抽出し、PalServer サブディレクトリに配置します。
<span class="path">.../Pal/Binaries/Linux/</span>
3. 構造は次のようになります。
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
4. PalDefender をプリロードしてサーバーを起動します。`LD_PRELOAD` には <span class="file">PalDefender.so</span> への**フルパス**が必要です。

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    PalDefender は Palworld サーバー本体の中でのみ起動するため、`PalServer.sh` が実行する補助プログラムには影響しません。systemd でサーバーを起動する場合は、代わりにユニットの `[Service]` セクションに変数を追加します。

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. 初回起動時に、<span class="path">.../Pal/Binaries/Linux/PalDefender/</span> に PalDefender のファイル構造が生成されます (上記を参照)。PalDefender は <span class="file">PalDefender.so</span> と同じフォルダーにファイルを保存するため、サーバーを実行するユーザーにはそのフォルダーへの**書き込み権限**が必要です。
6. `Config.json` を確認し、サーバーに合わせて編集します。プレーヤーのホワイトリストはデフォルトでは無効になっています。プライベート/承認済みプレーヤーサーバーを操作する場合は、これを有効にしてください。

!!! tip "PalDefender は動作していますか？"
    PalDefender が起動すると、サーバーコンソールに `PalDefender Anti Cheat v<version> loaded!` と表示されます。`PalDefender failed to run on this server.` と表示される場合は、通常 PalDefender が自身のフォルダーを作成できなかったことを意味します。手順 5 の書き込み権限を確認してください。

---

## Linux (Wine/Proton)

Wine または Proton を介して Linux 上で **Windows** サーバーを実行している場合も、PalDefender はすべてのバージョンで動作します。

Wine または Proton **がインストールされている必要があります**。インストールされていないと、次の手順が機能しません。

Linux 上の Palworld サーバー セットアップは **PalDefender** によって管理されず、手動で処理する必要があります (Wine/Proton の構成、サーバーの起動など)。

Wine または Proton でサーバーが正しく実行されたら、PalDefender セットアップ自体は同一であるため、**Windows のインストール手順に正確に従うことができます**。
