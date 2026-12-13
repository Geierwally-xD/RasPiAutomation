# Historie-Bereinigung: sensible Daten in gepushten Commits

Stand: 2026-12-13. Grundlage ist eine lesende Suche über alle Remote-Refs (`origin/master`, `origin/RasPiMinIMU9V5`) beider Repos. Dieses Dokument enthält bewusst **keine Werte**, nur Pfade, Commits und Schlüsselnamen.

Es wurde noch nichts umgeschrieben, committet oder gepusht. Im C#-Repo sind die Dateien lokal bereits aus dem Index genommen (nicht committet).

**Wichtig: Beide Repos sind öffentlich.** Die Werte in der Historie gelten als bereits kopiert (automatische Suche nach Zugangsdaten auf GitHub). Das Ändern der Zugangsdaten ist deshalb die dringendste und einzig wirksame Maßnahme; das Umschreiben der Historie ergänzt sie nur.

## Warum die Dateien trotz `.gitignore` committet wurden

- `Network.cfg` steht seit 2026-02-15 (`2c23de1`) in `.gitignore`, wurde aber am 2026-07-28 (`bef9d9a`, „generation process adapted“) in Git aufgenommen, und zwar zweimal (`Network.cfg` im Wurzelordner und `JokiAutomation/Network.cfg`). Eine Ignore-Regel verhindert ein normales `git add`, nicht aber `git add -f`. Die Historie zeigt nicht, wie die Aufnahme erzwungen wurde.
- `RaspberryPi.cfg` wurde 2022 (`403e839`) committet. Die Regel (`*.cfg`, `RaspberryPi.cfg`) kam erst am 2026-07-28 hinzu. Eine Regel wirkt nur auf Dateien, die noch nicht getrackt sind.
- Danach wurde jede Änderung an `Network.cfg` (u. a. `1180bc3`, `8fca66d`) mitcommittet, weil die Datei schon im Index stand.

## 1. Zuerst: Zugangsdaten ändern

Die Historie zu bereinigen genügt nicht. Gepushte Werte gelten als kompromittiert.

| Zugang | Wo ändern | Erledigt |
|---|---|---|
| Dropbox App Secret | Dropbox App Console: neu generieren (hohe Priorität, über das Internet nutzbar) | [ ] |
| Dropbox Refresh-Token | Zugriff widerrufen, neu autorisieren (hohe Priorität) | [ ] |
| Dropbox App Key | prüfen; bei Bedarf App neu anlegen | [ ] |
| `USER_Admin`, `USER_SuperUser` | Passwörter in der JokiAutomation-Anwendung ändern; ein Wert wurde zudem im Chat angezeigt (mittlere Priorität) | [ ] |
| Pi-Passwort (Benutzer `pi`) | auf dem Pi (`passwd`); niedrige Priorität, solange der Pi nur im LAN erreichbar ist | [ ] |
| sudo-Passwort | meist identisch mit dem Pi-Passwort; niedrige Priorität | [ ] |
| SSH-Schlüssel | in der Historie nicht gefunden; nur prüfen, ob `KeyPath` auf einen Schlüssel zeigt, der geteilt wurde | [ ] |

## 2. C#-Repo `JokiAutomation` (`github.com/Geierwally-xD/JokiAutomation`)

### Aus der gesamten Historie entfernen (Geheimnisse)

| Pfad | Commits (Auswahl) | Inhalt |
|---|---|---|
| `Network.cfg` | `bef9d9a` (erste Aufnahme), `1180bc3` | `DROPBOX_APP_KEY`, `DROPBOX_APP_SECRET`, `DROPBOX_REFRESH_TOKEN`, `USER_*`, Geräte-IPs |
| `JokiAutomation/Network.cfg` | `bef9d9a`, `1180bc3`, `8fca66d` | wie oben |
| `config/WinForms/RaspberryPi.cfg` | `403e839` (2022) | Pi-Benutzer und Passwort im Klartext, Pi-IP |

