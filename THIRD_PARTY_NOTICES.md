# Third-party notices / Fremdkomponenten

The release ZIP of the MIB3 Simulator contains the following third-party components. They are distributed
unchanged under their own licenses; the license texts are included in the ZIP next to each component.
Das Release-ZIP enthält die folgenden Fremdkomponenten unverändert unter ihren eigenen Lizenzen; die Lizenztexte
liegen im ZIP jeweils bei der Komponente.

**Source code / Quelltext:** for every component licensed under the GPL or LGPL, the complete corresponding source
code is available at the addresses below.
Für alle Komponenten unter GPL oder LGPL ist der vollständige Quelltext unter den genannten Adressen erhältlich.

| Component | Version | License | Source |
|---|---|---|---|
| .NET Runtime and Windows Desktop (WPF), Microsoft | 8.0 | MIT | https://github.com/dotnet/runtime, https://github.com/dotnet/wpf |
| Eclipse Temurin JRE (Eclipse Adoptium) – `Laufzeit\java` | 11.0.32.1+1 | GPL-2.0 with Classpath Exception (texts in `Laufzeit\java\legal`) | https://github.com/adoptium/jdk11u |
| QEMU for Windows – `Laufzeit\qemu` (with its bundled libraries) | 11.1.0 | GPL-2.0 and others (see `Laufzeit\qemu`) | https://www.qemu.org/download/ , https://gitlab.com/qemu-project/qemu |
| 7-Zip (Igor Pavlov) – `Laufzeit\7zip` | 26.05 | LGPL-2.1, BSD-3-Clause, unRAR restriction | https://www.7-zip.org |
| Linux kernel (Alpine Linux `linux-virt`) – `Laufzeit\linux\vmlinuz` | 6.18.60-0-virt | GPL-2.0 | https://gitlab.alpinelinux.org/alpine/aports , https://www.kernel.org |
| Alpine Linux 3.24.4 (aarch64) packages in `Laufzeit\linux\initramfs.cpio` | see below | see below | https://gitlab.alpinelinux.org/alpine/aports (v3.24.4), https://dl-cdn.alpinelinux.org/alpine/v3.24/ |

## Alpine Linux packages in the virtual machine

Base system `alpine-minirootfs-3.24.4` (BusyBox GPL-2.0, musl MIT, …) plus:

| Package | Version | License |
|---|---|---|
| bash | 5.3.9-r1 | GPL-3.0-or-later |
| e2fsprogs, e2fsprogs-libs, libcom_err | 1.47.4-r0 | GPL-2.0-or-later AND LGPL-2.0-or-later AND BSD-3-Clause AND MIT |
| gdbm | 1.26-r0 | GPL-3.0-or-later |
| iproute2, iproute2-minimal, iproute2-ss, iproute2-tc | 7.0.0-r0 | GPL-2.0-or-later |
| libblkid | 2.42.3-r1 | LGPL-2.1-or-later |
| libbz2 | 1.0.8-r6 | bzip2-1.0.6 |
| libcap2 | 2.78-r0 | BSD-3-Clause OR GPL-2.0-only |
| libeconf | 0.8.3-r0 | MIT |
| libelf | 0.195-r0 | GPL-3.0-or-later AND (GPL-2.0-or-later OR LGPL-3.0-or-later) |
| libexpat | 2.10.0-r0 | MIT |
| libffi | 3.5.2-r1 | MIT |
| libgcc, libstdc++ | 15.2.0-r5 | GPL-2.0-or-later AND LGPL-2.1-or-later (with GCC runtime exception) |
| libmnl | 1.0.5-r2 | LGPL-2.1-or-later |
| libncursesw, libpanelw, ncurses-terminfo-base | 6.6_p20260516-r0 | X11 |
| libuuid | 2.42.3-r1 | BSD-3-Clause |
| libxtables | 1.8.13-r0 | GPL-2.0-or-later |
| mpdecimal | 4.0.1-r0 | BSD-2-Clause |
| python3 | 3.14.10-r1 | PSF-2.0 |
| readline | 8.3.3-r1 | GPL-3.0-or-later |
| sqlite-libs | 3.53.4-r0 | blessing (public domain) |
| xz-libs | 5.8.4-r0 | GPL-2.0-or-later AND 0BSD AND Public-Domain AND LGPL-2.1-or-later |
| zstd-libs | 1.5.7-r2 | BSD-3-Clause OR GPL-2.0-or-later |

The kernel modules come from the matching `linux-virt` package (`modloop-virt`, GPL-2.0).
