## runnable programs

[Compilers and assembly](compilers.md) · [Other work](#other-work) · [Project directory](projects.md) · [Movie notes](media/README.md)

### Wegert

Move the zeros and poles of a complex function and watch its phase portrait change. [Watch the demonstration](media/wegert.mp4?raw=1) · [0.2.0 candidate source](https://github.com/isomorphismes/wegert/tree/ab10a9e163b4be1250cc369d98901c9cc48a6501).

[![Two zeros and two poles moving in a phase portrait](media/wegert.webp)](media/wegert.mp4?raw=1)

<!-- software-release:wegert:begin -->
**Wegert Android test 0.1.50** — prerelease — [Download APK](https://github.com/isomorphismes/wegert/releases/download/v0.1.50/wegert-0.1.50.apk) · [Release notes and checksum](https://github.com/isomorphismes/wegert/releases/tag/v0.1.50) · [Source](https://github.com/isomorphismes/wegert)
<!-- software-release:wegert:end -->

Elias Wegert developed this phase-portrait approach. His [*Complex Beauties* calendars](https://blogs.hrz.tu-freiberg.de/mathekalender/english/) were made with Gunter Semmler, Pamela Gorkin, and Ulrich Daepp. This is a separate Android implementation. [Wegert's book](https://doi.org/10.1007/978-3-0348-0180-5).

### Spinor

The belt trick. Compare a rotation through 2π with one through 4π. [Watch the demonstration](media/spinor-0.1.mp4?raw=1).

[![Six belts twisted after one full turn and straight again after two](media/spinor-0.1.webp)](media/spinor-0.1.mp4?raw=1)

<!-- software-release:spinor:begin -->
**Spinor 0.1** — prerelease — [MIRO A1 APK](https://github.com/isomorphismes/spinor/releases/download/v0.0.1-pre.1/spinor-miro-a1-armeabi-v7a.apk) · [MIRO C67 APK](https://github.com/isomorphismes/spinor/releases/download/v0.0.1-pre.1/spinor-miro-c67-arm64-v8a.apk) · [v0.0.1-pre.1 release notes and checksums](https://github.com/isomorphismes/spinor/releases/tag/v0.0.1-pre.1) · [Source](https://github.com/isomorphismes/spinor)
<!-- software-release:spinor:end -->

Jason Hise created the distinctive six-belt [*Belt Trick*](https://commons.wikimedia.org/wiki/File:Belt_Trick.ogv) and [*Antitwister*](https://commons.wikimedia.org/wiki/File:Antitwister.ogv) visualizations. This phone app implements that construction independently. [Full attribution](https://github.com/isomorphismes/spinor/blob/main/notes/jason-hise.md).

### Algebraic Variety Explorer

Graph the real solutions of a polynomial equation in three variables. [Watch the Jacobian example from 0.1.1](media/surfer-jacobian.mp4?raw=1).

[![The real zero set of the Jacobian example’s middle component](media/surfer-jacobian.webp)](media/surfer-jacobian.mp4?raw=1)

<!-- software-release:algebraic-variety-explorer:begin -->
[Source](https://github.com/isomorphismes/algebraic-variety-explorer-mobile)
<!-- software-release:algebraic-variety-explorer:end -->

Christian Stussak wrote the original Java `jsurf` ray tracer for [IMAGINARY's SURFER](https://www.imaginary.org/program/surfer). This project adapts his renderer for Android with touch controls and packaging. [Original source](https://github.com/IMAGINARY/jsurf) · [License and credits](https://github.com/isomorphismes/algebraic-variety-explorer-mobile/blob/surfer/NOTICE).

### Pauli

A view of the hydrogen 2pₓ orbital from a moving camera, rendered with the app’s CPU code. [Watch the demonstration](media/pauli-2px.mp4?raw=1).

[![Camera orbit around a fixed hydrogen 2pₓ state](media/pauli-2px.webp)](media/pauli-2px.mp4?raw=1)

Inspired by Dean Dauger’s [*Atom in a Box*](https://daugerresearch.com/orbitals/mac.shtml). [Source · 6733e52](https://github.com/isomorphismes/pauli/tree/6733e5277eef9ec7fd062d5f7d760e6b54f65e8f).

### Fourier Voice / Florence Nightingale

Fourier Voice displays the changing spectrum of sound from the microphone. This demonstration uses a recording of Florence Nightingale. [Watch the movie with sound](media/nightingale.mp4?raw=1).

[![Fourier Voice spectrum and phase portrait of Florence Nightingale’s voice](media/nightingale.webp)](media/nightingale.mp4?raw=1)

[Fourier Voice 0.10.0-gpu source](https://github.com/isomorphismes/Fourier-sound/tree/2b7fe71d8f2e4862a1e2b83e465cfa2760ecb600) · [1890 recording](https://commons.wikimedia.org/wiki/File:Florence_Nightingale_voice_-_1576A_2nd_Rendition.ogg)

### Accelerometer

[Watch the recorded sensor readings](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/download/accelerometer-native-v0.2.0/accelerometer-native-v0.2.0-replay.mp4). Android identifies the 0.2.0 release as 0.1.0.

[![Replay of recorded X, Y and Z acceleration in m/s²](media/accelerometer-0.2.0.gif)](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/download/accelerometer-native-v0.2.0/accelerometer-native-v0.2.0-replay.mp4)

<!-- software-release:accelerometer:begin -->
**Accelerometer native 0.2.0** — [Download APK](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/download/accelerometer-native-v0.2.0/accelerometer-native-v0.2.0.apk) · [Release notes and provenance](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/tag/accelerometer-native-v0.2.0) · [Source](https://github.com/Ashtray-Archer/utilities-android-phone-user)
<!-- software-release:accelerometer:end -->

A small native ARMv7/Thumb program, no application DEX. [Sensor code](https://github.com/Ashtray-Archer/utilities-android-phone-user/blob/main/accelerometer/android/android_accelerometer.c)

## other work

- [the programming keyboard we always needed](programmers-keyboard.md)
- [small programs](apps-should-be-smaller-than-the-totality-of-all-russian-literature.md) that run on a $60 Miro A1
- a [“pensieve” browser](semantic-operating-system.md) which saves what you *intend* to read, to disk
- rewriting [favorite command line tools](lots-of-useful-command-line-utilities-lots-of-useful-phone-utilities-all-free.md) to compile with a smaller tool chain, owned by me
- hooking those tools up to the rest of the operating system
- [crossing the GCC divide at will](compilers.md) with [ICK](https://github.com/isomorphisms/ICK) and [Idriç](https://github.com/isomorphisms/Idric)
- [FPGA grep](fpga-grep.md)

[More mathematical games](mathematics-games.md) · [Projects, notes and organizations](projects.md)
