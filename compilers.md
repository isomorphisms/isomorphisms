# Crossing the GCC divide at will

[ICK](https://github.com/isomorphisms/ICK) is derived from GCC. With [Idriç](https://github.com/isomorphisms/Idric) I can also try [writing DEX directly](https://github.com/isomorphisms/android-NDK/tree/main/dex) for Android.

I want to know where in the compiler a particular decision gets made, so I can change it.

## Colour tables and tries

Suppose the colours for a phase portrait are tabulated at compile time. Where should the table go? In the DEX file, in the read-only data of a native library, or in a separate file?

For a large trie of URLs the distinction between storing the data and using it gets more interesting. How much of the trie has to be read, copied or reconstructed to look up a single URL?

I’d like to compare the size of the APK, the time to the first lookup and the memory in use after that lookup on the same phone.

## English Major C

Can you specify a machine instruction in a complete English sentence, precisely enough to assemble it?

[English Major C](https://github.com/isomorphisms/English-major-C) describes changes to registers, memory and the execution index. The first compiler handles a small subset of ARM Thumb instructions.

[Project directory](projects.md)
