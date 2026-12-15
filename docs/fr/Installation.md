# Mise en place

PalDefender fonctionne sur les serveurs dédiés Windows et, **depuis la v1.9.4, nativement sur les serveurs dédiés Linux**. Exécuter le serveur Windows et PalDefender sous Linux via Wine ou Proton fonctionne toujours.

L'installation d'un serveur Palworld lui-même n'est pas abordée ici. Nous vous suggérons d'obtenir un serveur auprès de Qonzer en suivant les [instructions de remise](./Partnerships.md).

---

## Windows

1. Téléchargez <span class="file">PalDefender_Windows.zip</span> à partir des versions <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub</a>.
2. Extrayez le contenu de <span class="file">PalDefender_Windows.zip</span> (<span class="file">PalDefender.dll</span> et <span class="file">d3d9.dll</span>) et placez-le dans votre sous-répertoire PalServer :
<span class="path">.../Pal/Binaries/Win64/</span>
3. Votre structure devrait ressembler à ceci :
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
4. Démarrez votre serveur une fois pour générer la structure de fichiers PalDefender à <span class="path">.../Pal/Binaries/Win64/PalDefender/</span> (voir ci-dessus)
5. Vérifiez `Config.json` et modifiez-le pour votre serveur. La liste blanche des joueurs est désactivée par défaut ; activez-le si vous avez l’intention d’exploiter un serveur private/approved-player.

---

## Linux

!!! note "Prérequis"
    - **PalDefender v1.9.4 ou plus récent.** Les versions antérieures ne fonctionnent sous Linux que via [Wine ou Proton](#linux-wineproton).
    - Le serveur dédié Linux **x86-64**. La version ARM64 du serveur n'est pas prise en charge.
    - `libcurl4` pour le heartbeat et les webhooks Discord, par exemple `sudo apt install libcurl4` sous Debian et Ubuntu. Sans lui, le serveur et PalDefender fonctionnent quand même ; seules ces deux fonctionnalités restent désactivées.

1. Téléchargez <span class="file">PalDefender_Linux.zip</span> à partir des versions <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub</a>.
2. Extrayez <span class="file">PalDefender.so</span> de <span class="file">PalDefender_Linux.zip</span> et placez-le dans votre sous-répertoire PalServer :
<span class="path">.../Pal/Binaries/Linux/</span>
3. Votre structure devrait ressembler à ceci :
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
4. Démarrez le serveur avec PalDefender préchargé. `LD_PRELOAD` a besoin du **chemin complet** vers <span class="file">PalDefender.so</span> :

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    PalDefender ne démarre que dans le serveur Palworld lui-même, les programmes auxiliaires lancés par `PalServer.sh` ne sont donc pas concernés. Si vous démarrez le serveur via systemd, ajoutez plutôt la variable dans la section `[Service]` de votre unité :

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. Au premier démarrage, PalDefender génère sa structure de fichiers dans <span class="path">.../Pal/Binaries/Linux/PalDefender/</span> (voir ci-dessus). PalDefender conserve ses fichiers à côté de <span class="file">PalDefender.so</span> : l'utilisateur qui exécute le serveur a donc besoin des **droits d'écriture** sur ce dossier.
6. Vérifiez `Config.json` et modifiez-le pour votre serveur. La liste blanche des joueurs est désactivée par défaut ; activez-le si vous avez l’intention d’exploiter un serveur private/approved-player.

!!! tip "PalDefender est-il lancé ?"
    La console du serveur affiche `PalDefender Anti Cheat v<version> loaded!` une fois PalDefender démarré. `PalDefender failed to run on this server.` signifie généralement qu'il n'a pas pu créer son dossier ; vérifiez les droits d'écriture de l'étape 5.

---

## Linux (Wine/Proton)

Si vous exécutez le serveur **Windows** sous Linux via Wine ou Proton, PalDefender y fonctionne aussi, quelle que soit la version.

Wine ou Proton **doivent** être installés, sinon les étapes suivantes ne fonctionneront pas.

La configuration du serveur Palworld sur Linux n'est **pas gérée par PalDefender** et doit être gérée manuellement par vous (configuration Wine/Proton, démarrage du serveur, etc.).

Une fois que le serveur fonctionne correctement sous Wine ou Proton, vous pouvez **suivre exactement les instructions d'installation de Windows**, car la configuration de PalDefender elle-même est identique.
