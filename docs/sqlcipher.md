# libsqlcipher.so and 16 KB pages: what to do, and a test you can repeat

Your app uses `net.zetetic:android-database-sqlcipher`, and Google Play or Android Studio says that `libsqlcipher.so` does not support 16 KB pages.

**No newer version of that package will fix it.** The last one is 4.5.4, from April 2023. We checked it: it fails. Gradle does not tell you, because the replacement has another name.

## Do this

SQLCipher's maker gives [two options](https://www.zetetic.net/blog/2025/06/26/sqlcipher-for-android-16kb-page-size-support/):

1. **Move to `net.zetetic:sqlcipher-android`.** It is free, and it supports 16 KB pages since 4.6.1. We checked 4.22.0, arm64 and x86_64: both are ready. The package and class names change, so read their [migration guide](https://www.zetetic.net/sqlcipher/sqlcipher-for-android-migration/).
2. **Pay for their Commercial Edition.** It has a version of the old package with 16 KB support.

Take one of the two. This library guards encrypted data, and the old package no longer gets security fixes. Nothing below changes that.

Not sure which library fails in your app? The [free checker](./) reads your APK or AAB in your browser. Nothing is uploaded.

## The test: one old library, before and after

We use this library as an example because it is public, its license lets you change it, and it can be asked real questions.

**Get the same file.** From Maven Central, version 4.5.0:

```
curl -O https://repo1.maven.org/maven2/net/zetetic/android-database-sqlcipher/4.5.0/android-database-sqlcipher-4.5.0.aar
sha256sum android-database-sqlcipher-4.5.0.aar
d3e79ccf6323c525286ab10900d215d2719851db487eb98e1b204644f7ffdb46
```

**Look at it.** Open the `.aar` in the [checker](./). Or run `llvm-readelf -lW` from the NDK on `jni/arm64-v8a/libsqlcipher.so`:

| Part | Starts at | Ends at | Alignment |
|---|---|---|---|
| Read only, with the code | `0x000000` | `0x331dc0` | 4 KB |
| Written, then locked (RELRO) | `0x332dc0` | `0x35a000` | 4 KB |
| Written | `0x35a718` | `0x362c80` | 4 KB |

It fails in three ways:

- the alignment is 4 KB;
- the first part ends at `0x331dc0` and the second starts at `0x332dc0`. Both are in the 16 KB page that starts at `0x330000`, and one page cannot be read-only and written;
- the locked part ends at `0x35a000`, in the middle of a 16 KB page. The rest of that page would be locked too.

**Load it.** We used an emulated ARM64 computer with 16 KB pages and the loader of Android 17, from LineageOS 24:

```
dlopen failed: "libsqlcipher.so" program alignment (4096) cannot be smaller than system page size (16384)
```

With 16 KB written in the header and nothing else changed, the answer is the same.

**Fix the layout.** We used [SoFold](https://codence-d.itch.io/sofold), our paid tool. It moved everything up by 8 KB:

| Part | Starts at | Ends at | Alignment |
|---|---|---|---|
| Read only, with the code | `0x000000` | `0x333dc0` | 16 KB |
| Written, then locked (RELRO) | `0x334dc0` | `0x35c000` | 16 KB |
| Written | `0x35c718` | `0x364c80` | 16 KB |

Now the first part ends before `0x334000`, where a page starts, and the locked part ends at `0x35c000`, where another starts. The 2,538,648 bytes of code are the same as before, byte for byte.

**Ask it something.** Loading is not working. So we opened a database in memory, put 20,000 rows in it, made an index and ran two queries:

| | 4 KB pages | 16 KB pages |
|---|---|---|
| Original | `9292/147930/39393938323434` and `15000.750000` | Does not load without the compatibility mode (below) |
| Fixed | `9292/147930/39393938323434` and `15000.750000` | `9292/147930/39393938323434` and `15000.750000` |

## In a whole app

We made a small app with the whole 4.5.0 package, Java part included. It creates an encrypted database, writes 20,000 rows, closes it, opens it again, and tries a wrong password. We ran it in Google's emulator, Android 17 with 16 KB pages, on x86_64:

| Library | What happens |
|---|---|
| Original | It works, in Android's compatibility mode. The user sees a warning: “This app isn't 16 KB compatible” |
| Original, with that mode off (`android:pageSizeCompat="disabled"`) | `UnsatisfiedLinkError`: the library does not load |
| Fixed | It works, without a warning. The data is the same after opening it again, and the wrong password is rejected |

The fixed arm64 library gave the same result in that emulator, which translates arm64 code.

## What this does not show

- They were emulators, not a phone. We did not upload anything to Play Console.
- One library is one example. [Results for 232](results.csv), and [what to try when you have no source code](no-source-code.html).

Measured on 1 January 2027.

---

Made and maintained by MetaBuff ([how](https://github.com/codence-d/android-16kb-checker#made-and-maintained-by-metabuff)). Not made by Google or by Zetetic. [Questions and problems](https://github.com/codence-d/android-16kb-checker/issues).
