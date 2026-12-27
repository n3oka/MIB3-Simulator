# Third-party notices / Fremdkomponenten

The release ZIP of the MIB3 Simulator contains the following third-party components under their own licenses. All license
texts are in the ZIP: in the folder `Lizenzen` or next to the component.
Das Release-ZIP enthält die folgenden Fremdkomponenten unter ihren eigenen Lizenzen. Alle Lizenztexte liegen im ZIP: im
Ordner `Lizenzen` oder bei der Komponente.

**Source code / Quelltext:** the complete corresponding source code of all components under the GPL, LGPL or MPL, including
patches and build scripts, is in the file `MIB3-Simulator-Quelltexte.zip` on the same GitHub releases page as this ZIP
(https://github.com/n3oka/MIB3-Simulator/releases). The column "Source" names the folder inside that file.
Der vollständige Quelltext aller Komponenten unter GPL, LGPL oder MPL liegt samt Patches und Bauskripten in der Datei
`MIB3-Simulator-Quelltexte.zip` auf derselben GitHub-Release-Seite wie dieses ZIP. Die Spalte „Source“ nennt den Ordner darin.

| Component | Version | License | License text | Source |
|---|---|---|---|---|
| .NET Runtime and Windows Desktop (WPF), Microsoft | 8.0.34 | MIT; some Windows binaries: Microsoft .NET Library License | `dotnet-*.txt` | https://github.com/dotnet/runtime , https://github.com/dotnet/wpf |
| Eclipse Temurin JRE (Eclipse Adoptium) – `Laufzeit\java` | 11.0.32.1+1 | GPL-2.0 with Classpath Exception | `Laufzeit\java\legal` | `java` |
| QEMU – `Laufzeit\qemu` | 11.1.4 | GPL-2.0, parts LGPL-2.1, MIT, BSD | `Laufzeit\qemu\LICENSE`, `COPYING`, `COPYING.LIB`; `QEMU-copyright-notices.txt` | `qemu` |
| 7-Zip (Igor Pavlov) – `Laufzeit\7zip` | 26.05 | LGPL-2.1-or-later, BSD-3-Clause, BSD-2-Clause, unRAR restriction | `Laufzeit\7zip\License.txt`; `LGPL-2.1.txt` | `7zip` |
| Linux kernel (Alpine Linux `linux-virt`) – `Laufzeit\linux\vmlinuz` | 6.18.60-r0 | GPL-2.0-only | `GPL-2.0.txt` | `alpine\linux-lts` |
| Alpine Linux 3.24.4 (aarch64) packages in `Laufzeit\linux\initramfs.cpio` | see below | see below | see below | `alpine` |
| Unicode character properties (text direction, Arabic letter forms) inside the program | – | Unicode-DFS-2016 | `Unicode-License.txt` | https://www.unicode.org/ucd/ |

## QEMU

`qemu-system-aarch64.exe` and `qemu-img.exe` were built for this program from the QEMU 11.1.4 source code, with only the parts the
simulator needs. The source code was modified on 2026-12-26 to make the emulation faster (`faster-tcg.patch`). This patch and the
build recipe are in the source package in `qemu\rezept`. The compiler's runtime parts inside these files: mingw-w64 (`mingw-w64-runtime.txt`) and libgcc
(GPL-3.0-or-later WITH GCC-exception-3.1, `GPL-3.0.txt`, `GCC-Runtime-Library-Exception-3.1.txt`).
`qemu-system-aarch64.exe` und `qemu-img.exe` sind für dieses Programm aus dem Quelltext von QEMU 11.1.4 gebaut, nur mit den Teilen,
die der Simulator braucht. Der Quelltext wurde am 26.12.2026 geändert, damit die Emulation schneller läuft (`faster-tcg.patch`).
Dieser Patch und das Baurezept liegen im Quelltext-Paket unter `qemu\rezept`.

`qemu-system-men3.exe` (for MEN3 units) was built from the same source code with the changes in `qemu\rezept-men3` of the source package
(December 2026: new board, timers, clock rate); the compiler's runtime parts are the same.
`qemu-system-men3.exe` (für die MEN3) ist aus demselben Quelltext mit den Änderungen aus `qemu\rezept-men3` des Quelltext-Pakets gebaut
(Dezember 2026: neues Board, Zeitgeber, Uhrtempo); die Laufzeitteile des Compilers sind dieselben.

Libraries in `Laufzeit\qemu`, unchanged from the MSYS2 project (https://packages.msys2.org) / Bibliotheken, unverändert von MSYS2:

| File (`.dll`) | Project | Version | License | Text in `Lizenzen` | Source |
|---|---|---|---|---|---|
| libglib-2.0-0 | GLib | 2.90.3 | LGPL-2.1-or-later | `LGPL-2.1.txt` | `qemu\bibliotheken\glib2` |
| libintl-8 | GNU gettext (libintl) | 1.0 | LGPL-2.1-or-later | `LGPL-2.1.txt` | `qemu\bibliotheken\gettext` |
| libiconv-2 | GNU libiconv | 1.19.1 | LGPL-2.1-or-later | `LGPL-2.1.txt` | `qemu\bibliotheken\libiconv` |
| libpcre2-8-0 | PCRE2 | 10.50 | BSD-3-Clause | `PCRE2-BSD-3-Clause.txt` | `qemu\bibliotheken\pcre2` |
| libslirp-0 | libslirp | 4.9.8 | BSD-3-Clause | `libslirp-BSD-3-Clause.txt` | `qemu\bibliotheken\libslirp` |
| libz-1 | zlib | 1.4 | Zlib | `zlib.txt` | `qemu\bibliotheken\zlib` |
| libzstd | Zstandard | 1.6.0 | BSD-3-Clause OR GPL-2.0-or-later | `Zstandard-BSD-3-Clause.txt` | `qemu\bibliotheken\zstd` |
| libfdt-1 | libfdt (dtc) | 1.8.1 | GPL-2.0-or-later OR BSD-2-Clause | `GPL-2.0.txt` | `qemu\bibliotheken\dtc` |
| libwinpthread-1 | winpthreads (mingw-w64) | 14.0.0 | MIT AND BSD-3-Clause | `winpthreads-MIT-BSD.txt` | https://www.mingw-w64.org/ |

## Alpine Linux packages in the virtual machine / Alpine-Pakete in der virtuellen Maschine

The program files are unchanged. Parts of the base system that are not needed (package manager, `ssl_client`, start-up scripts)
were left out; the start script `init-mib3sim` belongs to the simulator.
Die Programmdateien sind unverändert. Nicht benötigte Teile des Grundsystems (Paketverwaltung, `ssl_client`, Startskripte) sind
weggelassen; das Startskript `init-mib3sim` gehört zum Simulator.

| Package | Version | License | Text in `Lizenzen` | Source |
|---|---|---|---|---|
| alpine-baselayout | 3.7.2-r1 | GPL-2.0-only | `GPL-2.0.txt` | `alpine\alpine-baselayout` |
| alpine-baselayout-data | 3.7.2-r1 | GPL-2.0-only | `GPL-2.0.txt` | `alpine\alpine-baselayout` |
| alpine-release | 3.24.4-r0 | MIT | – (version file only, MIT) | https://gitlab.alpinelinux.org/alpine/aports |
| bash | 5.3.9-r1 | GPL-3.0-or-later | `GPL-3.0.txt` | `alpine\bash` |
| busybox | 1.37.0-r31 | GPL-2.0-only | `GPL-2.0.txt` | `alpine\busybox` |
| busybox-binsh | 1.37.0-r31 | GPL-2.0-only | `GPL-2.0.txt` | `alpine\busybox` |
| ca-certificates-bundle | 20261020-r0 | MPL-2.0 AND MIT | `MPL-2.0.txt` | `alpine\ca-certificates` |
| e2fsprogs | 1.47.4-r0 | GPL-2.0-or-later AND LGPL-2.0-or-later AND BSD-3-Clause AND MIT | `e2fsprogs-NOTICE.txt`, `GPL-2.0.txt` | `alpine\e2fsprogs` |
| e2fsprogs-libs | 1.47.4-r0 | GPL-2.0-or-later AND LGPL-2.0-or-later AND BSD-3-Clause AND MIT | `e2fsprogs-NOTICE.txt`, `GPL-2.0.txt` | `alpine\e2fsprogs` |
| gdbm | 1.26-r0 | GPL-3.0-or-later | `GPL-3.0.txt` | `alpine\gdbm` |
| iproute2 | 7.0.0-r0 | GPL-2.0-or-later | `GPL-2.0.txt` | `alpine\iproute2` |
| iproute2-minimal | 7.0.0-r0 | GPL-2.0-or-later | `GPL-2.0.txt` | `alpine\iproute2` |
| iproute2-ss | 7.0.0-r0 | GPL-2.0-or-later | `GPL-2.0.txt` | `alpine\iproute2` |
| iproute2-tc | 7.0.0-r0 | GPL-2.0-or-later | `GPL-2.0.txt` | `alpine\iproute2` |
| kmod | 34.2-r1 | GPL-2.0-or-later AND LGPL-2.1-or-later | `GPL-2.0.txt`, `LGPL-2.1.txt` | `alpine\kmod` |
| libblkid | 2.42.3-r1 | LGPL-2.1-or-later | `LGPL-2.1.txt` | `alpine\util-linux` |
| libbz2 | 1.0.8-r6 | bzip2-1.0.6 | `bzip2.txt` | https://sourceware.org/bzip2/ |
| libcap2 | 2.78-r0 | BSD-3-Clause OR GPL-2.0-only | `libcap-License.txt` | `alpine\libcap` |
| libcom_err | 1.47.4-r0 | GPL-2.0-or-later AND LGPL-2.0-or-later AND BSD-3-Clause AND MIT | `e2fsprogs-NOTICE.txt` | `alpine\e2fsprogs` |
| libcrypto3 | 3.5.9-r0 | Apache-2.0 | `OpenSSL-Apache-2.0.txt` | https://www.openssl.org/ |
| libeconf | 0.8.3-r0 | MIT | `libeconf-MIT.txt` | `alpine\libeconf` |
| libelf | 0.195-r0 | GPL-3.0-or-later AND ( GPL-2.0-or-later OR LGPL-3.0-or-later ) | `GPL-3.0.txt`, `GPL-2.0.txt`, `LGPL-3.0.txt` | `alpine\elfutils` |
| libexpat | 2.10.0-r0 | MIT | `expat-MIT.txt` | https://libexpat.github.io/ |
| libffi | 3.5.2-r1 | MIT | `libffi-MIT.txt` | https://sourceware.org/libffi/ |
| libgcc | 15.2.0-r5 | GPL-3.0-or-later WITH GCC-exception-3.1 | `GPL-3.0.txt`, `GCC-Runtime-Library-Exception-3.1.txt` | `alpine\gcc` |
| libmnl | 1.0.5-r2 | LGPL-2.1-or-later | `LGPL-2.1.txt` | `alpine\libmnl` |
| libncursesw | 6.6_p20260516-r0 | X11 | `ncurses-X11.txt` | https://invisible-island.net/ncurses/ |
| libpanelw | 6.6_p20260516-r0 | X11 | `ncurses-X11.txt` | https://invisible-island.net/ncurses/ |
| libssl3 | 3.5.9-r0 | Apache-2.0 | `OpenSSL-Apache-2.0.txt` | https://www.openssl.org/ |
| libstdc++ | 15.2.0-r5 | GPL-3.0-or-later WITH GCC-exception-3.1 | `GPL-3.0.txt`, `GCC-Runtime-Library-Exception-3.1.txt` | `alpine\gcc` |
| libuuid | 2.42.3-r1 | BSD-3-Clause | `util-linux-BSD-3-Clause.txt` | `alpine\util-linux` |
| libxtables | 1.8.13-r0 | GPL-2.0-or-later | `GPL-2.0.txt` | `alpine\iptables` |
| linux-virt (kernel modules) | 6.18.60-r0 | GPL-2.0-only | `GPL-2.0.txt` | `alpine\linux-lts` |
| mpdecimal | 4.0.1-r0 | BSD-2-Clause | `mpdecimal-BSD-2-Clause.txt` | https://www.bytereef.org/mpdecimal/ |
| musl | 1.2.6-r3 | MIT | `musl-MIT.txt` | `alpine\musl` |
| musl-utils | 1.2.6-r3 | MIT AND BSD-2-Clause AND GPL-2.0-or-later | `musl-MIT.txt`, `musl-utils-BSD-2-Clause.txt`, `GPL-2.0.txt` | `alpine\musl` |
| ncurses-terminfo-base | 6.6_p20260516-r0 | X11 | `ncurses-X11.txt` | https://invisible-island.net/ncurses/ |
| python3 | 3.14.10-r1 | PSF-2.0 | `Python-PSF-2.0.txt`, `Python-incorporated-software.txt` | https://www.python.org/ |
| readline | 8.3.3-r1 | GPL-3.0-or-later | `GPL-3.0.txt` | `alpine\readline` |
| sqlite-libs | 3.53.4-r0 | blessing | – (public domain) | https://sqlite.org/ |
| xz-libs | 5.8.4-r0 | GPL-2.0-or-later AND 0BSD AND Public-Domain AND LGPL-2.1-or-later | `XZ-Utils.txt` | `alpine\xz` |
| zlib | 1.3.2-r1 | Zlib | `zlib.txt` | https://zlib.net/ |
| zstd-libs | 1.5.7-r2 | BSD-3-Clause OR GPL-2.0-or-later | `Zstandard-BSD-3-Clause.txt` | `alpine\zstd` |

## License texts in the folder `Lizenzen` / Lizenztexte im Ordner `Lizenzen`

| File | Applies to |
|---|---|
| `GPL-2.0.txt` | all components under the GPL 2.0 |
| `GPL-3.0.txt` | all components under the GPL 3.0 |
| `LGPL-2.1.txt` | all components under the LGPL 2.1 |
| `LGPL-3.0.txt` | libelf |
| `GCC-Runtime-Library-Exception-3.1.txt` | libgcc, libstdc++ |
| `MPL-2.0.txt` | ca-certificates-bundle |
| `OpenSSL-Apache-2.0.txt` | OpenSSL (Apache License 2.0) |
| `QEMU-copyright-notices.txt` | parts of QEMU under MIT, BSD and similar licenses |
| `libslirp-BSD-3-Clause.txt` | libslirp |
| `PCRE2-BSD-3-Clause.txt` | PCRE2 |
| `winpthreads-MIT-BSD.txt` | winpthreads |
| `mingw-w64-runtime.txt` | mingw-w64 runtime in the QEMU programs |
| `zlib.txt` | zlib (QEMU and virtual machine) |
| `Zstandard-BSD-3-Clause.txt` | Zstandard (QEMU and virtual machine) |
| `musl-MIT.txt` | musl, musl-utils |
| `musl-utils-BSD-2-Clause.txt` | musl-utils |
| `e2fsprogs-NOTICE.txt` | e2fsprogs, e2fsprogs-libs, libcom_err |
| `util-linux-BSD-3-Clause.txt` | libuuid |
| `libeconf-MIT.txt` | libeconf |
| `libcap-License.txt` | libcap |
| `XZ-Utils.txt` | xz-libs |
| `bzip2.txt` | libbz2 |
| `expat-MIT.txt` | libexpat |
| `libffi-MIT.txt` | libffi |
| `ncurses-X11.txt` | libncursesw, libpanelw, ncurses-terminfo-base |
| `mpdecimal-BSD-2-Clause.txt` | mpdecimal |
| `Python-PSF-2.0.txt` | Python |
| `Python-incorporated-software.txt` | software contained in Python |
| `dotnet-LICENSE-MIT.txt` | .NET Runtime and Windows Desktop |
| `dotnet-Library-License.txt` | some Windows binaries of .NET |
| `dotnet-ThirdPartyNotices.txt` | components contained in .NET and Windows Desktop |
| `dotnet-Runtime-ThirdPartyNotices.txt` | components contained in the .NET Runtime 8.0.34 |
| `Unicode-License.txt` | Unicode character properties |
