# MIB3 Simulator

**Deutsch** · [English](#english)

Windows-Programm, das die Infotainment-Unit **MIB3 von LG („MOI3“)** auf dem PC nachbildet – die Units von VW
(z. B. Golf 8), Seat/Cupra und Škoda. Dabei läuft die **Original-Software der Unit**: die Bedienoberfläche (HMI) in einer Java-Laufzeit, die
Unit-Programme (Software-Update „swup“, REM, Navigation) in einer virtuellen ARM-Maschine (QEMU).

> **Es ist keine Software von Volkswagen oder LG enthalten.** Sie brauchen die Update-Datei Ihrer eigenen Unit
> (z. B. `MOI3_EU_VW_R9890L …`). Der Simulator legt die Unit daraus an.

**Stand:** Beta – Download unter [Releases](https://github.com/n3oka/MIB3-Simulator/releases).

## Unterstützte Firmware

Nicht nur der Golf 8: Der Simulator nimmt die Update-Dateien der LG-Units mit 8, 9,2 und 10 Zoll (EU) und der
Facelift-Units „MOI3 GP“ mit 10 bis 15 Zoll.

| Anzeige | Marke | Update-Datei | Softwarestand | Geprüft mit |
|---|---|---|---|---|
| 10 Zoll | VW | `MOI3_EU_VW_R…` | 16xx–19xx | 1664, 1989 |
| 10 Zoll | Seat, Cupra | `MOI3_EU_SE_R…` | 16xx–19xx | 1664, 1989 |
| 10 Zoll | Škoda | `MOI3_EU_SK_R…` | 16xx–19xx | 1650, 1989 |
| 8 und 9,2 Zoll | VW | `MOI3_EU_VW_R…` | 07xx–08xx | 0883, 0889 |
| 8 und 9,2 Zoll | Seat, Cupra | `MOI3_EU_SE_R…` | 07xx–08xx | 0889 |
| 10 bis 15 Zoll (GP) | VW, VW Nutzfahrzeuge | `MOI3GP_EU_VW_R…` | 24xx–27xx | 2460, 2768 (kurz: 2565, 2650) |
| 10,4 und 12,9 Zoll (GP) | Seat, Cupra | `MOI3GP_EU_SE_R…` | 25xx–27xx | 2768 (kurz: 2565, 2650) |
| 10,4 bis 13,1 Zoll (GP) | Škoda | `MOI3GP_EU_SK_R…` | 24xx–26xx | 2460, 2630 |

„Geprüft“ heißt: Unit aus der Update-Datei angelegt, gestartet und per Touch bedient (Homescreen, Apps, Wischen);
„kurz“: nur angelegt und gestartet.

Andere Stände dieser Reihen sollten ebenso laufen, sind aber nicht einzeln geprüft. Entwickelt wird der Simulator mit
der VW-Software 1989; bei anderen Marken und Größen kann noch etwas fehlen – Rückmeldungen bitte unter
[Issues](https://github.com/n3oka/MIB3-Simulator/issues).

**MOI3 GP (Facelift):** Die Bildschirmgröße kann man neben der Unit-Liste auswählen. Für die Navigation einfach einen
USB-Stick mit dem Kartenupdate einstecken, die Karte wird dann in die Unit geladen – das EU-Kartenupdate der älteren
Units geht auch. Ohne Karte wird die Navi-App nicht angezeigt. Software-Updates und der Downloadmodus (REM) gehen bei
diesen Units noch nicht. Die Updates für Japan und Korea (`MOI3GP_JP_…`, `MOI3GP_KR_…`) gehen auch (kurz geprüft:
2650, 2768).

**Nicht unterstützt:** MIB3-Units anderer Hersteller (Preh, auch deren GP-Units).

### Tasten der Unit

Manche Units haben echte Tasten am Bildschirm. Der Simulator zeigt sie unter dem Bild, wenn die Anzeige die Funktion
nicht selbst bietet:

| Unit | Tasten | Servicemodus (Engineering-Menü) |
|---|---|---|
| 10 Zoll VW, Seat, Cupra | keine – Home liegt auf der Anzeige | Home-Symbol 2 Sekunden halten |
| 10 Zoll Škoda | Home, Menü, Set | Home- oder Menü-Taste 2 Sekunden halten |
| 9,2 Zoll VW | Home, Menü | Menü-Taste 2 Sekunden halten |
| 8 Zoll VW | Menü | Menü-Taste 2 Sekunden halten |
| 8 und 9,2 Zoll Seat, Cupra | Menü – Home liegt auf der Anzeige | Menü-Taste 2 Sekunden halten |
| GP Škoda | Set – Home liegt auf der Anzeige | Home-Symbol 5 Sekunden halten |
| GP VW, Seat, Cupra | keine – Home liegt auf der Anzeige | Home-Symbol 11 Sekunden halten |

Set öffnet bei Škoda das Schnellmenü des Fahrzeugs, ein zweiter Druck schließt es wieder.

Die P-Taste und die Fahrprofil-Taste aus der Mittelkonsole sind auch unter dem Bild. Bei 8 und 9,2 Zoll zeigt die Unit
bei P nichts an, Seat und Cupra haben keine Fahrprofil-Taste (Fahrprofil dort über das Menü).

## Funktionen (Auswahl)

- Original-HMI der Unit, bedienbar mit Maus (Touch, Wischen, Tasten der Unit)
- Navigation mit Karte, Zielsuche und Zielführung – die Karte kommt per Kartenupdate in die Unit
- Software-Updates wie im Auto: USB-Simulation (Stick aus Ordner oder RAR-Archiv), Customer Update, REM
  (Downloadmodus) – nicht bei GP-Units
- Fahrzeugsimulation: Zündung (Klemme 15), Rückwärtsgang, Lichtsensor, Stillstand, Steuergeräte,
  Codierung/Anpassung der Unit (auch Import aus ODIS-/VCTool-Protokollen), Freischaltungen (FEC/SWaP)
- Profile, Bildschirmfotos, Protokolle

## Systemvoraussetzungen

- Windows 10 oder 11, 64 Bit
- Grafikkarte mit OpenGL 3.3 oder neuer (aktueller Treiber des Herstellers)
- mindestens 8 GB Arbeitsspeicher (16 GB empfohlen), Prozessor mit 4 oder mehr Kernen
- freier Speicher: ca. 20 GB je Unit, mit Navigationskarten bis ca. 70 GB; GP-Units ca. 6 GB,
  mit Karte ca. 33 GB

.NET, Java und Python müssen **nicht** installiert sein – alles Nötige ist im Programm enthalten.

## Installation und erster Start

1. Unter **Releases** die ZIP-Datei herunterladen.
2. In einen Ordner mit Schreibrechten entpacken (nicht nach `C:\Programme`).
3. `MIB3 Simulator.exe` starten. Eigene Daten (Units, Profile, Protokolle) liegen im Unterordner `Daten`.
4. **Update laden …** → Update-Datei Ihrer Unit wählen → die Unit wird angelegt. Enthält die Datei mehrere HMI-Pakete,
   fragt das Programm, welches die Unit bekommen soll: `WLarge` = 10 Zoll, `Large` = 9,2 Zoll, `Small` = 8 Zoll;
   `EU` = Europa, `NAR` = Nordamerika. Bei GP-Units gilt ein Paket für alle Bildschirmgrößen.
5. **Unit starten**.

## Hinweise

- Inoffizielles Projekt; nicht verbunden mit der Volkswagen AG oder LG Electronics. Alle genannten Marken gehören
  ihren Inhabern.
- Nutzung auf eigene Gefahr, ohne Gewähr.
- Verwenden Sie nur Software, die Sie rechtmäßig besitzen.

## Lizenz

Alle Rechte vorbehalten. Für den Simulator selbst gilt (noch) keine Open-Source-Lizenz.
Die mitgelieferten Fremdkomponenten (Java, QEMU, Linux, 7-Zip, .NET) stehen unter ihren eigenen Lizenzen – siehe
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<a name="english"></a>
## English

Windows program that simulates the **LG-made MIB3 infotainment unit ("MOI3")** on a PC – the units of VW (e.g. Golf 8),
Seat/Cupra and Škoda. It runs the **unit's original software**: the user interface (HMI) in a Java runtime, the unit programs
(software update "swup", REM, navigation) in a virtual ARM machine (QEMU).

> **No Volkswagen or LG software is included.** You need the update file of your own unit
> (e.g. `MOI3_EU_VW_R9890L …`); the simulator creates the unit from it.

**Status:** beta – download under [Releases](https://github.com/n3oka/MIB3-Simulator/releases).

### Supported firmware

Not only Golf 8: the simulator takes the update files of the LG units with 8", 9.2" and 10" displays (Europe) and of the
facelift units "MOI3 GP" with 10" to 15" displays.

| Display | Brand | Update file | Software version | Tested with |
|---|---|---|---|---|
| 10" | VW | `MOI3_EU_VW_R…` | 16xx–19xx | 1664, 1989 |
| 10" | Seat, Cupra | `MOI3_EU_SE_R…` | 16xx–19xx | 1664, 1989 |
| 10" | Škoda | `MOI3_EU_SK_R…` | 16xx–19xx | 1650, 1989 |
| 8" and 9.2" | VW | `MOI3_EU_VW_R…` | 07xx–08xx | 0883, 0889 |
| 8" and 9.2" | Seat, Cupra | `MOI3_EU_SE_R…` | 07xx–08xx | 0889 |
| 10" to 15" (GP) | VW, VW Commercial Vehicles | `MOI3GP_EU_VW_R…` | 24xx–27xx | 2460, 2768 (briefly: 2565, 2650) |
| 10.4" and 12.9" (GP) | Seat, Cupra | `MOI3GP_EU_SE_R…` | 25xx–27xx | 2768 (briefly: 2565, 2650) |
| 10.4" to 13.1" (GP) | Škoda | `MOI3GP_EU_SK_R…` | 24xx–26xx | 2460, 2630 |

“Tested” means: unit created from the update file, started and operated by touch (home screen, apps, swiping);
“briefly”: only created and started.

Other versions of these series should work as well but have not been tested individually. The simulator is developed with
VW software 1989; with other brands and sizes something may still be missing – please report it under
[Issues](https://github.com/n3oka/MIB3-Simulator/issues).

**MOI3 GP (facelift):** you can choose the screen size next to the unit list. For navigation just plug in a USB stick with
the map update and the map gets loaded into the unit – the EU map update of the older units works too. Without a map the
navigation app is not shown. Software updates and the download mode (REM) don't work for these units yet. The updates for
Japan and Korea (`MOI3GP_JP_…`, `MOI3GP_KR_…`) work too (briefly tested: 2650, 2768).

**Not supported:** MIB3 units from other manufacturers (Preh, including their GP units).

### Unit buttons

Some units have physical buttons next to the screen. The simulator shows them below the picture where the display does
not offer the function itself:

| Unit | Buttons | Service mode (engineering menu) |
|---|---|---|
| 10" VW, Seat, Cupra | none – Home is on the display | hold the Home icon for 2 seconds |
| 10" Škoda | Home, Menu, Set | hold the Home or Menu button for 2 seconds |
| 9.2" VW | Home, Menu | hold the Menu button for 2 seconds |
| 8" VW | Menu | hold the Menu button for 2 seconds |
| 8" and 9.2" Seat, Cupra | Menu – Home is on the display | hold the Menu button for 2 seconds |
| GP Škoda | Set – Home is on the display | hold the Home icon for 5 seconds |
| GP VW, Seat, Cupra | none – Home is on the display | hold the Home icon for 11 seconds |

On Škoda units, Set opens the vehicle shortcut menu; pressing it again closes the menu.

The P button and the driving mode button from the centre console are below the picture too. With 8" and 9.2" displays the
unit shows nothing for P; Seat and Cupra have no driving mode button (use the menu there).

### Features (selection)

- The unit's original HMI, operated with the mouse (touch, swipe, unit buttons)
- Navigation with map, destination search and route guidance – the map gets into the unit through a map update
- Software updates as in the car: USB simulation (stick from a folder or a RAR archive), customer update, REM
  (download mode) – not for GP units
- Vehicle simulation: ignition (terminal 15), reverse gear, light sensor, standstill, control units,
  coding/adaptation of the unit (also imported from ODIS/VCTool logs), activations (FEC/SWaP)
- Profiles, screenshots, logs

### Requirements

- Windows 10 or 11, 64-bit
- Graphics card with OpenGL 3.3 or newer (current vendor driver)
- at least 8 GB RAM (16 GB recommended), CPU with 4 or more cores
- free disk space: about 20 GB per unit, up to about 70 GB with navigation maps; GP units about
  6 GB, about 33 GB with a map

.NET, Java and Python do **not** need to be installed – everything required is included.

### Installation and first start

1. Download the ZIP file from **Releases**.
2. Unzip it into a folder you can write to (not into `C:\Program Files`).
3. Start `MIB3 Simulator.exe`. Your data (units, profiles, logs) is stored in the subfolder `Daten`.
4. **Load update …** → choose your unit's update file → the unit is created. If the file contains several HMI packages,
   the program asks which one the unit should get: `WLarge` = 10", `Large` = 9.2", `Small` = 8"; `EU` = Europe,
   `NAR` = North America. GP units use one package for all screen sizes.
5. **Start unit**.

### Notes

- Unofficial project; not affiliated with Volkswagen AG or LG Electronics. All trademarks belong to their owners.
- Use at your own risk, without any warranty.
- Only use software that you legally own.

### License

All rights reserved. There is (as yet) no open-source license for the simulator itself.
The bundled third-party components (Java, QEMU, Linux, 7-Zip, .NET) are subject to their own licenses – see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
