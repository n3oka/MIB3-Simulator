# Third-party notices / Fremdkomponenten

The release ZIP of the MIB3 Simulator contains the following third-party components. They are distributed
unchanged under their own licenses. The license texts are in the ZIP, in the folder `Lizenzen` or next to the
component; for entries marked ¹ the text is on the linked project page.
Das Release-ZIP enthält die folgenden Fremdkomponenten unverändert unter ihren eigenen Lizenzen. Die Lizenztexte
liegen im ZIP im Ordner `Lizenzen` oder bei der Komponente; bei Einträgen mit ¹ steht der Text auf der verlinkten
Projektseite.

**Source code / Quelltext:** for every component licensed under the GPL or LGPL, the complete corresponding source
code is available at the addresses below.
Für alle Komponenten unter GPL oder LGPL ist der vollständige Quelltext unter den genannten Adressen erhältlich.

| Component | Version | License | Source |
|---|---|---|---|
| .NET Runtime and Windows Desktop (WPF), Microsoft | 8.0 | MIT; some Windows binaries: Microsoft .NET Library License | https://github.com/dotnet/runtime , https://github.com/dotnet/wpf |
| Eclipse Temurin JRE (Eclipse Adoptium) – `Laufzeit\java` | 11.0.32.1+1 | GPL-2.0 with Classpath Exception (texts in `Laufzeit\java\legal`) | https://github.com/adoptium/jdk11u |
| QEMU for Windows, 64-bit build by Stefan Weil – `Laufzeit\qemu` | 11.1.0 (installer of 2026-08-11) | GPL-2.0, parts LGPL-2.1 (`Laufzeit\qemu\COPYING`, `COPYING.LIB`) | https://qemu.weilnetz.de/ , https://github.com/stweil/qemu/tree/ar7 , https://gitlab.com/qemu-project/qemu |
| Libraries bundled with QEMU – `Laufzeit\qemu\*.dll` | see below | see below | see below |
| 7-Zip (Igor Pavlov) – `Laufzeit\7zip` | 26.05 | LGPL-2.1-or-later, BSD-3-Clause, BSD-2-Clause, unRAR restriction (`Laufzeit\7zip\License.txt`) | https://www.7-zip.org |
| Linux kernel (Alpine Linux `linux-virt`) – `Laufzeit\linux\vmlinuz` | 6.18.60-0-virt | GPL-2.0 | https://gitlab.alpinelinux.org/alpine/aports , https://www.kernel.org |
| Alpine Linux 3.24.4 (aarch64) packages in `Laufzeit\linux\initramfs.cpio` | see below | see below | https://gitlab.alpinelinux.org/alpine/aports (v3.24.4), https://dl-cdn.alpinelinux.org/alpine/v3.24/ , https://distfiles.alpinelinux.org/distfiles/v3.24/ |

## Libraries bundled with QEMU / Mit QEMU gelieferte Bibliotheken

