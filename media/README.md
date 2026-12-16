# How the movies were made

[Back to the programs](../README.md#runnable-programs)

The first five movies use the programs’ rendering code offline. Playback speed is set when making the movie. The accelerometer replays readings from a phone.

## Wegert

[Two zeros and two poles](wegert.mp4?raw=1) make a circuit in four seconds. The small circles are zeros and the crosses are poles. The [0.2.0 source](https://github.com/isomorphismes/wegert/tree/ab10a9e163b4be1250cc369d98901c9cc48a6501) supplies both the path and the shader. The [earlier Android recording](https://github.com/isomorphismes/wegert/blob/ab10a9e163b4be1250cc369d98901c9cc48a6501/rendered_images/add-and-drag-two-zeros-and-two-poles.mp4?raw=1) shows how to place and drag them. The [published APK](https://github.com/isomorphismes/wegert/releases/tag/v0.1.50) is still 0.1.50.

## Spinor

Watch the belts when the cube gets back to its starting orientation. The movie holds there for a second after each turn. At 2π the belts are twisted. At 4π the original picture is restored.

Both builds report **0.1** in Android. The camera and [rotation angles](https://github.com/isomorphismes/spinor/releases/download/v0.0.1-pre.1/trajectory.tsv) are the same in these movies.

- [Movie of the downloadable build](spinor-0.1.mp4?raw=1) · [Renderer at v0.0.1-pre.1](https://github.com/isomorphismes/spinor/blob/4aff4167643c09a39f754fedc1d56cb3b0317afa/android/spinor_renderer.c)
- [Wider, shaded belts](spinor-8052dbb.mp4?raw=1) · [Later renderer](https://github.com/isomorphismes/spinor/blob/8052dbb49792603d5eb33d4b3f762d6d0ecc70ee/android/spinor_renderer.c)

[Jason Hise’s six-belt construction](https://github.com/isomorphismes/spinor/blob/8052dbb49792603d5eb33d4b3f762d6d0ecc70ee/notes/jason-hise.md)

## Algebraic Variety Explorer

[The surface in the movie](surfer-jacobian.mp4?raw=1) is the zero set of the [middle component in the examples menu](https://github.com/isomorphismes/algebraic-variety-explorer-mobile/blob/7ba0866f17b6efab84181a6d891bf21715680e87/c-lua/idric/AVEExamples.idric#L23).

$$
y + 3x(1+xy)^2z + 3xy^2(4+3xy) = 0
$$

[Version 0.1.1](https://github.com/isomorphismes/algebraic-variety-explorer-mobile/blob/7ba0866f17b6efab84181a6d891bf21715680e87/build-values.tsv) uses a C translation of Christian Stussak’s `jsurf`. The movie uses 320 views at 640 × 640. The Android program caps a finished frame at 384 × 384. [SURFER credits](https://github.com/isomorphismes/algebraic-variety-explorer-mobile/blob/7ba0866f17b6efab84181a6d891bf21715680e87/NOTICE)

## Pauli

[The camera goes around a fixed hydrogen 2pₓ state](pauli-2px.mp4?raw=1). The [CPU renderer](https://github.com/isomorphismes/pauli/blob/6733e5277eef9ec7fd062d5f7d760e6b54f65e8f/android/native/pauli_volume_image.c) samples 180 views at 384 × 384 for this movie. The Android test package omits a version name, so the profile identifies the source revision.

## Fourier Voice

[Florence Nightingale, 30 July 1890](nightingale.mp4?raw=1) uses the complete [second rendition](https://commons.wikimedia.org/wiki/File:Florence_Nightingale_voice_-_1576A_2nd_Rendition.ogg). The six-second preview is silent. The movie includes the sound.

[Fourier Voice 0.10.0-gpu](https://github.com/isomorphismes/Fourier-sound/blob/2b7fe71d8f2e4862a1e2b83e465cfa2760ecb600/render/android/gpu_voice_pipeline.c) uses the first 23 positive frequencies of the transform to colour the picture. At 48 kHz those run from about 47 to 1,078 Hz. The 60 fps movie takes a 1,024-sample window every 800 samples, so successive windows overlap. The [Android program](https://github.com/isomorphismes/Fourier-sound/blob/2b7fe71d8f2e4862a1e2b83e465cfa2760ecb600/android/gpu_voice_main.c#L25) waits at least 33 milliseconds between draws.

## Accelerometer

The [original replay](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/download/accelerometer-native-v0.2.0/accelerometer-native-v0.2.0-replay.mp4) reconstructs the three readings from recorded samples. The preview uses every second frame of that 50 fps movie. The [release notes](https://github.com/Ashtray-Archer/utilities-android-phone-user/releases/tag/accelerometer-native-v0.2.0) describe a stationary reading below the expected magnitude of gravity.
