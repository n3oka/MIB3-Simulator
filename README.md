# MIB3 Simulator

**Deutsch** · [English](#english)

Windows-Programm, das die Infotainment-Unit **MIB3 von LG („MOI3“, z. B. VW Golf 8)** auf dem PC nachbildet.
Dabei läuft die **Original-Software der Unit**: die Bedienoberfläche (HMI) in einer Java-Laufzeit, die
Unit-Programme (Software-Update „swup“, REM, Navigation) in einer virtuellen ARM-Maschine (QEMU).

> **Es ist keine Software von Volkswagen oder LG enthalten.** Sie brauchen die Update-Datei Ihrer eigenen Unit
> (z. B. `MOI3_EU_VW_R9890L …`). Der Simulator legt die Unit daraus an.

**Stand:** Das erste Release (ZIP) ist in Vorbereitung.

## Funktionen (Auswahl)

- Original-HMI der Unit, bedienbar mit Maus (Touch, Wischen, Tasten der Unit)
- Software-Updates wie im Auto: USB-Simulation (Stick aus Ordner oder RAR-Archiv), Customer Update, REM
  (Downloadmodus), Navigationskarten-Update
- Fahrzeugsimulation: Zündung (Klemme 15), Rückwärtsgang, Lichtsensor, Stillstand, Steuergeräte,
  Codierung/Anpassung der Unit (auch Import aus ODIS-/VCTool-Protokollen), Freischaltungen (FEC/SWaP)
- Profile, Bildschirmfotos, Protokolle

## Systemvoraussetzungen

- Windows 10 oder 11, 64 Bit
- Grafikkarte mit OpenGL 3.3 oder neuer (aktueller Treiber des Herstellers)
- mindestens 8 GB Arbeitsspeicher (16 GB empfohlen), Prozessor mit 4 oder mehr Kernen
- freier Speicher: ca. 20 GB je Unit, mit Navigationskarten bis ca. 70 GB

.NET, Java und Python müssen **nicht** installiert sein – alles Nötige ist im Programm enthalten.

## Installation und erster Start

1. Unter **Releases** die ZIP-Datei herunterladen.
2. In einen Ordner mit Schreibrechten entpacken (nicht nach `C:\Programme`).
3. `MIB3 Simulator.exe` starten. Eigene Daten (Units, Profile, Protokolle) liegen im Unterordner `Daten`.
4. **Update laden …** → Update-Datei Ihrer Unit wählen → die Unit wird angelegt.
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

Windows program that simulates the **LG-made MIB3 infotainment unit ("MOI3", e.g. VW Golf 8)** on a PC.
It runs the **unit's original software**: the user interface (HMI) in a Java runtime, the unit programs
(software update "swup", REM, navigation) in a virtual ARM machine (QEMU).

> **No Volkswagen or LG software is included.** You need the update file of your own unit
> (e.g. `MOI3_EU_VW_R9890L …`); the simulator creates the unit from it.

**Status:** the first release (ZIP) is being prepared.

### Features (selection)

- The unit's original HMI, operated with the mouse (touch, swipe, unit keys)
- Software updates as in the car: USB simulation (stick from a folder or a RAR archive), customer update, REM
  (download mode), navigation map update
- Vehicle simulation: ignition (terminal 15), reverse gear, light sensor, standstill, control units,
  coding/adaptation of the unit (also imported from ODIS/VCTool logs), activations (FEC/SWaP)
- Profiles, screenshots, logs

### Requirements

- Windows 10 or 11, 64-bit
- Graphics card with OpenGL 3.3 or newer (current vendor driver)
- at least 8 GB RAM (16 GB recommended), CPU with 4 or more cores
- free disk space: about 20 GB per unit, up to about 70 GB with navigation maps

.NET, Java and Python do **not** need to be installed – everything required is included.

### Installation and first start

1. Download the ZIP file from **Releases**.
2. Unzip it into a folder you can write to (not into `C:\Program Files`).
3. Start `MIB3 Simulator.exe`. Your data (units, profiles, logs) is stored in the subfolder `Daten`.
4. **Update laden …** (load update) → choose your unit's update file → the unit is created.
5. **Unit starten** (start unit).

### Notes

- Unofficial project; not affiliated with Volkswagen AG or LG Electronics. All trademarks belong to their owners.
- Use at your own risk, without any warranty.
- Only use software that you legally own.

### License

All rights reserved. There is (as yet) no open-source license for the simulator itself.
The bundled third-party components (Java, QEMU, Linux, 7-Zip, .NET) are subject to their own licenses – see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
