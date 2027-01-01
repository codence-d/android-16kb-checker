# Your .so is not ready for 16 KB pages, and you have no source code

Google says that from 1 February 2027 you will not be able to release app updates that do not support 16 KB memory pages, if the app targets Android 15 or higher ([Google's guide](https://developer.android.com/guide/practices/page-sizes)). The usual advice is to compile the library again. This page is for when you cannot.

**First, find out which library it is.** The [free checker](./) reads your APK, AAB, AAR or `.so` in your browser and gives the reason for each. Nothing is uploaded.

## Try these first. They are free

1. **Update the library.** Many makers published a 16 KB version in 2025. Look in the release notes, and check the new version before you build: the newest one is not always ready. The fixed version can also have another name: [SQLCipher](sqlcipher.md) does. If your app is made with Unity, see [which update fixes each file](unity.md).
2. **Find out who brings it.** Often the library comes from another dependency. `./gradlew app:dependencies` shows the tree. Updating that one may be enough.
3. **Remove it,** if your app no longer needs it.
4. **Is it open source?** Compile it yourself with NDK r28 or newer, which uses 16 KB by default. With an older NDK, add `-Wl,-z,max-page-size=16384`.
5. **Is only the packaging wrong?** If the libraries are ready and the APK still fails, use Android Gradle plugin 8.5.1 or newer, or run `zipalign -P 16`.
6. **Write to its maker.** If they have a fixed version, it is better than any patch.

## Why changing the alignment value is not enough

Several free scripts write 16 KB in the header of the library (`p_align`) and change nothing else. We did the same with 132 arm64 libraries and loaded them with the loader of Android 17, on an emulated ARM64 computer with 16 KB pages.

| | Libraries that load, of 132 |
|---|---|
| As they were | 9 |
| With only the header changed | 9 |
| Fixed with [SoFold](https://codence-d.itch.io/sofold) | 129 |

The other 3 fail in our test setup before the fix too, even with 4 KB pages. Two more libraries were ready from the start, but each needs another one of its package that was not.

The reason is in the layout. A library has memory that is only read, and memory that is written. Android gives rights to whole pages, so the two cannot share one.

![Around the border of libsqlcipher.so 4.5.0: with 16 KB pages, one page holds both kinds of memory. After the fix, none does.](img/border.png)

Android 17's loader does not trust the number in the header. It works out the real alignment from the addresses, and says `program alignment (4096) cannot be smaller than system page size (16384)`.

## The failure that an alignment check does not see

Of 232 libraries, 46 have the right alignment and still fail. After loading a library, Android locks a part of its memory, called RELRO. If that part ends in the middle of a 16 KB page, the rest of the page is locked too, and the library still has to write there. Google's guide explains how to check it. `check_elf_alignment.sh` looks at the alignment only. Our checker looks at both.

## The numbers

We took 232 arm64 and x86_64 libraries from 68 packages on Maven Central and Google's repository, most of them from before the rule. **These are old versions. Many have a newer one that is ready.**

| | Libraries |
|---|---|
| Ready as they were | 11 |
| Fail | 221 |
| · of them, read-only and written memory share a 16 KB page | 127 |
| · of them, right alignment, but RELRO fails | 46 |

[The whole list](results.csv), with the package, the version and the reason. You can repeat it with the checker, or follow [one library, before and after](sqlcipher.md). Measured on 1 January 2027.

## When you have tried all that

[SoFold](https://codence-d.itch.io/sofold) is our paid tool, $19 once. It moves the whole library by a few KB until the border falls on a page, and updates its lists of addresses. The instructions are not changed. It fixed 220 of the 221 above. The other one is already broken, and current Android does not load it. The checker tells you, before you pay, if SoFold can fix yours.

What it cannot do: fix code that assumes pages of 4 KB, or open packed and protected libraries. We have not tested it on a real phone, in a whole app or in Play Console. Change a library only if its license lets you.

---

Made and maintained by MetaBuff ([how](https://github.com/codence-d/android-16kb-checker#made-and-maintained-by-metabuff)). Not made by Google. [Questions and problems](https://github.com/codence-d/android-16kb-checker/issues).