### Aus der gesamten Historie entfernen (laufzeit- und nutzerbezogen)

| Pfad | Commits | Grund |
|---|---|---|
| `JokiAutomation/20261101_105400_RasPiAutomationLog.txt` | `5722e72` | LAN-IPs, Credential-Meldungen |
| `JokiAutomation/20261101_105400_EventTimerLog.txt` | `5722e72` | Laufzeitdaten |
| `JokiAutomation/log/20261101_105400_RasPiAutomationLog.txt` | `5722e72` | wie oben |
| `JokiAutomation/log/20261101_105400_EventTimerLog.txt` | `5722e72` | wie oben |
| `.vs/` (gesamter Ordner, 137 Dateien in der Historie) | mehrere | Windows-Nutzerpfade, Copilot-Chat-Sitzungen (`.vs/JokiAutomation/copilot-chat/…/sessions`), `.suo`, `storage.ide` |

### Vor dem Entfernen prüfen (Inhalt nicht kontrolliert)

| Pfad | Warum prüfen |
|---|---|
| `config/WinForms/WinForm.zip` | Archiv; kann Konfiguration mit Zugangsdaten enthalten |
| `config/RasPi/RasPi.zip` | wie oben |
| `config/RasPiStartup/RasPiStartup.zip` | wie oben |
| `config/RasPi/AutoStart.sh`, `RasPiAutomation.sh`, `RasPiAutomation.start`, `config/RasPiStartup/RasPiAutomation.start` | Startskripte; Passwörter oder IPs möglich |
| `config/WinForms/Audio.cfg`, `Event.cfg`, `PositionControl.cfg` | laut `*.cfg`-Regel eigentlich ignoriert; vermutlich unkritisch |
| `config/WinForms/EventTimer.exe.config`, `JokiAutomation.exe.config` | Konfiguration; auf Zugangsdaten prüfen |
| `config/RasPi/*.bin` | binäre Gerätedaten, vermutlich unkritisch |
| `Network.cfg.template`, `RaspberryPi.cfg.template`, `CanonRemoteControl/Canon.cfg.template` | Vorlagen; müssen frei von echten Werten sein |

### Nicht entfernen

Test- und Quellcode mit Platzhaltern (z. B. `DropboxApiUploaderTests.cs`, `RasPiExecuteAsyncTests.cs`, `RasPi.cs`). Sie enthalten nur Testwerte bzw. Variablennamen und keine Geheimnisse; sie wurden jedoch nicht einzeln geprüft.

### Nachweis, dass die Pfade in `origin` liegen

- `1180bc3` liegt nur auf `origin/master`. `RasPiMinIMU9V5` enthält diesen Commit nicht.
- Die Branch-Zugehörigkeit der übrigen Commits wurde nicht einzeln geprüft.

## 3. RasPi-Repo `RasPiAutomation` (`github.com/Geierwally-xD/RasPiAutomation`)

| Pfad | Commits | Inhalt |
|---|---|---|
| `.vscode/settings.json` | `c2db720`, `01d3903` | `raspi.sudoPassword`, Host, Benutzer |
| `.vscode/gdbserver-config.json` | `c2db720`, `01d3903` | Schlüssel `SudoPassword`, `Host`, `User`, `KeyPath` |
| `.vscode/start_gdbserver.ps1` | `c2db720` (Fund in Standardwert-Zeile) | Passwort-Lookup, Wert nicht bestätigt |

Prüfen: `.vscode/gdbserver-config.example.json` (nur Vorlage, `01d3903`), `.vscode/deploy_raspi_binary.ps1` (`2db66d2`), `.vscode/enable_devmem_access.ps1`, `.vscode/rpi_diagnose.ps1`, `.vscode/sync_sysroot_rsync_from_pi.ps1`, `.vscode/tasks.json`. Die Treffer dort betreffen vermutlich nur Parameternamen, nicht Werte.

