# Instalação

PalDefender funciona em servidores dedicados Windows e, **desde a v1.9.4, nativamente em servidores dedicados Linux**. Executar o servidor Windows e o PalDefender no Linux através do Wine ou Proton continua funcionando.

A instalação de um servidor Palworld em si não é abordada aqui. Sugerimos adquirir um servidor da Qonzer seguindo as [instruções de desconto](./Partnerships.md).

---

## Windows

1. Baixe <span class="file">PalDefender_Windows.zip</span> de <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub versões</a>.
2. Extraia o conteúdo de <span class="file">PalDefender_Windows.zip</span> (<span class="file">PalDefender.dll</span> e <span class="file">d3d9.dll</span>) e coloque-o em seu subdiretório PalServer:
<span class="path">.../Pal/Binaries/Win64/</span>
3. Sua estrutura deve ficar assim:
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
4. Inicie seu servidor uma vez para gerar a estrutura do arquivo PalDefender em <span class="path">.../Pal/Binaries/Win64/PalDefender/</span> (veja acima)
5. Revise `Config.json` e edite-o para seu servidor. A lista de permissões do jogador está desabilitada por padrão; habilite-o se pretende operar um servidor private/approved-player.

---

## Linux

!!! note "Requisitos"
    - **PalDefender v1.9.4 ou mais recente.** Versões anteriores só funcionam no Linux através do [Wine ou Proton](#linux-wineproton).
    - O servidor dedicado Linux **x86-64**. A versão ARM64 do servidor não é suportada.
    - `libcurl4` para o heartbeat e os webhooks do Discord, por exemplo `sudo apt install libcurl4` no Debian e Ubuntu. Sem ele, o servidor e o PalDefender continuam funcionando; apenas esses dois recursos ficam desativados.

1. Baixe <span class="file">PalDefender_Linux.zip</span> de <a href="https://github.com/Ultimeit/PalDefender/releases/latest/" target="_blank">GitHub versões</a>.
2. Extraia <span class="file">PalDefender.so</span> de <span class="file">PalDefender_Linux.zip</span> e coloque-o em seu subdiretório PalServer:
<span class="path">.../Pal/Binaries/Linux/</span>
3. Sua estrutura deve ficar assim:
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
4. Inicie o servidor com o PalDefender pré-carregado. `LD_PRELOAD` precisa do **caminho completo** até <span class="file">PalDefender.so</span>:

    ```sh
    LD_PRELOAD="/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so" ./PalServer.sh
    ```

    O PalDefender só inicia dentro do próprio servidor Palworld, então os programas auxiliares que o `PalServer.sh` executa não são afetados. Se você inicia o servidor pelo systemd, adicione a variável na seção `[Service]` da sua unit:

    ```ini
    Environment="LD_PRELOAD=/path/to/Palworld_Server/Pal/Binaries/Linux/PalDefender.so"
    ```

5. A primeira inicialização gera a estrutura de arquivos do PalDefender em <span class="path">.../Pal/Binaries/Linux/PalDefender/</span> (veja acima). O PalDefender guarda seus arquivos ao lado de <span class="file">PalDefender.so</span>, então o usuário que executa o servidor precisa de **permissão de escrita** nessa pasta.
6. Revise `Config.json` e edite-o para seu servidor. A lista de permissões do jogador está desabilitada por padrão; habilite-o se pretende operar um servidor private/approved-player.

!!! tip "O PalDefender está rodando?"
    O console do servidor mostra `PalDefender Anti Cheat v<version> loaded!` quando o PalDefender inicia. `PalDefender failed to run on this server.` geralmente significa que ele não conseguiu criar sua pasta; verifique a permissão de escrita do passo 5.

---

## Linux (Wine/Proton)

Se você executa o servidor **Windows** no Linux através do Wine ou Proton, o PalDefender também funciona nele, em qualquer versão.

Wine ou Proton **devem** estar instalados, caso contrário as etapas a seguir não funcionarão.

A configuração do servidor Palworld em Linux **não é gerenciada por PalDefender** e deve ser tratada manualmente por você (configuração de Wine/Proton, inicialização do servidor, etc.).

Assim que o servidor estiver funcionando corretamente no Wine ou Proton, você pode **seguir exatamente as instruções de instalação do Windows**, pois a configuração do PalDefender em si é idêntica.
