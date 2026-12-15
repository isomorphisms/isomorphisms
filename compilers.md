# Crossing the GCC divide at will

Say I’ve gone to the trouble of calculating a table of colours for [Wegert](README.md#wegert). Why should your telephone have to do it again every time you start the program?

I could put the table in a file and ship it with the program. I could put it in the read-only data in a native library. If I’m writing the DEX file myself, what would it cost to put it there?

I’d like to try the same thing with a trie for matching URLs. How much of the trie does Android have to read before I can look up *one* URL? Does ART end up constructing the whole thing in memory anyway?

## Where do I get to make that decision?

With [ICK](https://github.com/isomorphisms/ICK) I get to go into GCC and change it. With [Idriç](https://github.com/isomorphisms/Idric) I can try going around it altogether, e.g. by [writing DEX directly](https://github.com/isomorphisms/android-NDK/tree/main/dex).

I’d like to follow the table all the way from the program I wrote to the instructions the phone executes. Where did the compiler decide how to represent it? Can I change my mind there? Then I can time the first lookup, count the bytes in the APK and see how much memory the program actually uses.

## How much English would it take to say what one instruction does?

Which register? Which address? What was there before? What’s there afterwards? Which instruction do you do next?

[English Major C](https://github.com/isomorphisms/English-major-C) is an experiment in answering these questions in complete sentences, precisely enough to compile them. So far the English-to-ARM Thumb compiler covers a small subset.

[Other projects](projects.md)