`.vscode/settings.json` und `.vscode/*.local.json` stehen bereits in `.gitignore` und sind nicht mehr getrackt.

## 4. Vorgehen (Vorschlag, nicht ausgeführt)

1. Zugangsdaten gemäß Abschnitt 1 ändern.
2. Sicherung je Repo: `git bundle create <Zielordner>\<Repo>.bundle --all`.
3. `git-filter-repo` installieren (`pip install git-filter-repo`).
4. Je Repo einen frischen Klon verwenden, kein Arbeitsverzeichnis mit lokalen Änderungen.
5. Pfade entfernen (C#-Repo, Beispiel):

   ```text
   git filter-repo --invert-paths ^
     --path Network.cfg ^
     --path JokiAutomation/Network.cfg ^
     --path config/WinForms/RaspberryPi.cfg ^
     --path .vs ^
     --path JokiAutomation/20261101_105400_RasPiAutomationLog.txt ^
     --path JokiAutomation/20261101_105400_EventTimerLog.txt ^
     --path JokiAutomation/log/20261101_105400_RasPiAutomationLog.txt ^
     --path JokiAutomation/log/20261101_105400_EventTimerLog.txt
   ```

   RasPi-Repo: `--path .vscode/settings.json --path .vscode/gdbserver-config.json --path .vscode/start_gdbserver.ps1` (letzteres nur, wenn der Fund bestätigt ist).
6. Ergebnis prüfen: `git log --all -- <Pfad>` darf nichts mehr liefern; erneute Mustersuche.
7. Force-Push (`origin` wird dabei überschrieben): `git push --force --all` und `git push --force --tags`. Der Branch `RasPiMinIMU9V5` ist betroffen, wenn er die Pfade enthält.
8. Alle Klone neu erstellen (alte Klone enthalten die Historie weiter).

## 5. Danach

- Forks und GitHub-Caches können alte Commits weiter anzeigen. Bei Bedarf GitHub Support kontaktieren; Entfernung von Cache-Ansichten und alten Pull-Request-Refs läuft darüber.
- Schutz vor Wiederholung: `pre-commit`-Hook, der `Network.cfg`, `RaspberryPi.cfg`, `.vs/` und `DROPBOX_`-Werte ablehnt.
- `.gitignore` des C#-Repos enthält `*.cfg`, `Network.cfg`, `RaspberryPi.cfg`, `.vs/`, `*.log`, `*_RasPiAutomationLog.txt` und `*_EventTimerLog.txt`. Sie wirken nur für Dateien, die nicht getrackt sind.

## 6. Was beim Umschreiben und Force-Push kaputtgehen kann

- **Build in frischen Klonen:** `JokiAutomation.csproj` und alle `CanonRemoteControl*.csproj` (`CanonRemoteControl.csproj`, `.Fixed`, `1`, `_fixed`) verweisen als `Content Include` auf `JokiAutomation/Network.cfg` (`JokiAutomation.csproj` mit `CopyToOutputDirectory=PreserveNewest`). Fehlt die Datei, bricht der Build mit einem Kopierfehler (MSB3030) ab. Lokal bleibt die Datei erhalten, daher baut dein Arbeitsverzeichnis weiter. Abhilfe: Verweis optional machen (`Condition="Exists('Network.cfg')"`) oder `Network.cfg.template` nach `Network.cfg` kopieren.
- **Commit-Hashes ändern sich:** Alte Klone, offene Branches und lokale Commits passen nicht mehr zu `origin`. Alle Klone müssen neu erstellt werden; ein `git pull` im alten Klon bringt die alte Historie zurück.
- **Diff-Reports und Tags:** Commit-IDs in `Docu/CodeDiff/**` und Tags wie `JOKI_T1010_PIGPIO` und `JOKI_T1011_PIPES` zeigen danach auf andere Commits.
- **Force-Push:** Überschreibt Commits, die dazwischen von anderen gepusht wurden. Vorher `git fetch` und prüfen.
- **Ohne Sicherung** sind die alten Commits nicht wiederherstellbar. Daher vorher `git bundle`.
- **Unkritisch:** Das Entfernen von `.vs/` und den Logdateien bricht keinen Build, kein Projekt verweist darauf.

## 7. Entscheidung: Ändern oder Umschreiben

Beides ist nicht gleichwertig:

- **Zugangsdaten ändern** entwertet die Werte in der Historie, in Forks, in Klonen und im GitHub-Cache. Das ist die wirksame Maßnahme und für jede Variante Pflicht.
- **Historie umschreiben** ohne vorheriges Ändern lässt die Werte gültig und öffentlich.
- **Historie umschreiben** nach dem Ändern entfernt nur noch die weniger kritischen Reste (LAN-IPs `192.168.178.x`, Windows-Nutzerpfade, Chat-Sitzungen in `.vs/`, Logs). Die Mail-Adresse in den Commits gilt als unkritisch und bleibt unberücksichtigt. Es schützt nicht gegen bereits angefertigte Kopien.

Empfehlung für ein öffentliches Repo: erst alles ändern, dann commit und push der vorbereiteten Änderungen, dann die Historie umschreiben (Abschnitt 4), wenn die Nutzerpfade, Chat-Inhalte und Logs nicht öffentlich bleiben sollen.

## 8. Empfohlene Reihenfolge

1. Dropbox-Secret neu erzeugen, Refresh-Token widerrufen und neu ausstellen, in Dropbox die letzte Aktivität prüfen.
2. `USER_*`-Passwörter ändern; danach Pi- und sudo-Passwort (niedrige Priorität, da nur im LAN; gleiche Passwörter an anderer Stelle ebenfalls wechseln).
3. Pi absichern: im Router keine Portweiterleitung auf `22`, SSH möglichst nur mit Schlüssel.
4. In GitHub unter *Security → Secret scanning* nach Warnungen sehen und als revoked schließen.
5. Lokale Änderungen im C#-Repo committen (Dateien nicht mehr versioniert, `.gitignore` ergänzt) und pushen.
6. `Network.cfg` im csproj optional machen und `pre-commit`-Hook anlegen.
7. Sicherung per `git bundle`, `git-filter-repo` installieren, Historie je Repo in einem frischen Klon umschreiben, prüfen.
8. Force-Push auf `origin` und alle Klone neu erstellen.

## 9. Offene Punkte

- Inhalt der ZIP-Archive, Startskripte und `*.exe.config`-Dateien (Abschnitt 2, „Vor dem Entfernen prüfen“) ist nicht geprüft.
- Branch-Zugehörigkeit der betroffenen Commits ist nur für `1180bc3` geprüft (liegt nur auf `origin/master`).
- Der Fund in `.vscode/start_gdbserver.ps1` ist ein Standardwert-Muster; ob dort ein echter Wert steht, ist nicht bestätigt.
- Ob die gefundenen Passwörter, Tokens und der SSH-Schlüssel noch gültig sind, habe ich nicht geprüft. Die Dropbox-Werte stimmen in Länge und Schlüsselnamen mit der heutigen `Network.cfg` überein.
- Ein `USER_Admin`-Wert wurde im Chat angezeigt; er ist mit zu ändern.
- Der Ordner `I:\MyGitRepos\JoKiAutomation\DropBoxAccessToken` (enthält eine `Network.cfg`) ist kein Git-Repo; geprüft, siehe Abschnitt 10. Seine Dokumentation und das Skript wurden nicht auf Zugangsdaten durchsucht.

## 10. Dropbox: Was erlauben die Zugangsdaten?

Grundlage ist der Code in `JokiAutomation/DropboxApiUploader.cs` (C#-Repo). Die tatsächlichen Rechte stehen in der Dropbox App Console und sind hier nicht geprüft.

**Nutzung durch die App**

| Aspekt | Befund |
|---|---|
| Token-Abruf | `https://api.dropboxapi.com/oauth2/token` mit App Key, App Secret und Refresh-Token |
| Aktion | nur Upload: `https://content.dropboxapi.com/2/files/upload` |
| Zielordner | `/JokiAutomation_Logs/<Dateiname>` |
| Modus | `add` mit `autorename=true` (überschreibt nicht, benennt bei Konflikt um) |
| Inhalte | Logdateien von Windows und vom Pi (Export in der Ausschaltsequenz); LAN-IPs und Gerätemeldungen, in den geprüften Dateien keine Zugangsdaten |
| Konfiguration | `DROPBOX_APP_KEY`, `DROPBOX_APP_SECRET`, `DROPBOX_REFRESH_TOKEN` aus `Network.cfg` (`Form1.cs`) |

**Was jemand mit den drei Werten tun kann**

Er kann sich als diese App ausgeben und alles tun, was die App-Berechtigungen erlauben, nicht nur das, was der Code nutzt:

- **Access type „App folder“:** Zugriff nur auf `Apps/<App-Name>`. Wahrscheinlich für einen reinen Uploader, aber nicht belegt. Je nach Scopes kann er dort lesen, schreiben und löschen.
- **Access type „Full Dropbox“:** Zugriff auf das gesamte Konto (Lesen, Ändern, Löschen aller Dateien).
- **Scopes:** Der Code braucht nur `files.content.write`; die App kann mehr Scopes haben.
- **Gültigkeit:** Ein Refresh-Token läuft nicht ab. Er wird erst durch Widerruf oder Ändern des App Secrets unbrauchbar.

**Zu prüfen (durch dich)**

1. Dropbox App Console → *Settings*: Access type; *Permissions*: aktive Scopes. Ergebnis hier eintragen: ______
2. Dropbox-Konto → *Sicherheit → Verbundene Apps*: letzte Nutzung der App, unbekannte Zugriffe. Ergebnis: ______
3. Ordner `/JokiAutomation_Logs` bzw. `Apps/<App>`: unbekannte, fehlende oder geänderte Dateien. Ergebnis: ______
4. Danach: App Secret neu generieren, Refresh-Token widerrufen, neuen Token autorisieren und in die lokale `Network.cfg` eintragen.
5. In den hochgeladenen Logs gezielt nach Zugangsdaten suchen (Passwörter, Tokens); nur falls gefunden, auch diese ändern.

**Abgleich mit dem Ordner `DropBoxAccessToken`**

Der Ordner `I:\MyGitRepos\JoKiAutomation\DropBoxAccessToken` enthält eine eigene `Network.cfg`, Dokumentation und `Get-DropboxRefreshToken.ps1`. Geprüft am 2026-12-13:

- Der Ordner liegt in keinem Git-Repo. Im RasPi- und im C#-Repo gibt es in der Historie keinen Pfad `DropBoxAccessToken`. Die Dokumente und das Skript wurden nicht gepusht.
- Die Werte seiner `Network.cfg` wurden mit allen gepushten Fassungen von `Network.cfg` im C#-Repo per SHA256 verglichen (keine Werte ausgegeben, Prüfskript im Temp-Ordner, nicht im Repo):

| Schlüssel | Wert in gepushter Historie | Erster Fund-Commit |
|---|---|---|
| `DROPBOX_APP_KEY` | JA | `8fca66d` |
| `DROPBOX_APP_SECRET` | JA | `8fca66d` |
| `DROPBOX_REFRESH_TOKEN` | JA | `8fca66d` |
| `USER_Admin` | JA | `bef9d9a` |
| `USER_SuperUser` | JA | `bef9d9a` |

Der gepushte Token ist also derselbe, der in diesem Ordner erzeugt wurde, und er ist aktuell. Beim Austausch: neuen Token mit `Get-DropboxRefreshToken.ps1` holen, nur in die lokale `Network.cfg` eintragen (nicht versionieren).