Files in `Laufzeit\qemu`, taken unchanged from the QEMU installer named above. They are built by the MSYS2 project
(build recipes: https://github.com/msys2/MINGW-packages , source packages: https://repo.msys2.org/mingw/sources/ ).
A version is given where the file itself states one.

| Files (`.dll`) | Project | License | Text in `Lizenzen` |
|---|---|---|---|
| SDL2 | [SDL 2](https://github.com/libsdl-org/SDL) | Zlib | `qemu\sdl.txt` |
| SDL2_image | [SDL_image 2](https://github.com/libsdl-org/SDL_image) | Zlib | `qemu\sdl.txt` |
| brlapi-0.8 | [BRLTTY (BrlAPI)](https://brltty.app/) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libLerc | [LERC](https://github.com/Esri/lerc) | Apache-2.0 | `openssl-Apache-2.0.txt` |
| libSvtAv1Enc-4 | [SVT-AV1](https://gitlab.com/AOMediaCodec/SVT-AV1) | BSD-3-Clause-Clear | ¹ |
| libaom | [AOM AV1 codec](https://aomedia.googlesource.com/aom) | BSD-2-Clause | `qemu\aom.txt` |
| libatk-1.0-0 | [ATK (at-spi2-core)](https://gitlab.gnome.org/GNOME/at-spi2-core) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libavif-16 | [libavif](https://github.com/AOMediaCodec/libavif) | BSD-2-Clause | `qemu\libavif.txt` |
| libbrotlicommon, libbrotlidec, libbrotlienc | [Brotli](https://github.com/google/brotli) | MIT | `qemu\brotli.txt` |
| libbz2-1 | [bzip2](https://sourceware.org/bzip2/) | bzip2-1.0.6 | `bzip2.txt` |
| libcacard-0 | [libcacard](https://gitlab.freedesktop.org/spice/libcacard) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libcairo-2, libcairo-gobject-2 | [cairo](https://www.cairographics.org/) | LGPL-2.1 OR MPL-1.1 | `LGPL-2.1.txt` |
| libcapstone | [Capstone](https://www.capstone-engine.org/) | BSD-3-Clause | `qemu\capstone.txt` |
| libcrypto-3-x64, libssl-3-x64 | [OpenSSL 3.6.3](https://www.openssl.org/) | Apache-2.0 | `openssl-Apache-2.0.txt` |
| libcurl-4 | [curl 8.21.0](https://curl.se/) | curl | `qemu\curl.txt` |
| libdatrie-1 | [libdatrie](https://github.com/tlwg/libdatrie) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libdav1d-7 | [dav1d 1.5.4](https://code.videolan.org/videolan/dav1d) | BSD-2-Clause | `qemu\libavif.txt` |
| libdb-6.2 | [Oracle Berkeley DB 6.2](https://www.oracle.com/database/technologies/related/berkeleydb.html) | AGPL-3.0 | `AGPL-3.0.txt` |
| libdeflate | [libdeflate](https://github.com/ebiggers/libdeflate) | MIT | ¹ |
| libepoxy-0 | [libepoxy](https://github.com/anholt/libepoxy) | MIT | ¹ |
| libexpat-1 | [Expat 2.8.3](https://libexpat.github.io/) | MIT | `expat-MIT.txt` |
| libfdt-1 | [libfdt (dtc)](https://git.kernel.org/pub/scm/utils/dtc/dtc.git) | GPL-2.0-or-later OR BSD-2-Clause | `GPL-2.0.txt` |
| libffi-8 | [libffi](https://sourceware.org/libffi/) | MIT | `libffi-MIT.txt` |
| libfontconfig-1 | [Fontconfig](https://gitlab.freedesktop.org/fontconfig/fontconfig) | MIT (HPND) | `qemu\fontconfig.txt` |
| libfreetype-6 | [FreeType 2.14.3](https://freetype.org/) | FTL OR GPL-2.0-or-later | `qemu\freetype.txt` |
| libfribidi-0 | [FriBidi](https://github.com/fribidi/fribidi) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libgcc_s_seh-1, libssp-0, libstdc++-6 | [GCC runtime](https://gcc.gnu.org/) | GPL-3.0-or-later WITH GCC-exception-3.1 | `GPL-3.0.txt`, `GCC-Runtime-Library-Exception-3.1.txt` |
| libgdk-3-0, libgtk-3-0 | [GTK 3.24.52](https://www.gtk.org/) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libgdk_pixbuf-2.0-0 | [GdkPixbuf 2.44.7](https://gitlab.gnome.org/GNOME/gdk-pixbuf) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libgio-2.0-0, libglib-2.0-0, libgmodule-2.0-0, libgobject-2.0-0 | [GLib 2.88.3](https://gitlab.gnome.org/GNOME/glib) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libgmp-10 | [GMP](https://gmplib.org/) | LGPL-3.0-or-later OR GPL-2.0-or-later | `LGPL-3.0.txt`, `GPL-2.0.txt` |
| libgnutls-30 | [GnuTLS](https://www.gnutls.org/) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libgraphite2 | [Graphite2](https://github.com/silnrsi/graphite) | LGPL-2.1-or-later (also MPL, GPL) | `LGPL-2.1.txt` |
| libgstapp-1.0-0, libgstbase-1.0-0, libgstreamer-1.0-0 | [GStreamer](https://gstreamer.freedesktop.org/) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libharfbuzz-0 | [HarfBuzz](https://github.com/harfbuzz/harfbuzz) | MIT | `qemu\harfbuzz.txt` |
| libhogweed-7, libnettle-9 | [Nettle](https://www.lysator.liu.se/~nisse/nettle/) | LGPL-3.0-or-later OR GPL-2.0-or-later | `LGPL-3.0.txt`, `GPL-2.0.txt` |
| libhwy | [Highway](https://github.com/google/highway) | Apache-2.0 OR BSD-3-Clause | `openssl-Apache-2.0.txt` |
| libiconv-2 | [GNU libiconv 1.19](https://www.gnu.org/software/libiconv/) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libidn2-0 | [GNU Libidn2](https://www.gnu.org/software/libidn/) | LGPL-3.0-or-later OR GPL-2.0-or-later | `LGPL-3.0.txt`, `GPL-2.0.txt` |
| libintl-8 | [GNU gettext (libintl)](https://www.gnu.org/software/gettext/) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libjack64 | [JACK 2 (client library)](https://github.com/jackaudio/jack2) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libjbig-0 | [JBIG-KIT](https://www.cl.cam.ac.uk/~mgk25/jbigkit/) | GPL-2.0-or-later | `GPL-2.0.txt` |
| libjpeg-8 | [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo) | IJG AND BSD-3-Clause AND Zlib | `qemu\libjpeg-turbo.txt` |
| libjxl, libjxl_cms | [libjxl](https://github.com/libjxl/libjxl) | BSD-3-Clause | `qemu\libjxl.txt` |
| liblcms2-2 | [Little CMS 2](https://github.com/mm2/Little-CMS) | MIT | `qemu\lcms2.txt` |
| liblz4 | [LZ4 1.10.0](https://github.com/lz4/lz4) | BSD-2-Clause | ¹ |
| liblzma-5 | [XZ Utils 5.8.3 (liblzma)](https://tukaani.org/xz/) | 0BSD | `qemu\xz.txt` |
| liblzo2-2 | [LZO 2](https://www.oberhumer.com/opensource/lzo/) | GPL-2.0-or-later | `GPL-2.0.txt` |
| libncursesw6 | [ncurses](https://invisible-island.net/ncurses/) | X11 | `ncurses-X11.txt` |
| libnfs-16 | [libnfs](https://github.com/sahlberg/libnfs) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libnspr4, libplc4, libplds4 | [NSPR 4.40](https://firefox-source-docs.mozilla.org/nspr/) | MPL-2.0 | `MPL-2.0.txt` |
| libopus-0 | [Opus](https://github.com/xiph/opus) | BSD-3-Clause | `qemu\opus.txt` |
| liborc-0.4-0 | [ORC](https://gitlab.freedesktop.org/gstreamer/orc) | BSD-2-Clause AND BSD-3-Clause | ¹ |
| libp11-kit-0 | [p11-kit](https://github.com/p11-glue/p11-kit) | BSD-3-Clause | `qemu\p11-kit.txt` |
| libpango-1.0-0, libpangocairo-1.0-0, libpangoft2-1.0-0, libpangowin32-1.0-0 | [Pango 1.58.2](https://gitlab.gnome.org/GNOME/pango) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libpcre2-8-0 | [PCRE2](https://github.com/PCRE2Project/pcre2) | BSD-3-Clause | `qemu\pcre2.txt` |
| libpixman-1-0 | [pixman](https://gitlab.freedesktop.org/pixman/pixman) | MIT | ¹ |
| libpng16-16 | [libpng](http://www.libpng.org/pub/png/libpng.html) | libpng-2.0 | `qemu\libpng.txt` |
| libpsl-5 | [libpsl](https://github.com/rockdaboot/libpsl) | MIT | `qemu\libpsl.txt` |
| librav1e | [rav1e](https://github.com/xiph/rav1e) | BSD-2-Clause | ¹ |
| libsasl2-3 | [Cyrus SASL](https://github.com/cyrusimap/cyrus-sasl) | CMU (BSD style) | `qemu\cyrus-sasl.txt` |
| libsharpyuv-0, libwebp-7, libwebpdemux-2 | [libwebp](https://chromium.googlesource.com/webm/libwebp) | BSD-3-Clause | `qemu\libwebp.txt` |
| libslirp-0 | [libslirp](https://gitlab.freedesktop.org/slirp/libslirp) | BSD-3-Clause | ¹ |
| libsnappy | [Snappy](https://github.com/google/snappy) | BSD-3-Clause | `qemu\snappy.txt` |
| libspice-server-1 | [SPICE server](https://gitlab.freedesktop.org/spice/spice) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libssh | [libssh](https://www.libssh.org/) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libssh2-1 | [libssh2 1.11.1](https://github.com/libssh2/libssh2) | BSD-3-Clause | `qemu\libssh2.txt` |
| libsystre-0, libtre-5 | [TRE, libsystre](https://github.com/laurikari/tre) | BSD-2-Clause | ¹ |
| libtasn1-6 | [GNU Libtasn1](https://www.gnu.org/software/libtasn1/) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libthai-0 | [LibThai](https://github.com/tlwg/libthai) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libtiff-6 | [LibTIFF](https://gitlab.com/libtiff/libtiff) | libtiff (MIT style) | `qemu\libtiff.txt` |
| libu2f-emu-0 | [libu2f-emu](https://github.com/Agnoctopus/libu2f-emu) | GPL-2.0-or-later | `GPL-2.0.txt` |
| libunistring-5 | [GNU libunistring 1.4.2](https://www.gnu.org/software/libunistring/) | LGPL-3.0-or-later OR GPL-2.0-or-later | `LGPL-3.0.txt`, `GPL-2.0.txt` |
| libusb-1.0 | [libusb 1.0.30](https://github.com/libusb/libusb) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libusbredirparser-1 | [usbredir](https://gitlab.freedesktop.org/spice/usbredir) | LGPL-2.1-or-later | `LGPL-2.1.txt` |
| libvirglrenderer-1 | [virglrenderer](https://gitlab.freedesktop.org/virgl/virglrenderer) | MIT | ¹ |
| libwinpthread-1 | [winpthreads (mingw-w64)](https://www.mingw-w64.org/) | MIT AND BSD-3-Clause | `qemu\winpthreads.txt` |
| libyuv | [libyuv](https://chromium.googlesource.com/libyuv/libyuv) | BSD-3-Clause | `qemu\libavif.txt` |
| libzstd | [Zstandard](https://github.com/facebook/zstd) | BSD-3-Clause OR GPL-2.0 | `qemu\zstd.txt` |
| nss3, nssutil3 | [NSS 3.126](https://firefox-source-docs.mozilla.org/security/nss/) | MPL-2.0 | `MPL-2.0.txt` |
| zlib1 | [zlib](https://zlib.net/) | Zlib | `zlib.txt` |

## Alpine Linux packages in the virtual machine

Base system `alpine-minirootfs-3.24.4`:

| Package | Version | License |
|---|---|---|
| alpine-baselayout, alpine-baselayout-data | 3.7.2-r1 | GPL-2.0-only |
| alpine-keys | 2.6-r0 | MIT |
| alpine-release | 3.24.4-r0 | MIT |
| apk-tools, libapk | 3.0.9-r0 | GPL-2.0-only |
| busybox, busybox-binsh, ssl_client | 1.37.0-r31 | GPL-2.0-only |
| ca-certificates-bundle | 20261020-r0 | MPL-2.0 AND MIT |
| libcrypto3, libssl3 (OpenSSL) | 3.5.9-r0 | Apache-2.0 |
| musl | 1.2.6-r3 | MIT |
| musl-utils | 1.2.6-r3 | MIT AND BSD-2-Clause AND GPL-2.0-or-later |
| scanelf | 1.3.9-r1 | GPL-2.0-only |
| zlib | 1.3.2-r1 | Zlib |

Start-up system (Alpine `initramfs-virt`) / Startsystem:

| Package | Version | License |
|---|---|---|
| cryptsetup-libs | 2.8.6-r0 | GPL-2.0-or-later WITH cryptsetup-OpenSSL-exception |
| device-mapper-libs | 2.03.35-r3 | GPL-2.0-or-later AND LGPL-2.1-or-later |
| json-c ¹ ([project page](https://github.com/json-c/json-c)) | 0.18-r1 | MIT |
| kmod | 34.2-r1 | GPL-2.0-or-later |
| mkinitfs | 3.14.1-r0 | GPL-2.0-only |

Additional packages / Weitere Pakete:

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

## License texts in the folder `Lizenzen` / Lizenztexte im Ordner `Lizenzen`

| File | Applies to |
|---|---|
| `GPL-2.0.txt`, `GPL-3.0.txt`, `LGPL-2.1.txt`, `LGPL-3.0.txt` | all components under the GPL or LGPL |
| `AGPL-3.0.txt` | Oracle Berkeley DB (QEMU) |
| `GCC-Runtime-Library-Exception-3.1.txt` | libgcc, libstdc++, libssp |
| `openssl-Apache-2.0.txt` (Apache License 2.0) | OpenSSL, LERC, Highway |
| `MPL-2.0.txt` | ca-certificates-bundle, NSPR, NSS |
| `zlib.txt` | zlib |
| `bzip2.txt` | bzip2, libbz2 |
| `expat-MIT.txt` | Expat, libexpat |
| `libffi-MIT.txt` | libffi |
| `ncurses-X11.txt` | ncurses, libncursesw, libpanelw, ncurses-terminfo-base |
| `musl-MIT.txt` | musl, musl-utils |
| `e2fsprogs-NOTICE.txt` | e2fsprogs, e2fsprogs-libs, libcom_err |
| `util-linux-BSD-3-Clause.txt` | libuuid |
| `libeconf-MIT.txt` | libeconf |
| `mpdecimal-BSD-2-Clause.txt` | mpdecimal |
| `python-PSF-2.0.txt` | python3 |
| `dotnet-LICENSE.txt`, `dotnet-ThirdPartyNotices.txt` | .NET Runtime and Windows Desktop |
| `qemu\*.txt` | libraries bundled with QEMU (see the table above); `qemu\xz.txt` also applies to xz-libs, `qemu\zstd.txt` to zstd-libs |
