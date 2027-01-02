# Android 16 KB checker

**Which native libraries in your Android app do not work with 16 KB memory pages, and why?** Free, one page, nothing to install, nothing uploaded.

Google says that from 1 February 2027 you cannot release app updates without 16 KB support, if the app targets Android 15 or higher ([Google's guide](https://developer.android.com/guide/practices/page-sizes)). Your own code is a rebuild away. The closed `.so` files inside old SDKs are not.

**[Open the checker](https://codence-d.github.io/android-16kb-checker/)** and choose an APK, AAB, AAR or `.so`.

![The checker's list for an app with old libraries](docs/img/check.png)

It looks at:

- the alignment of each loaded part, in the header and in the real layout;
- read-only and writable memory that share a 16 KB page;
- RELRO, the memory that Android locks after loading. In our sample, 46 of 232 libraries have the right alignment and fail only here;
- in an APK, uncompressed libraries that do not start on a 16 KB boundary.

It also warns when a library changes memory pages and never asks the phone how big they are.

**Changing only the header does not help.** Some scripts write 16 KB in `p_align` and nothing else. We did that to 132 old arm64 libraries: with the Android 17 loader on an emulated 16 KB machine, 9 loaded before and the same 9 after. [How we tested it](https://codence-d.github.io/android-16kb-checker/no-source-code.html).

Android 16 and later can still start an app with old libraries on a phone with 16 KB pages. It uses a [compatibility mode](https://developer.android.com/about/versions/16/behavior-changes-all), and the user sees a warning: “This app isn't 16 KB compatible”. The rule for updates on Google Play is a separate thing.

It reads the file. It does not run your app, so a library that passes can still have code that assumes 4 KB. Test on a 16 KB device or emulator.

**[No source code? What works, and what does not](https://codence-d.github.io/android-16kb-checker/no-source-code.html)**: free fixes first, then the results with [232 real libraries](docs/results.csv).

**[Which libraries are ready?](https://codence-d.github.io/android-16kb-checker/libraries.html)** 66 packages by `.so` file: old and newest version, [measured](docs/newest.csv), and what to do with the 13 that an update does not fix.

**[Made with Unity?](https://codence-d.github.io/android-16kb-checker/unity.html)** Which update fixes `libunity.so`, `libil2cpp.so` and `libopus_egpv.so`, measured on [39 libraries](docs/unity.csv).

The picture shows our paid tool, [SoFold](https://codence-d.itch.io/sofold), which has the same list and also fixes the libraries. The checker tells you, before you pay, if SoFold can fix yours.

The checker is `docs/index.html`, one file without dependencies, under the MIT license.

## Made and maintained by MetaBuff

MetaBuff develops, tests and maintains this checker, and answers for what this page says. The code, the tests and the texts were written with AI tools. The checker itself uses no AI: it reads the file and compares numbers, in your browser. Not made by Google.
