# JoKiAutomation Phase 2GA - Raspberry Dead-Code Analyse

Stand: 2026-11-04

## Ergebnis in Kuerze

**Phase 2G starten: NO.** Es gibt belastbare statische Belege fuer produktiv erreichbare Audio- und IR-Funktionen. Die aktuellen C#-Produktivquellen, eine aktuelle ScenePlan-Implementierung und die angefragten Original-Logs liegen in diesem Workspace jedoch nicht vor. Das C#-Material ist ein historischer, partieller Source-Diff. Aus diesem Stand lassen sich weder vollstaendige Call-Site-Zahlen noch ein globales `DEAD`-Urteil ableiten.

Es wurden keine Produktivquellen, Tests oder Builddateien geaendert. Diese Datei ist die einzige Aenderung.

## Untersuchungsumfang und Beleggrenze

- Direkt vorhanden: Raspberry-C-Code in [Command_Interpreter/ComInt.h](Command_Interpreter/ComInt.h), [Command_Interpreter/ComInt.c](Command_Interpreter/ComInt.c), [AudioControl/AudioControl.h](AudioControl/AudioControl.h), [AudioControl/AudioControl.c](AudioControl/AudioControl.c), [IRcontrol](IRcontrol), [PositionControl](PositionControl), [main.c](main.c) und [CMakeLists.txt](CMakeLists.txt).
- Nicht als aktuelle Quelldateien vorhanden: `RasPi.cs`, `RasPi.Async.cs`, `AudioMix.cs`, `InfraredControl.cs`, `PositionControl.cs`, ScenePlan-Quellen und aktuelle `JokiAutomation.Tests`.
- Der [C#-Source-Diff](CodeDiff/CSharp/SourceDiff_JOKI_T1010_PIGPIO-JOKI_T1011_PIPES_generated.xml) enthaelt Ausschnitte dieser Dateien und Testnamen. Er ist kein vollstaendiger aktueller Quellbaum und belegt keine heutige Laufzeit-Erreichbarkeit.
- Es wurden keine `.log`-Dateien im Workspace gefunden. Ein im Diff eingebetteter Bericht nennt Logs vom 22.10.2026, darunter `20261022_172434_RasPi_RasPi_AudioControl.log`; diese Originaldateien waren nicht verfuegbar und konnten nicht geprueft werden.

Die Kategorien A/B/C bewerten deshalb statische Erreichbarkeit im vorliegenden Code, nicht die Nutzung im aktuellen Gottesdienstbetrieb. Wo die fehlende Quell- oder Logbasis eine belastbare Zuordnung verhindert, steht C.

## Raspberry Command-IDs

Die ersten Werte sind die `command`-Argumente von `CIexecuteCommand`; bei `CI_SEQUENCE` und Audio sind die IDs im zweiten Argument die Unterbefehle bzw. Profilwerte.

| Raspberry Command | Command-ID / ID-Argument | Datei und Aufrufer | Test-/Produktiv-Sites im vorhandenen Stand | Kategorie |
|---|---|---|---|---|
| IR direkt ausfuehren (`CI_IR`) | command `10`; ID = IR-Sequenzindex | `ComInt.c: CIexecuteCommand -> IR_init -> IR_SequenceOut`; `main.c -> CIexecuteCommand` | Ein Dispatcher-Zweig; im Hardware-Testpfad `CItestSequence` werden IR-Sequenzen ausgegeben. Kein separater IR-Test im Workspace gefunden. | A, erreichbar |
| IR einlernen (`CI_IR_TEACH`) | command `11`; ID = Sequenzindex | `ComInt.c: CIexecuteCommand -> IR_SequenceIn` | Ein Dispatcher-Zweig; kein separater Test-Aufruf gefunden. | A, Funktion erreichbar; konkrete Nutzung C |
| Audio ausfuehren (`AM_EXECUTE` / `CI_AUDIO_SWITCH`) | command `30`; ID `112..117` fuer Profile; `114` = Predigt | `ComInt.c -> AC_Execute`; C#-Snapshot: `AudioMix.ExecuteAudioAsync -> RasPiExecuteAsync`; Profilrouting in `Form1.AudioProfile` | Produktionspfad im C-Dispatcher. Historischer C#-Snapshot enthaelt Profil-Unit-/Hardwaretests; nicht hier ausfuehrbar. | A, behalten |
| Audio-Profil einlernen (`AM_TEACH` / `CI_AUDIO_TEACH`) | command `31`; ID = codierte Teach-Daten | `ComInt.c -> AC_Teach`; C#-Snapshot: `AudioMix` Teach-Methode | Ein Dispatcher-Zweig; Snapshot zeigt die Teach-Sendestelle, aber keinen aktuellen UI-Aufrufer. | A fuer Pi-Unterstuetzung; heutiger UI-Aufrufer C |
| IR-/Audio-Sequenz (`CI_SEQUENCE`) | command `50`; ID = Sequenz `1..21` | `ComInt.c: CIsequencer`; ruft Audio- und IR-Funktionen auf. C#-Snapshot verwendet `InfraredControl.IR_SEQUENCE` fuer Pause, Timer, Beamer, Backup und Shutdown. | Ein Dispatcher-Zweig mit mehreren produktiven Sequenzfaellen; `CItestSequence` ist ein Hardwaretestpfad. | A, behalten |
| Position bewegen (`CI_POS_CONTROL` / `PC_MOVE`) | command `40`; ID = Positionsindex | `ComInt.c -> PC_Init -> PC_Move`; C#-Snapshot: `movePC`, `MoveToPosAsync` (Legacy-RasPi-Zweig), `moveToPos` (Legacy-RasPi-Zweig). | Im partiellen C#-Snapshot mindestens 3 Aufrufstellen, keine PC-Teststelle gefunden. Native Dispatcher und `PC_Sequencer` rufen die Bewegungsfunktion auf. | C: Konfiguration des produktiven Modus am Ziel fehlt |
| Position einlernen (`CI_POS_TEACH` / `PC_TEACH`) | command `41`; ID = Positionsindex | `ComInt.c -> PC_Init -> PC_Teach`; C#-Snapshot: `teachPC`, Legacy-Zweig von `teachPos`. | Im Snapshot mindestens 2 Sendestellen, keine PC-Teststelle gefunden. PTZ-Zweige speichern stattdessen Canon-Presets. | B, nur Legacy-Pfad im C#-PTZ-Zweig; Laufzeitmodus offen |
| PC-Kalibrierung (`PC_CALIBRATE`) | Numerische Command-ID im verfuegbaren Material nicht belegt; kein Handler mit diesem Namen im aktuellen `ComInt.c` | C#-Snapshot: `PositionControl.calibratePC`; native `ComInt.h/.c` definieren/dispatchen kein `PC_CALIBRATE`. | Eine Sendestelle im Snapshot; native Erreichbarkeit nicht gegeben bzw. nicht belegt. | C, vor jeder Entfernung Protokoll-/Versionsabgleich |
| PC-Tastenbewegung (`CI_POS_MOVE_BTN` / `PC_MOVE_BUTTON`) | command `43`; ID `1..5` | `ComInt.c -> PC_MoveButton`; C#-Snapshot: Legacy-Zweig `moveButtonPressed` | Eine Legacy-Sendestelle im Snapshot; PTZ-Zweig nutzt Canon-Pan/Tilt. | B, vorbehaltlich Modus-/CLI-Pruefung |
| PC-Testprogramm (`CI_POS_TEST` / `PC_TEST_PROGRAM`) | command `44`; ID = Testmodus | `ComInt.c -> PC_Test` oder `PC_Test_Pos`; C#-Snapshot: `testProgram` | Eine Sendestelle im Snapshot; Funktion ist selbst ein Hardwaretest und im PTZ-Modus gesperrt. | B, aber nicht als unbenutzte Testfunktion behandeln |
| PC-Sequenz (`CI_POS_SEQUENCE` / `PC_SEQUENCE`) | command `52`; ID = codierte Position/Kamera/Audio | `ComInt.c -> PC_Sequencer`; C#-Snapshot: `PositionControl.sequence`, Legacy-Zweig | Eine Sendestelle im Snapshot; native Sequenz ruft Audio, IR und `PC_Move` auf. PTZ-Zweig ruft Canon statt Raspberry-PC-Sequenz. | B im PTZ-Modus; CLI-/Legacy-Betrieb offen |
| Zoom bewegen/kalibrieren/testen/Servo (`CI_ZOOM_*`) | commands `60`, `61`, `62`, `63` | `ComInt.c -> ZoomControl_*`; indirekt Teil des nativen PositionControl-Move-Pfads | Je ein Dispatcher-Zweig; keine aktuellen C#-Sendestellen im Workspace feststellbar. | B-Kandidat, globale Caller-Pruefung fehlt |
| `PC_CONFIG`, `PC_PRESET` | Keine Definition oder Sendestelle in den durchsuchbaren C-Dateien bzw. im C#-Snapshot gefunden | Kein belegter Aufrufer | Null Treffer im verfuegbaren Material; C#-Produktivquellen fehlen. | C, nicht global als DEAD bestaetigt |

`PC_CONFIG` und `PC_PRESET` sind somit **nicht als sicher tot** eingestuft: Die Suche umfasst nicht den aktuellen C#-Quellbaum. Auch fuer `PC_CALIBRATE` ist ein Null-Handler-Befund nicht gleichbedeutend mit gefahrloser Entfernung des Aufrufers.

## AudioControl

**Diese Befehle und die Raspberry-Audio-Komponente duerfen nicht als Legacy markiert oder geloescht werden.** `AudioControl.h` setzt `AUDIO_PROFILE=0x70` und die Profilcodes `0..5`; `CI_AUDIO_SWITCH=30` ruft `AC_Execute` auf. Daraus ergeben sich die Profilwerte `112..117` als zweites Argument (Diashow, Gottesdienst, Predigt, Text, Band, VideoClip). `114` ist Predigt.

- **Profilwahl:** command `30`, ID `0x70 + Profilindex`. Der C#-Snapshot routet Predigt, Gebet, BandMulti, LesungMulti und Text ueber Audio-Profilnamen; die Profilwahl wird als command `30` dispatcht. PositionControl/PTZ nutzt weiterhin den Audio-Pfad, auch wenn die Kamera selbst ueber Canon gesteuert wird.
- **Execute:** command `30` (`AM_EXECUTE` / `CI_AUDIO_SWITCH`). Die asynchrone C#-Sendestelle steht im Snapshot in `AudioMix.ExecuteAudioAsync`.
- **Readback:** erfolgt innerhalb des Raspberry-`AC_Profile`-Pfads ueber `AC_GetVolume`/`AC_GetVolumeChannel` fuer alle vier Kanaele. Das ist kein eigener Raspberry-Command.
- **Verify:** `AC_Profile` vergleicht nach dem Schreiben angeforderte und gelesene Werte, kann erneut versuchen und protokolliert `AC_PROFILE_VERIFY` sowie `AC_PROFILE_SUCCESS/FAIL`. Auch dies ist kein eigener Command.
- **Teach:** command `31` (`CI_AUDIO_TEACH`) und `AC_Teach`; separater Profilpflegepfad, ebenfalls kein PositionControl-Legacy.

| Workflow | Audio-Pfad im C#-Snapshot | Ergebnis |
|---|---|---|
| Predigt | Profil `Predigt` -> command `30`, ID `114` | JA |
| Gebet | Profil `Gottesdienst` -> command `30` | JA |
| BandMulti | Profil `Band` -> command `30` | JA |
| LesungMulti | Profil `Predigt` -> command `30` | JA |
| Text | Profil `Text` -> command `30` | JA |
| PositionControl PTZ | Kamera-Preset via Canon; Audio bleibt eigener Profilpfad | JA fuer Audio, NEIN fuer PC-Motorcommand im PTZ-Zweig |

Die JA-Aussagen sind statische Belege aus dem historischen C#-Snapshot, keine Aussage, dass jeder Workflow aktuell im Betrieb ausgefuehrt wurde.

## IR-Funktionen

Der native Pi-Dispatcher stellt direkte IR-Ausgabe als command `10` und den kombinierten Sequencer als command `50` bereit. Der Snapshot verwendet fuer benannte IR-/Sequencer-Aufrufe den `IR_SEQUENCE`-Pfad; dessen Werte im nativen Sequencer sind `CI_*`-Indizes. IR-Ausgabe kommt auch in der nativen Positionssequenz vor.

| Funktion | Native Sequencer-ID / direkter IR-Index | Aufrufer im statischen Material | Einordnung |
|---|---|---|---|
| Backup starten | `CI_START_BACKUP=18`; direkter IR-Index `12` | C `CIsequencer`; C#-Snapshot `Backup_Start` | Produktiv erreichbar, Hardwareaktion; nicht loeschen |
| Backup stoppen | `CI_STOP_BACKUP=17`; direkter IR-Index `13` | C `CIsequencer`; C#-Snapshot `Backup_Stop` | Produktiv erreichbar, Hardwareaktion; nicht loeschen |
| Backup umschalten | `CI_SWITCH_BACKUP=21`; direkter IR-Index `11` | C `CIsequencer`; C#-Snapshot `Backup_Switch` | Produktiv erreichbar, Hardwareaktion; nicht loeschen |
| Beamer-Eingang/Mute/Ein/Aus | Sequencer-IDs `13`, `14`, `16`, `15`; direkte IR-Indizes u.a. `5..9`, `14` | C `CIsequencer`; C#-Snapshot `BEAMER_LiveStream`, `BEAMER_VideoClip`, `BEAMER_Mute`, `BEAMER_ON`, Shutdown | Produktiv erreichbar, Hardwareaktion; nicht loeschen |
| TV / Roku | Kein Raspberry-IR-Aufruf in den verfuegbaren Pi-Quellen gefunden | Im C#-Snapshot separate Windows-/Roku-Steuerung, nicht Pi-IR | Raspberry-Nutzung nicht belegt; Windows-Implementierung nicht vollstaendig pruefbar |

Im verfuegbaren Workspace sind keine eigenstaendigen IR-Hardwaretests nachgewiesen. `CItestSequence` und die native Sequenzlogik sind hardwarebezogene Ausfuehrungspfade, aber kein Beleg fuer einen aktuell ausgefuehrten Hardwaretest.

## PTZ-Orchestrator und ScenePlan

- **PTZ-Orchestrator:** Laut C#-Snapshot verwendet der PTZ-Zweig Canon-Presets/-Bewegungen anstelle von `PC_MOVE`, `PC_TEACH`, `PC_MOVE_BUTTON` und `PC_SEQUENCE`. Audio/IR laufen weiterhin ueber den Raspberry. `PC_CALIBRATE` und `PC_TEST_PROGRAM` melden im PTZ-Modus nicht verfuegbar. Das belegt die Zweiglogik, nicht den aktiven Modus der produktiven Installation.
- **ScenePlan:** Keine aktuelle ScenePlan-Datei vorhanden; im partiellen Snapshot ist kein vollstaendiger Callgraph verfuegbar. Daher fuer jeden `PC_*`-Befehl: **nicht verifiziert (C)**. Kein globales YES/NO ableitbar.
- Die Raspberry-C-Buildkonfiguration faellt ohne `network.cfg` auf `RASPI_CONFIG_PTZ_CAM_ENABLED=0` zurueck. Dann ist der fruehe PTZ-Ausgang in `PC_Move` nicht aktiv. Die Zielkonfiguration `network.cfg` und die tatsaechlich installierte Buildkonfiguration liegen nicht vor. Das ist ein konkretes Loeschrisiko fuer `PC_MOVE` und den nativen PositionControl-Pfad.

## Call-Site- und Testnachweis

- **Native Produktiv-Dispatcher:** `main.c` ruft `CIexecuteCommand` auf. Die Commands `10/11/30/31/40/41/43/44/50/52/60..63` sind in `ComInt.h/.c` dispatcht; Audio-, IR-, PC- und Zoom-Implementierungen werden von dort erreicht. Die native Positionssequenz ruft zusaetzlich Audio, IR und `PC_Move` intern auf.
- **C#-Snapshot:** Sichtbare Legacy-Sendestellen: `PC_MOVE` mindestens 3, `PC_TEACH` mindestens 2, `PC_CALIBRATE` 1, `PC_MOVE_BUTTON` 1, `PC_TEST_PROGRAM` 1, `PC_SEQUENCE` 1. Diese Zahlen sind Mindestzahlen in den vorhandenen Diff-Hunks, nicht vollstaendige Repository-Zaehler.
- **Tests:** Aktuelle C#-Testquellen fehlen. Der historische Diff enthaelt Audio-Profil-/RasPi-Unit- und Hardwaretestquellen, jedoch keinen aus diesem Workspace reproduzierbaren Testlauf. Die vorhandenen C-Audio-Validierungstests belegen keine aktuelle Raspberry-Aufrufhaeufigkeit. Keine PC- oder IR-Test-Call-Site wurde in den vorhandenen Testdateien gefunden.
- **Null Call-Sites:** Fuer `PC_CONFIG`/`PC_PRESET` wurden im verfuegbaren Material null Treffer gefunden. Aufgrund des fehlenden C#-Quellbaums ist das nicht das fuer `DEAD` erforderliche vollstaendige Null-Call-Site-Ergebnis.

## Runtime-Log-Nachweis

- Aktuelle Original-Logs fehlen im Workspace. Daher: **keine Raspberry-Command-ID kann anhand aktueller Logzeilen als tatsaechlich im Betrieb gesehen bestaetigt werden.**
- Der native Quellcode schreibt ein `COMMAND pid=... command=... index=...`-Ereignis. Das ist ein Logformat im Code, kein Laufzeitnachweis.
- Der im C#-Diff eingebettete Bericht vom 22.10.2026 behauptet einen erfolgreichen Hardwarelauf fuer Predigt, command `30`, ID `114`, inklusive Readback/Verify. Da die genannten Logdateien nicht vorliegen, wird dies hier als **sekundaerer, nicht verifizierter Berichtshinweis** gefuehrt, nicht als eigener Runtime-Beleg.
- Fuer `PC_*`, IR Backup/Beamer und `AM_*` ausserhalb dieses Berichtshinweises gibt es hier keinen direkten Runtime-Nachweis.

## Loeschrisiko je Komponente

| Komponente | Kategorie | Entscheidung |
|---|---|---|
| Raspberry Command Interpreter / `main.c` | A | Behalten; zentraler Dispatcher fuer Audio, IR und Raspberry-Kommandos |
| AudioControl | A | Behalten; Profil-Execute, Readback und Verify sind produktive Funktionen, auch in PTZ-Workflows |
| IRcontrol | A | Behalten; Backup-Recorder, Beamer und Sequenzsteuerung sind erreichbar |
| `RasPi`-Transport / Async-Transport | A | Behalten; generischer Transport fuer Audio- und IR-Kommandos sowie den bedingten Legacy-PC-Pfad |
| PositionControl, PositionDirect, Sensor-/Relaispfad | B-Kandidat, Zielmodus C | Nur fuer PTZ-Konfiguration und vollstaendige Caller-Pruefung zur Entfernung vorschlagen; aktueller Buildmodus nicht nachgewiesen |
| ZoomControl und zugehoerige PWM-/Positionsdaten | B-Kandidat, Zielmodus C | Vom nativen PositionControl-Pfad aufrufbar; keine globale Null-Call-Site- oder Runtime-Pruefung |
| `PC_CONFIG` / `PC_PRESET` | C | Nicht gefunden, aber nicht als global tot nachgewiesen |
| `PC_CALIBRATE` | C | Snapshot-Aufruf ohne passenden Handler im aktuellen nativen Dispatcher; numerische ID und Protokoll-/Versionsabgleich offen |

## Abschluss

**Aktiv verwendete Raspberry-Kommandos (statisch erreichbar):**

- Audio: command `30` mit Profil-IDs `112..117`; command `31` fuer Audio-Teach. Readback und Verify sind Teil von `AC_Profile`, keine separaten Commands.
- IR Backup: command `50` mit IDs `17`, `18`, `21`; direkte IR-Sequenzen laufen ueber command `10` mit Indizes `11..13`.
- IR Beamer: command `50` mit IDs `13..16` und `15` fuer Shutdown; direkte Sequenzindizes umfassen `5..9` und `14`.
- Sonstige: IR command `10/11`, Sequencer command `50`, Audio command `30/31`; konkrete Runtime-Nutzung ist mangels Logs nicht bestaetigt.

**Legacy PositionControl-Kommandos / Kandidaten:** command `40`, `41`, `43`, `44`, `52` sowie Zoom commands `60..63`. `PC_CALIBRATE` ist im Snapshot aufrufbar, seine numerische ID und ein nativer Handler sind nicht belegt. `PC_CONFIG` und `PC_PRESET` wurden nicht gefunden. Keine dieser Feststellungen ist ein vollstaendiger DEAD-Nachweis.

**Sicher tote Raspberry-Kommandos:** Keine belastbar feststellbar.

**Nicht loeschbare Komponenten:** Command Interpreter, AudioControl, IRcontrol und Raspberry-Transport. Audio-/IR-Funktionen bleiben auch bei Canon-PTZ relevant.

**Phase 2G starten: NO.** Erst den aktuellen JoKiAutomation-C#-Quellbaum, die Ziel-`network.cfg` bzw. den installierten Buildmodus, den ScenePlan-Aufrufgraphen und die Original-Runtime-Logs gemeinsam gegen diese Liste pruefen. Bis dahin keine Entfernung.