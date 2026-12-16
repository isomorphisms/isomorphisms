My repos include both deeper-level experiments rethinking overall system architecture (in particular crossing the GCC divide at will), and fun little runnable games, usually made to illustrate and share mathematical experiences which used to be hidden to all but PhD students.

## Lower-level ideas

**Crossing compiler boundaries.** [ICK](https://github.com/isomorphisms/ICK) is a GCC-derived C compiler; [Idriç](https://github.com/isomorphisms/Idric) experiments with other routes, including [direct DEX output](https://github.com/isomorphisms/android-NDK/tree/android-NDK/dex) for Android ART. I want to know exactly *where* a compiler decides how to lower a program, how to inspect that decision, and how to change it.

**Readable machine operations.** [English Major C](https://github.com/isomorphisms/English-major-C) describes individual machine instructions in precise, complete English sentences: registers, memory, branches, the execution index, and what each operation changes. The aim is inspectability by natural-language readers, human or digital, not another opaque layer. Its first English-to-ARM Thumb compiler is a deliberately small experiment, not a complete machine-language implementation.

**DEX micro-optimizations.** I'm exploring where reusable immutable data belongs: perhaps directly in DEX, perhaps in native read-only storage or separate assets. Colour tables, tries for text or URL matching, and other shared structures offer small experiments in avoiding repeated parsing or construction. The important questions are what ART actually does, where the choice is made, and whether measurement shows any speed or memory benefit.

## runnable programs

### Spinor

<!-- software-release:spinor:begin -->
**Spinor 0.0.1-pre.1** — prerelease — [MIRO A1 APK](https://github.com/isomorphismes/spinor/releases/download/v0.0.1-pre.1/spinor-miro-a1-armeabi-v7a.apk) · [MIRO C67 APK](https://github.com/isomorphismes/spinor/releases/download/v0.0.1-pre.1/spinor-miro-c67-arm64-v8a.apk) · [Release notes and checksums](https://github.com/isomorphismes/spinor/releases/tag/v0.0.1-pre.1) · [Source](https://github.com/isomorphismes/spinor)
<!-- software-release:spinor:end -->

**Newer test APKs:** [A1 and C67 builds, October 14](https://github.com/isomorphismes/spinor/actions/runs/38498203548).

Turn through 2π, then 4π. [Watch the demonstration](https://github.com/isomorphismes/spinor/releases/download/v0.0.1-pre.1/spinor-4pi-demo.mp4).

[![Spinor 0 → 2π → 4π animation](https://github.com/isomorphismes/spinor/releases/download/v0.0.1-pre.1/spinor-4pi-demo-preview.gif)](https://github.com/isomorphismes/spinor/releases/download/v0.0.1-pre.1/spinor-4pi-demo.mp4)

**Credit:** Jason Hise created the distinctive six-belt [*Belt Trick*](https://commons.wikimedia.org/wiki/File:Belt_Trick.ogv) and [*Antitwister*](https://commons.wikimedia.org/wiki/File:Antitwister.ogv) visualizations. This phone app implements that construction independently. [Full attribution](https://github.com/isomorphismes/spinor/blob/spinor/notes/jason-hise.md).

### Wegert

<!-- software-release:wegert:begin -->
**Wegert Android test 0.1.50** — prerelease — [Download APK](https://github.com/isomorphismes/wegert/releases/download/v0.1.50/wegert-0.1.50.apk) · [Release notes and checksum](https://github.com/isomorphismes/wegert/releases/tag/v0.1.50) · [Source](https://github.com/isomorphismes/wegert)
<!-- software-release:wegert:end -->

**Newer test APK:** [October 20 build](https://github.com/isomorphismes/wegert/actions/runs/39354940971).

Add, move, and cancel zeros and poles; watch the complex-function portrait change. [Watch the demonstration](https://github.com/isomorphismes/wegert/blob/wegert/rendered_images/add-and-drag-two-zeros-and-two-poles.mp4?raw=1).

[![Wegert demo](https://raw.githubusercontent.com/isomorphismes/wegert/wegert/rendered_images/add-and-drag-two-zeros-and-two-poles-preview.gif)](https://github.com/isomorphismes/wegert/blob/wegert/rendered_images/add-and-drag-two-zeros-and-two-poles.mp4?raw=1)

**Credit:** Elias Wegert developed this phase-portrait approach. His [*Complex Beauties* calendars](https://blogs.hrz.tu-freiberg.de/mathekalender/english/) were made with Gunter Semmler, Pamela Gorkin, and Ulrich Daepp. This is a separate Android implementation. [Wegert's book](https://doi.org/10.1007/978-3-0348-0180-5).

### Algebraic Variety Explorer

<!-- software-release:algebraic-variety-explorer:begin -->
[Source](https://github.com/isomorphismes/algebraic-variety-explorer-mobile)
<!-- software-release:algebraic-variety-explorer:end -->

**Test APK:** [Signed October 21 build](https://github.com/isomorphismes/algebraic-variety-explorer-mobile/actions/runs/39601857637) (GitHub Actions artifact).

Graph real zero sets in three variables. [Watch the demonstration](media/algebraic-variety-explorer-demo.mp4).

[![Algebraic Variety Explorer demo](media/algebraic-variety-explorer-demo-preview.gif)](media/algebraic-variety-explorer-demo.mp4)

**Credit:** Christian Stussak wrote the original Java `jsurf` ray tracer for [IMAGINARY's SURFER](https://www.imaginary.org/program/surfer). This project adapts his renderer for Android with touch controls and packaging. [Original source](https://github.com/IMAGINARY/jsurf) · [License and credits](https://github.com/isomorphismes/algebraic-variety-explorer-mobile/blob/surfer/NOTICE).

### Accelerometer

<!-- software-release:accelerometer:begin -->
**Accelerometer native 0.2.0** — [Download APK](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/download/accelerometer-native-v0.2.0/accelerometer-native-v0.2.0.apk) · [Release notes and provenance](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/tag/accelerometer-native-v0.2.0) · [Source](https://github.com/Ashtray-Archer/utilities-android-phone-user)
<!-- software-release:accelerometer:end -->

**Newer test APKs:** [October 9 build](https://github.com/Ashtray-Archer/utilities-android-phone-user/actions/runs/37901235915).

A small native ARMv7/Thumb phone sensor app, without application DEX. [Sensor code](https://github.com/Ashtray-Archer/utilities-android-phone-user/blob/utilities-android-phone-user/accelerometer/android/android_accelerometer.c) · [Watch the replay](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/download/accelerometer-native-v0.2.0/accelerometer-native-v0.2.0-replay.mp4).

[![Accelerometer sensor-data replay](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/download/accelerometer-native-v0.2.0/accelerometer-native-v0.2.0-replay.gif)](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/download/accelerometer-native-v0.2.0/accelerometer-native-v0.2.0-replay.mp4)

### Pauli

**Earlier test APK:** [October 9 build](https://github.com/isomorphismes/pauli/actions/runs/37887818537). [Source](https://github.com/isomorphismes/pauli).

A camera moving around a hydrogen 2pₓ orbital, rendered with this project's native CPU code. Inspired by Dean Dauger's [*Atom in a Box*](https://daugerresearch.com/orbitals/mac.shtml). [Watch the demonstration](https://github.com/isomorphismes/pauli/blob/pauli/media/pauli-2px-turntable.mp4?raw=1).

[![Pauli 2pₓ orbital camera turntable](https://raw.githubusercontent.com/isomorphismes/pauli/pauli/media/pauli-2px-turntable-preview.gif)](https://github.com/isomorphismes/pauli/blob/pauli/media/pauli-2px-turntable.mp4?raw=1)

### Fourier Voice / Florence Nightingale

**Test APKs:** [October 14 main-branch builds](https://github.com/isomorphismes/Fourier-sound/actions/runs/38494169306) (GitHub Actions artifacts). [Source](https://github.com/isomorphismes/Fourier-sound).

A microphone → Fourier mathematics → picture experiment. This movie uses an offline recording of Florence Nightingale, rather than a live microphone. The Android program currently uses AAudio and libc; direct hardware access remains experimental. [Watch the movie](https://raw.githubusercontent.com/isomorphismes/Fourier-sound/refs/heads/experiments/nightingale-fourier-movie/media/florence-nightingale-fourier-voice.mp4).

[![Florence Nightingale Fourier Voice animated preview](https://raw.githubusercontent.com/isomorphismes/Fourier-sound/refs/heads/experiments/nightingale-fourier-movie/media/florence-nightingale-fourier-voice-preview.gif)](https://raw.githubusercontent.com/isomorphismes/Fourier-sound/refs/heads/experiments/nightingale-fourier-movie/media/florence-nightingale-fourier-voice.mp4)

GitHub Actions links lead to temporary test APKs under **Artifacts**; downloading them may require signing in. The release APK links above are permanent, but some are older than the source.

## Organizations

This workspace is *lightly organized*, not stringently tidy. These organizations keep things in at least some boxes:

- [Ashtray & Archer](https://github.com/Ashtray-Archer) — command-line utilities.
- [House of Government](https://github.com/house-of-government) — data and forms.
- [Isomorphismes](https://github.com/isomorphismes) — mathematical *interactions*, like the moving pictures in Harry Potter. I want every video demo to be playable and every playable demo to have a passive video. Most of the time people just watch; sometimes they want to take control. And when the controls are unfamiliar, a demonstration helps.
- [Fuego Ironworks](https://github.com/fuego-ironworks) — an LLM training gym.
- [Dilapidated Shed](https://github.com/dilapidated-shed) — projects being worked on.
- [IB Pensieve](https://github.com/ib-pensieve) — a web browser of my own design ([IB source](https://github.com/isomorphisms/ib)).

## Projects

**Mathematics:** [Games](mathematics-games.md) · [Coefficient Root Dance](https://github.com/isomorphismes/coefficient-root-dance) · [Coxeter](https://github.com/isomorphismes/coxeter) · [Indra's Pearls](https://github.com/isomorphismes/indras-pearls) · [Subpixel curves](https://github.com/isomorphisms/rough.framebuffer)

**Topology:** [VanKoughnett](https://github.com/isomorphisms/VanKoughnett) · [Goodwillie](https://github.com/isomorphisms/goodwillie) · [Morava](https://github.com/isomorphisms/morava) · [Snaith](https://github.com/isomorphisms/snaith) · [Mapping classes](https://github.com/isomorphisms/mapping-class) · [Kirby calculus](https://github.com/isomorphisms/kirby-calculus) · [Montesinos](https://github.com/isomorphisms/montesinos)

**Languages:** [Icky C](icky-c.md) · [Idriç](https://github.com/isomorphisms/Idric) · [i-thon](https://github.com/dilapidated-shed/ithon) · [IR](https://github.com/isomorphisms/ir) · [Math keyboard](https://github.com/Ashtray-Archer/utilities-android-phone-user/tree/utilities-android-phone-user/math-keyboard-sample)

**Systems:** [IB](https://github.com/isomorphisms/ib) · [Search design](semantic-operating-system.md) · [Grease](https://github.com/dilapidated-shed/grease) · [Android NDK](https://github.com/isomorphisms/android-NDK) · [Cat Food](https://github.com/isomorphisms/catfood) · [FPGA grep](fpga-grep.md) · [Password dots](where-password-dots-live.md)

**AI-built code:** [ai-ci](https://github.com/isomorphisms/ai-ci) · [Cockswain](https://github.com/isomorphisms/coxswain) · [Kitchen](https://github.com/isomorphisms/kitchen) · [mbox](https://github.com/isomorphisms/mbox) · [What I check](reliable-vibe-coding.md)

**Math and error:** [Walnut & Burgundy](applying-highbrow-math.md) · [Fulton](https://github.com/walnut-burgundy/fulton) · [Tymoczko](https://github.com/walnut-burgundy/tymoczko) · [Statistics](statistics-econometrics-and-error-propagation.md) · [Intervals](https://github.com/dilapidated-shed/intervals.idr) · [Precision notes](low-precision-and-honest-error.md)

**Notes:** [Chatbot as build system](chatbot-as-build-system.md) · [Small apps](apps-should-be-smaller-than-the-totality-of-all-russian-literature.md) · [Space age](space-age.md)
