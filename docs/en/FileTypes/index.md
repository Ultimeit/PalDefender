# 📁 File Types

**PalDefender** supports a range of custom file types that can be used to configure your server’s behavior and extend its features.
Currently supported:
* `Config.json`
* `WhiteList.json`
* `Banlist.json`
* `Players.json`
* `PalTemplate.json`
* `PalSummon.json`
* `Pals/ImportRules/*.json`
* `RESTAPI/RESTConfig.json`
* `RESTAPI/Tokens/*.json`

---

## ⚡ Quick Overview

### 🛠️ [Config.json](./Config.md)

Controls server behavior, moderation, logging, and admin settings.

* **Security:** Anti-cheat (warn, kick, ban, IP-ban), name/word filtering, SteamID protection, illegal stat/item checks.
* **Logging:** Tracks chat, RCON, logins, deaths, summons, building activity, oilrig events.
* **Admin:** IP whitelisting, auto-login, godmode/cheats, visibility of admin actions.
* **Announcements:** MOTD, player deaths, summons, punishments, and loot events.
* **Chat & Gameplay Limits:** Message length, cooldown bypass, PvP/PvE damage caps, tree cutting limit.
* **Misc:** RCON base64 support, startup failure handling, optional Chinese command mode.

---

### 👥 `WhiteList.json`

Defines who is allowed to join the server.
Supports both **User IDs** and **IP addresses** (including masked ranges).

---

### 🚫 `Banlist.json`

Stores PalDefender ban records used by ban, unban, IP-ban, and REST punishment tools.

* Prefer `/ban`, `/unban`, `/banip`, `/unbanip`, or the REST API instead of editing this file manually.
* If you must edit it manually, stop the server first or reload configuration after changes.
* If PalDefender cannot read this file (or `WhiteList.json`), for example after a typo, it keeps the entries it has and does not save over the file. Fix the file, then use `/reloadcfg`.

---

### 👤 `Players.json`

Lists every player who has joined the server, also players who are offline.

* For each account: every name and IP address it used, with when it was first and last seen.
* Players who share an IP address, like a household, stay separate.
* PalDefender saves it every 30 seconds and soon after a player leaves. Set `savePlayerIPs` to `false` in `Config.json` to leave the IP addresses out.
* If PalDefender cannot read the file, it renames it to `Players.json.broken` and starts a new list.

---

### 🧬 [PalTemplate.json](./PalTemplate.md)

Used for spawning or giving customized Pals via commands.

* Defines the Pal’s **ID, nickname, gender, stats (HP/SP/MP), hunger, sanity, shiny status, skills, IVs, passives**, and more.
* Allows full customization of a Pal’s **combat, utility, and work traits**.

---

### 📍 [PalSummon.json](./PalSummon.md)

Spawns a custom Pal at a specific location.

* References a `PalTemplate`, sets **world position (X, Y, Z)**.
* Configures flags such as **uncapturable** and disables specific **status effects** (e.g., poison, drowning, burn, etc.).

---

### 🧾 [Pals/ImportRules/*.json](./PalImportRules.md)

Controls how custom Pal templates are accepted.

* Set global limits in `Pals/ImportRules/Default.json`.
* Add per-Pal overrides with files such as `Pals/ImportRules/Anubis.json`.
* Choose whether over-limit values are blocked or clamped.
* Choose whether disallowed passives block imports or are removed.

---

### 🌐 REST API config files

REST API configuration lives in `RESTAPI/RESTConfig.json`, while bearer tokens live in `RESTAPI/Tokens/*.json`.

* `RESTConfig.json` controls whether the API is enabled, the bind address, port, console logging, and CORS settings.
* Each token file should contain a private token and permissions. Do not share token values publicly.
