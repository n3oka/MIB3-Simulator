# MIB3 Simulator

**Deutsch** · [English](#english)

Windows-Programm, das die Infotainment-Unit **MIB3 von LG und Preh („MOI3“)** auf dem PC nachbildet – die Units von VW
(z. B. Golf 8), Seat/Cupra und Škoda. Dabei läuft die **Original-Software der Unit**: die Bedienoberfläche (HMI) in einer Java-Laufzeit, die
Unit-Programme (Software-Update „swup“, REM, Navigation) in einer virtuellen ARM-Maschine (QEMU).

> **Es ist keine Software von Volkswagen oder den Herstellern der Units enthalten.** Sie brauchen die Update-Datei Ihrer eigenen Unit
> (z. B. `MOI3_EU_VW_R9890L …`). Der Simulator legt die Unit daraus an.

**Stand:** Beta – Download unter [Releases](https://github.com/n3oka/MIB3-Simulator/releases).

## Unterstützte Firmware

Nicht nur der Golf 8: Der Simulator nimmt die Update-Dateien der LG-Units mit 8, 9,2 und 10 Zoll (EU), der
Facelift-Units „MOI3 GP“ mit 10 bis 15 Zoll und der Preh-Units mit 8 und 9,2 Zoll.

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
| 8 und 9,2 Zoll (Preh) | VW | `MOI3_EU_VWMQB_P…` | 01xx–03xx | 0330, 0334 (kurz: 0156, 0278, 0306) |
| 8 und 9,2 Zoll (Preh) | Škoda | `MOI3_EU_SKMQB_P…` | 01xx–03xx | 0330 (kurz: 0155) |
| 8 und 9,2 Zoll (Preh GP) | VW, Seat, Škoda | `MOI3GP_EU…MQB_P…` | 05xx | 0519 (kurz: 0517) |
| 800 × 480 (MEN3) | Škoda | `MEN3_EU_SK370_P9305P` | 0463 | 0463 (mit Ordner `X463`) |

„Geprüft“ heißt: Unit aus der Update-Datei angelegt, gestartet und per Touch bedient (Homescreen, Apps, Wischen);
„kurz“: nur angelegt und gestartet.

Andere Stände dieser Reihen sollten ebenso laufen, sind aber nicht einzeln geprüft. Entwickelt wird der Simulator mit
der VW-Software 1989; bei anderen Marken und Größen kann noch etwas fehlen – Rückmeldungen bitte unter
[Issues](https://github.com/n3oka/MIB3-Simulator/issues).

**MOI3 GP von LG (Facelift):** Die Bildschirmgröße kann man neben der Unit-Liste auswählen. Für die Navigation einfach einen
USB-Stick mit dem Kartenupdate einstecken, die Karte wird dann in die Unit geladen – das EU-Kartenupdate der älteren
Units geht auch. Ohne Karte wird die Navi-App nicht angezeigt. Software-Updates und der Downloadmodus (REM) gehen bei
diesen Units noch nicht. Die Updates für Japan und Korea (`MOI3GP_JP_…`, `MOI3GP_KR_…`) gehen auch (kurz geprüft:
2650, 2768).

**MOI3 von Preh:** Hier läuft die Bedienoberfläche (HMI) der Unit. Navigation, Software-Updates und der Downloadmodus
(REM) gehen bei diesen Units nicht. Bei der GP kann man auch hier die Bildschirmgröße neben der Unit-Liste auswählen
(8 oder 9,2 Zoll). Die Updates für andere Länder (`MOI3_RW_…`, `MOI3_JP_…`, `MOI3_KR_…`) gehen auch
(kurz geprüft: 0156, 0303, 0308, 0330).

**MEN3 (Panasonic):** Fast alle Updates sind verschlüsselt, damit lässt sich keine Unit anlegen – das Programm sagt das beim
Laden. Bisher geht nur Škoda 0463, und zwar nur das Update mit dem Ordner `BIN\X463`. Die anderen mit derselben Nummer sind
auch verschlüsselt. Ton, Senderempfang, USB, Telefon, SmartLink und Updates gehen dort nicht.

**Nicht unterstützt:** verschlüsselte MEN3-Updates und MIB3-Units anderer Hersteller.

### Tasten der Unit

Manche Units haben echte Tasten am Bildschirm. Der Simulator zeigt sie unter dem Bild, wenn die Anzeige die Funktion
nicht selbst bietet:

| Unit | Tasten | Servicemodus (Engineering-Menü) |
|---|---|---|
| 10 Zoll VW, Seat, Cupra | keine – Home liegt auf der Anzeige | Home-Symbol 2 Sekunden halten |
| 10 Zoll Škoda | Home, Menü, Set | Home- oder Menü-Taste 2 Sekunden halten |
| 9,2 Zoll VW, 9,2 Zoll Škoda von Preh | Home, Menü | Menü-Taste 2 Sekunden halten |
| 8 Zoll VW, 8 Zoll Škoda von Preh | Menü | Menü-Taste 2 Sekunden halten |
| 8 und 9,2 Zoll Seat, Cupra | Menü – Home liegt auf der Anzeige | Menü-Taste 2 Sekunden halten |
| GP Škoda (LG) | Set – Home liegt auf der Anzeige | Home-Symbol 5 Sekunden halten |
| GP VW, Seat, Cupra (LG) | keine – Home liegt auf der Anzeige | Home-Symbol 11 Sekunden halten |
| MEN3 | Radio, Media, Phone, App, Car, Menu und der rechte Drehregler | – |

Set öffnet bei Škoda das Schnellmenü des Fahrzeugs, ein zweiter Druck schließt es wieder.

Die P-Taste und die Fahrprofil-Taste aus der Mittelkonsole sind auch unter dem Bild. Bei 8 und 9,2 Zoll zeigt die Unit
bei P nichts an, Seat und Cupra haben keine Fahrprofil-Taste (Fahrprofil dort über das Menü).

## Funktionen (Auswahl)

- Original-HMI der Unit, bedienbar mit Maus (Touch, Wischen, Tasten der Unit)
- Navigation mit Karte, Zielsuche und Zielführung – die Karte kommt per Kartenupdate in die Unit (nur LG-Units)
- Software-Updates wie im Auto: USB-Simulation (Stick aus Ordner oder RAR-Archiv), Customer Update, REM
  (Downloadmodus) – nur bei LG-Units, nicht bei GP
- Fahrzeugsimulation: Zündung (Klemme 15), Rückwärtsgang, Lichtsensor, Stillstand, Steuergeräte,
  Codierung/Anpassung der Unit (auch Import aus ODIS-/VCTool-Protokollen), Freischaltungen (FEC/SWaP)
- Profile, Bildschirmfotos, Protokolle

## Systemvoraussetzungen

- Windows 10 oder 11, 64 Bit
- Grafikkarte mit OpenGL 3.3 oder neuer (aktueller Treiber des Herstellers)
- mindestens 8 GB Arbeitsspeicher (16 GB empfohlen), Prozessor mit 4 oder mehr Kernen
- freier Speicher: ca. 20 GB je LG-Unit, mit Navigationskarten bis ca. 70 GB; GP-Units von LG ca. 6 GB,
  mit Karte ca. 33 GB; Preh- und MEN3-Units nur ca. 1 GB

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

- Inoffizielles Projekt; nicht verbunden mit der Volkswagen AG, LG Electronics, Preh oder Panasonic. Alle genannten Marken
  gehören ihren Inhabern.
- Nutzung auf eigene Gefahr, ohne Gewähr.
- Verwenden Sie nur Software, die Sie rechtmäßig besitzen.

## Lizenz

Alle Rechte vorbehalten. Für den Simulator selbst gilt (noch) keine Open-Source-Lizenz.
Die mitgelieferten Fremdkomponenten (Java, QEMU, Linux, 7-Zip, .NET) stehen unter ihren eigenen Lizenzen – siehe
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Die Lizenztexte liegen im ZIP im Ordner `Lizenzen`. Die Quelltexte der
GPL-, LGPL- und MPL-Komponenten stehen als `MIB3-Simulator-Quelltexte.zip` unter
[Releases](https://github.com/n3oka/MIB3-Simulator/releases); zum Benutzen des Simulators braucht man diese Datei nicht.

---

<a name="english"></a>
## English

Windows program that simulates the **MIB3 infotainment unit made by LG and Preh ("MOI3")** on a PC – the units of VW
(e.g. Golf 8), Seat/Cupra and Škoda. It runs the **unit's original software**: the user interface (HMI) in a Java runtime, the unit programs
(software update "swup", REM, navigation) in a virtual ARM machine (QEMU).

> **No software from Volkswagen or the unit manufacturers is included.** You need the update file of your own unit
> (e.g. `MOI3_EU_VW_R9890L …`); the simulator creates the unit from it.

**Status:** beta – download under [Releases](https://github.com/n3oka/MIB3-Simulator/releases).

### Supported firmware

Not only Golf 8: the simulator takes the update files of the LG units with 8", 9.2" and 10" displays (Europe), of the
facelift units "MOI3 GP" with 10" to 15" displays and of the Preh units with 8" and 9.2" displays.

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
| 8" and 9.2" (Preh) | VW | `MOI3_EU_VWMQB_P…` | 01xx–03xx | 0330, 0334 (briefly: 0156, 0278, 0306) |
| 8" and 9.2" (Preh) | Škoda | `MOI3_EU_SKMQB_P…` | 01xx–03xx | 0330 (briefly: 0155) |
| 8" and 9.2" (Preh GP) | VW, Seat, Škoda | `MOI3GP_EU…MQB_P…` | 05xx | 0519 (briefly: 0517) |
| 800 × 480 (MEN3) | Škoda | `MEN3_EU_SK370_P9305P` | 0463 | 0463 (with folder `X463`) |

“Tested” means: unit created from the update file, started and operated by touch (home screen, apps, swiping);
“briefly”: only created and started.

Other versions of these series should work as well but have not been tested individually. The simulator is developed with
VW software 1989; with other brands and sizes something may still be missing – please report it under
[Issues](https://github.com/n3oka/MIB3-Simulator/issues).

**MOI3 GP by LG (facelift):** you can choose the screen size next to the unit list. For navigation just plug in a USB stick with
the map update and the map gets loaded into the unit – the EU map update of the older units works too. Without a map the
navigation app is not shown. Software updates and the download mode (REM) don't work for these units yet. The updates for
Japan and Korea (`MOI3GP_JP_…`, `MOI3GP_KR_…`) work too (briefly tested: 2650, 2768).

**MOI3 by Preh:** the user interface (HMI) of the unit runs. Navigation, software updates and the download mode (REM) don't
work for these units. For the GP you can choose the screen size next to the unit list here too (8" or 9.2"). The updates for
other countries (`MOI3_RW_…`, `MOI3_JP_…`, `MOI3_KR_…`) work too (briefly tested:
0156, 0303, 0308, 0330).

**MEN3 (Panasonic):** almost all updates are encrypted, so no unit can be created from them – the program tells you when you
load one. So far only Škoda 0463 works, and only the update with the folder `BIN\X463`. The others with the same number are
encrypted too. Sound, radio reception, USB, phone, SmartLink and updates don't work there.

**Not supported:** encrypted MEN3 updates and MIB3 units from other manufacturers.

### Unit buttons

Some units have physical buttons next to the screen. The simulator shows them below the picture where the display does
not offer the function itself:

| Unit | Buttons | Service mode (engineering menu) |
|---|---|---|
| 10" VW, Seat, Cupra | none – Home is on the display | hold the Home icon for 2 seconds |
| 10" Škoda | Home, Menu, Set | hold the Home or Menu button for 2 seconds |
| 9.2" VW, 9.2" Škoda by Preh | Home, Menu | hold the Menu button for 2 seconds |
| 8" VW, 8" Škoda by Preh | Menu | hold the Menu button for 2 seconds |
| 8" and 9.2" Seat, Cupra | Menu – Home is on the display | hold the Menu button for 2 seconds |
| GP Škoda (LG) | Set – Home is on the display | hold the Home icon for 5 seconds |
| GP VW, Seat, Cupra (LG) | none – Home is on the display | hold the Home icon for 11 seconds |
| MEN3 | Radio, Media, Phone, App, Car, Menu and the right rotary knob | – |

On Škoda units, Set opens the vehicle shortcut menu; pressing it again closes the menu.

The P button and the driving mode button from the centre console are below the picture too. With 8" and 9.2" displays the
unit shows nothing for P; Seat and Cupra have no driving mode button (use the menu there).

### Features (selection)

- The unit's original HMI, operated with the mouse (touch, swipe, unit buttons)
- Navigation with map, destination search and route guidance – the map gets into the unit through a map update (LG units
  only)
- Software updates as in the car: USB simulation (stick from a folder or a RAR archive), customer update, REM
  (download mode) – LG units only, not for GP
- Vehicle simulation: ignition (terminal 15), reverse gear, light sensor, standstill, control units,
  coding/adaptation of the unit (also imported from ODIS/VCTool logs), activations (FEC/SWaP)
- Profiles, screenshots, logs

### Requirements

- Windows 10 or 11, 64-bit
- Graphics card with OpenGL 3.3 or newer (current vendor driver)
- at least 8 GB RAM (16 GB recommended), CPU with 4 or more cores
- free disk space: about 20 GB per LG unit, up to about 70 GB with navigation maps; GP units by LG about
  6 GB, about 33 GB with a map; Preh and MEN3 units only about 1 GB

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

- Unofficial project; not affiliated with Volkswagen AG, LG Electronics, Preh or Panasonic. All trademarks belong to their
  owners.
- Use at your own risk, without any warranty.
- Only use software that you legally own.

### License

All rights reserved. There is (as yet) no open-source license for the simulator itself.
The bundled third-party components (Java, QEMU, Linux, 7-Zip, .NET) are subject to their own licenses – see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The license texts are in the ZIP in the folder `Lizenzen`. The source code
of the GPL, LGPL and MPL components is available as `MIB3-Simulator-Quelltexte.zip` under
[Releases](https://github.com/n3oka/MIB3-Simulator/releases); you don't need that file to use the simulator.
