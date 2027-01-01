# Unity and 16 KB pages: which .so files fail, and what to do with each

Your Unity app has several `.so` files that you never wrote. Google says that from 1 February 2027 you will not be able to release app updates that do not support 16 KB memory pages, if the app targets Android 15 or higher ([Google's guide](https://developer.android.com/guide/practices/page-sizes)).

**First, see which ones fail.** The [free checker](./) reads your APK or AAB in your browser and gives the reason for each file. Nothing is uploaded. Then look for the file here.

## The files that Unity makes

`libunity.so`, `libil2cpp.so`, `libmain.so` and `lib_burst_generated.so`.

**Update Unity and build again.** Do not patch these. Unity's manual gives the first version of each line that is ready:

| Your Unity | Ready from | What to install |
|---|---|---|
| 2021.3 | [2021.3.48f1](https://docs.unity3d.com/2021.3/Documentation/Manual/android-requirements-and-compatibility.html) | That version needs a Unity Enterprise or Industry license. Without one, move to 2022.3 or Unity 6 |
| 2022.3 | [2022.3.56f1](https://docs.unity3d.com/2022.3/Documentation/Manual/android-requirements-and-compatibility.html) | 2022.3.62f3, the last one for every license |
| 6000.0 | [6000.0.38f1](https://docs.unity3d.com/6000.0/Documentation/Manual/android-requirements-and-compatibility.html) | The latest 6000.0 |

**Two traps.** In 2021.3, the last version for every license is 2021.3.45f2, and it is older than the first one that is ready. And Unity marks the three versions in the middle column with a [security alert](https://unity.com/security/sept-2025-01), so do not stop there.

For Unity 6, the manual also asks you to update packages with native libraries, such as Burst.

We checked it with two releases of one open source game, [Daggerfall Unity for Android](https://github.com/Vwing/daggerfall-unity-android/releases):

| Release | Made with | Load with 16 KB pages |
|---|---|---|
| 1.1.1.3 | Unity 2022.3.30f1 | 0 of 4 |
| 1.1.1.9 | Unity 2022.3.62f3 | 4 of 4 |

## The files that your plugins bring

A newer Unity does not change these. Each plugin has to be updated on its own.

[Open Brush](https://github.com/icosa-foundation/open-brush/releases) 2.35.0 for phones is made with Unity 6000.6.0f1. Of its 25 arm64 libraries, 24 load with 16 KB pages. The other one comes from a plugin: `libopus_egpv.so`, from Photon Voice.

### libopus_egpv.so (Photon Voice)

**Update Photon Voice to 2.64 or later.** Its change log for 2.64, from September 2026, lists this fix. It asks for Unity 2021.3.45f2 or later. We checked 2.64 and 2.65: both are ready.

Updating to a version a little newer than yours may change nothing. We looked at 29 versions in public projects, from 2.19.1 (August 2020) to 2.63 (February 2026). All have the same arm64 file, byte for byte, and it fails.

This one is easy to miss, because its alignment is right: 64 KB. What fails is RELRO, the memory that Android locks after loading. It ends at `0x6b000`, in the middle of a 16 KB page, so the rest of that page would be locked too. A check that looks only at the alignment says that this file is ready. Unity's manual says that the editor warns about plugins aligned to 4 KB. This one is not, so do not count on that warning. We have not tested the editor.

### Another plugin

1. Look for a newer version, and check it before you build.
2. Ask its maker, or remove it if you no longer need it.
3. If there is no newer version and no source code, read [what works without the source code](no-source-code.md).

If every library is ready and Google Play still complains, the problem can be the packaging. The checker looks at that too, in an APK.

## How we tested

We took 39 arm64 libraries from the two releases of Daggerfall Unity, from Open Brush and from four versions of Photon Voice, and loaded each one on an emulated ARM64 computer with the loader of Android 17, from LineageOS 24.

| | Libraries that load, of 39 |
|---|---|
| With 4 KB pages | 39 |
| With 16 KB pages | 32 |
| With 16 KB pages, after [SoFold](https://codence-d.itch.io/sofold) fixed the 7 that failed | 39 |

The checker said the same as the computer for all 39. [The whole list](unity.csv), with the SHA-256 of each file.

**One whole game.** We put the fixed libraries in Daggerfall Unity 1.1.1.3, made with Unity 2022.3.30f1, and opened it in Google's emulator: Android 17, 16 KB pages. It started without a warning and reached its first screen, which asks for the data of the original game. With its own libraries, Android showed the warning “This app isn't 16 KB compatible”, and the game did not start. That emulator translates arm64 code. On a phone, Android's [compatibility mode](https://developer.android.com/about/versions/16/behavior-changes-all) may let the old one start, after the warning.

**What this does not show.** We did not play the games, use a real phone or upload anything to Google Play. A library that loads can still have code that assumes pages of 4 KB. Test your app on a 16 KB device or emulator. The Photon Voice files come from public projects on GitHub, and the version is the one in the change log next to each file. Measured on 1 January 2027.

SoFold is our paid tool, $19 once, for old libraries that nobody will update. For the files on this page you do not need it: Unity and Photon have already fixed them.

---

Made and maintained by MetaBuff ([how](https://github.com/codence-d/android-16kb-checker#made-and-maintained-by-metabuff)). Not made by Google, Unity or Photon. [Questions and problems](https://github.com/codence-d/android-16kb-checker/issues).
