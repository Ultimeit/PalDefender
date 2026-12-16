# Funktionen und aktueller Stand

Diese Seite fasst die benutzerrelevanten Funktionsschalter in PalDefender 1.10.1 zusammen. Die genauen Standardwerte findest du unter [`Config.json`](./FileTypes/Config.md).

## Aktive Schutzfunktionen

- Damage-, Stamina-, Ammo- und BaseCamp-Dupe-Erkennung können unabhängig voneinander aktiviert oder deaktiviert werden.
- Anti-Vacuum blockiert verdächtige Aufnahmeversuche aus der Ferne für normale Gegenstände, Pal-Eier, Relikte und Notizen. Administratoren umgehen unterstützte Prüfungen, wenn `allowAdminCheats` aktiviert ist.
- Prüfungen für ungültige Gegenstände, Pal-Werte, Werkbankrezepte, Doctor Surgi, Notfall-Respawn und weitere Serveraktionen bleiben Bestandteil der zentralen Validierung.
- `BannedCampWorker` verhindert, dass konfigurierte Character-IDs an einer Basis eingesetzt werden.
- Seit 1.10.0 hat jede Cheat-Prüfung einen eigenen Schalter in `Config.json`, zum Beispiel `flyDetectionEnabled` oder `inventoryProtectionEnabled`. Alle Prüfungen sind standardmäßig an.
- Spieler können die Items anderer Spieler, die online sind, weder auf dem Flohmarkt noch im Inventar wegnehmen oder zerstören. Solche Versuche werden blockiert und gemeldet.

Die alte, durch die `antiDupe...`-Schlüssel gesteuerte Funktion ist im aktuellen Release-Build deaktiviert. Die neuere BaseCamp-Dupe-Erkennung ist davon unabhängig und wird über `baseCampDupeDetectionEnabled` gesteuert.

## Administration und Events

- `/admingun` (`/agun`) gibt einem aktiven Administrator die geschützte [Admin-Waffe](./Commands/index.md).
- `/setting` kann unterstützte Palworld-Live-Einstellungen anzeigen oder vorübergehend ändern.
- `/findbases` bietet eine interaktive Prüfliste für leere bzw. inaktive Basen.
- PalSummons unterstützen Begegnungsnamen, KI-/Schadensmesser-Steuerung, Statusmultiplikatoren, bedingtes Fangen, Ranglisten und konfigurierbare Belohnungen. Siehe [`PalSummon.json`](./FileTypes/PalSummon.md).
- `logFleaMarket` protokolliert Angebote und Käufe auf dem Flohmarkt. `logSummonDamage` protokolliert jeden Treffer an und von beschworenen Pals in `Logs/SummonDamage`, und `logAllDamage` (standardmäßig aus) protokolliert jeden Treffer in `Logs/Damage`.
- `Players.json` listet jeden Spieler, der beigetreten ist, mit den Namen und IP-Adressen, die er benutzt hat. `savePlayerIPs` lässt die IP-Adressen weg. Siehe [Dateitypen](./FileTypes/index.md).
- Discord-Ziele werden unter `PalWebhooks` konfiguriert und unterstützen Chat, Befehle, Todesfälle, Verbindungen, Summons, Oil-Rig-Ereignisse und AntiCheat-Erkennungen.

## Heartbeat

Release-Builds senden nach dem Spielstart alle 10 Sekunden einen Heartbeat an `https://pallink.net/api/heartbeat`. Der Payload enthält World/Server-GUID, Ländercode der Betriebssystem-Locale, PalDefender- und Palworld-Version, Windows/Wine/Proton-Plattform, Prozesslaufzeit sowie Online-, Maximum- und Gesamtzahl eindeutiger Spieler. Spielernamen, Spieler-Account-IDs, Spieler-IP-Adressen, Chatnachrichten und Speicherinhalte sind nicht enthalten. Debug-Builds senden keinen Heartbeat.

## REST API

Die authentifizierte REST API unterstützt Spieler-, Pal-, Inventar-, Technologie-, Fortschritts-, Gilden-, Bann-, Nachrichten-, Belohnungs- und Moderationsabläufe. Version 1.9.0 ergänzt außerdem [`POST /summon/pal`](./RESTAPI/Endpoints/summon-pal.md) und [`POST /summon/npc`](./RESTAPI/Endpoints/summon-npc.md).
