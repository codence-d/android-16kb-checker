# Which Android libraries support 16 KB pages? 147 `.so` files, old and newest version

Your app, Android Studio or Play Console names a `.so` file, and you want to know if a version exists that works with 16 KB memory pages. We took 66 well-known packages and measured the newest stable version of each on 2 January 2027.

- **In 53, the newest version is ready.** They are in [the second table](#update-to-a-version-that-is-ready).
- **In the other 13 it is not,** at least under the same name. They come first, with the way out we found for each.

Press Ctrl+F (Cmd+F on a Mac) and type the name of your file. Not in the list? The [free checker](./) reads your APK, AAB, AAR or `.so` in your browser and gives the reason. Nothing is uploaded.

## Updating does not fix these

"Newest" is the last stable version with this name on Maven Central or Google's repository. "Ready" means that the file passes the check. It does not mean that we tried it in an app: read its changes before you move.

| File | Package | Newest, and its date | What you can do |
|---|---|---|---|
| `libmodpdfium.so`, `libmodft2.so`, `libmodpng.so`, `libjniPdfium.so`, `libc++_shared.so` | `com.github.barteksc:pdfium-android`. The published versions of [AndroidPdfViewer](https://github.com/DImuthuUpe/AndroidPdfViewer) bring it in | 1.9.0, June 2018: fails | [`io.github.oothp:pdfium-android`](https://github.com/oothp/PdfiumAndroid) 1.9.4 is ready and keeps the same file names. AndroidPdfViewer took that library in its code in September 2025, but we found no release of its own with the change; the same author publishes `io.github.oothp:android-pdf-viewer`. [`io.legere:pdfiumandroid`](https://github.com/johngray1965/PdfiumAndroidKt) 2.0.3 is ready too, and you call it in another way. `com.github.mhiew:pdfium-android` 1.9.2 fails too |
| `libsqlcipher.so` | `net.zetetic:android-database-sqlcipher` | 4.5.4, April 2023: fails | Move to `net.zetetic:sqlcipher-android`; 4.22.0 is ready. [Step by step](sqlcipher.md) |
| `libopencv_java4.so` | `com.quickbirdstudios:opencv` | 4.5.3, August 2021: fails | The official package, `org.opencv:opencv`: 4.14.0 and 5.1.0 are ready |
| `libpytorch_jni_lite.so`, `libfbjni.so` | `org.pytorch:pytorch_android_lite` | 2.1.0, October 2023: fails. `pytorch_android` 2.1.0 fails too | PyTorch's own replacement is [ExecuTorch](https://docs.pytorch.org/executorch/stable/using-executorch-android.html); `org.pytorch:executorch-android` 1.7.0 is ready. The model and the code change |
| `libtensorflow_inference.so` | `org.tensorflow:tensorflow-android` | 1.13.1, February 2019: fails | [LiteRT](https://ai.google.dev/edge/litert), the new name of TensorFlow Lite; `com.google.ai.edge.litert:litert` 2.5.0 is ready. The model has to be converted |
| `libtensorflowlite_jni.so` | `org.tensorflow:tensorflow-lite` | 2.17.0 only points to LiteRT 1.0.1: arm64 is ready, x86_64 fails | `com.google.ai.edge.litert:litert` 2.5.0: both are ready |
| `libtensorflowlite_gpu_jni.so` | `org.tensorflow:tensorflow-lite-gpu` | The same: LiteRT 1.0.1, arm64 ready, x86_64 fails | `com.google.ai.edge.litert:litert-gpu` 2.5.0: both are ready |
| `libface_detector_v2_jni.so` | `com.google.android.gms:play-services-vision-face-contour-internal` | 16.1.0, December 2020: fails | Google's [ML Kit face detection](https://developers.google.com/ml-kit/vision/face-detection/android): `com.google.mlkit:face-detection` 16.1.7 is ready |
| `libAMapSDK_MAP_v10_0_600.so`, `libAMapSDK_MAP_v6_5_0.so` | `com.amap.api:3dmap` | 10.0.600, March 2024: fails | `com.amap.api:3dmap-location-search`: its newest version, with map 11.3.300, is ready |
| `libmapbox-gl.so` | `com.mapbox.mapboxsdk:mapbox-android-sdk` | 9.2.1, May 2020: arm64 is ready, x86_64 fails | [MapLibre](https://github.com/maplibre/maplibre-native), which began as a copy of it: `org.maplibre.gl:android-sdk` 13.9.0 is ready. Mapbox publishes its newer versions in its own repository, and we did not measure them |
| `libBugly.so` | `com.tencent.bugly:nativecrashreport` | 3.9.2, July 2021: fails | We found no ready version on Maven Central: `crashreport` 4.1.9.7 fails, and in `bugly-pro` 4.4.8.5 only 2 of 10 files are ready. Ask Tencent |
| `libxcrash.so`, `libxcrash_dumper.so` | `com.iqiyi.xcrash:xcrash-android-lib` | 3.1.0, January 2022: fails | The code is [public](https://github.com/iqiyi/xCrash): compile it with NDK r28 or newer |
| `libtangram.so`, `libc++_shared.so` | `com.mapzen.tangram:tangram` | 0.17.1, January 2022: fails | The code is [public](https://github.com/tangrams/tangram-es): compile it with NDK r28 or newer |

## Update to a version that is ready

In all of these, every arm64 and x86_64 file of the newest version is ready. An earlier version may be enough: we measured one old version and the newest one, and nothing in between.

| File | Package | Old version | Newest, ready |
|---|---|---|---|
| `libandroidx.graphics.path.so` | `androidx.graphics:graphics-path` | 1.0.0-alpha01: fails | **1.1.0** |
| `libc++_shared.so`, `libjnirivebridge.so`, `librive-android.so` | `app.rive:rive-android` | 4.0.0: fails | **11.17.2** |
| `libjcore336.so`, `libjutils.so` | `cn.jiguang.sdk:jcore` | 3.3.6: fails | **5.6.0** |
| `lib_Rong_ffmpeg.so`, `libavcodec.so`, `libavfilter.so`, `libavformat.so`, `libavutil.so`, `libRongRTCLib.so`, `libRongRTCSupport.so`, `libswresample.so`, `libswscale.so` | `cn.rongcloud.sdk:rtc_lib` | 5.2.2.6: some fail | **5.50.0** |
| `libvosk.so` | `com.alphacephei:vosk-android` | 0.3.38: fails | **0.3.75** |
| `libgdx-box2d.so` | `com.badlogicgames.gdx:gdx-box2d-platform` | 1.9.11: fails | **1.14.2** |
| `libgdx-freetype.so` | `com.badlogicgames.gdx:gdx-freetype-platform` | 1.9.11: fails | **1.14.2** |
| `libgdx.so` | `com.badlogicgames.gdx:gdx-platform` | 1.11.0: fails; 1.9.11: fails | **1.14.2** |
| `liblocSDK8b.so` | `com.baidu.lbsyun:BaiduMapSDK_Location` | 9.4.8: fails | **9.7.0** |
| `libBaiduMapSDK_map_v7_5_8.so`, `libBaiduMapSDK_map_v9_0_0.so` | `com.baidu.lbsyun:BaiduMapSDK_Map` | 7.5.8.2.1: fails | **9.0.4** |
| `libbugsnag-ndk.so` | `com.bugsnag:bugsnag-plugin-android-ndk` | 5.9.0: some fail | **6.29.0** |
| `libthemis_jni.so` | `com.cossacklabs.com:themis` | 0.14.0: some fail | **0.15.5** |
| `libLiteCoreJNI.so` | `com.couchbase.lite:couchbase-lite-android` | 2.8.1: fails | **4.1.3** |
| `libdatadog-native-lib.so`, `libdatadog-ndk.so` | `com.datadoghq:dd-sdk-android-ndk` | 1.19.1: fails | **3.18.0** |
| `libc++_shared.so`, `libfbjni.so` | `com.facebook.fbjni:fbjni` | 0.2.2: fails | **0.8.1** |
| `libimagepipeline.so` | `com.facebook.fresco:imagepipeline-native` | 2.5.0: fails | **3.10.0** |
| `libnative-filters.so` | `com.facebook.fresco:nativeimagefilters` | 2.5.0: fails | **3.10.0** |
| `libnative-imagetranscoder.so` | `com.facebook.fresco:nativeimagetranscoder` | 2.5.0: fails | **3.10.0** |
| `libhermes.so`, `libhermesvm.so` | `com.facebook.react:hermes-android` | 0.71.0: fails | **0.82.1** |
| `libzstd-jni-1.6.0-3.so`, `libzstd-jni.so` | `com.github.luben:zstd-jni` | 1.3.8-4: some fail | **1.6.0-3** |
| `libarcore_sdk_c.so`, `libarcore_sdk_jni.so` | `com.google.ar:core` | 1.20.0: fails | **1.58.0** |
| `libcrashlytics-common.so`, `libcrashlytics-handler.so`, `libcrashlytics-trampoline.so`, `libcrashlytics.so` | `com.google.firebase:firebase-crashlytics-ndk` | 17.3.0: fails | **21.1.1** |
| `libbarhopper_v2.so`, `libbarhopper_v3.so` | `com.google.mlkit:barcode-scanning` | 16.1.1: fails | **17.3.0** |
| `liboboe.so` | `com.google.oboe:oboe` | 1.5.0: fails | **1.11.2** |
| `libsodium.so` | `com.goterl:lazysodium-android` | 5.0.2: fails | **5.2.0** |
| `libibg-ndk-crash-lib.so` | `com.instabug.library:instabug-ndk-crash` | 11.4.1: fails | **16.0.2** |
| `libMicrosoft.CognitiveServices.Speech.core.so`, `libMicrosoft.CognitiveServices.Speech.extension.audio.sys.so`, `libMicrosoft.CognitiveServices.Speech.extension.codec.so`, `libMicrosoft.CognitiveServices.Speech.extension.kws.ort.so`, `libMicrosoft.CognitiveServices.Speech.extension.kws.so`, `libMicrosoft.CognitiveServices.Speech.extension.lu.so`, `libMicrosoft.CognitiveServices.Speech.extension.silk_codec.so`, `libMicrosoft.CognitiveServices.Speech.java.bindings.so` | `com.microsoft.cognitiveservices.speech:client-sdk` | 1.32.1: fails | **1.53.2** |
| `libhigh-available.so`, `libne_audio.so`, `libtraceroute.so` | `com.netease.nimlib:basesdk` | 8.6.501: fails | **10.11.2** |
| `libagent-ndk.so` | `com.newrelic.agent.android:agent-ndk` | 1.0.2: fails | **1.1.6** |
| `libbar.so`, `libscanditsdk-android-6.17.0-beta.2.so`, `libscanditsdk.so`, `libsdc-core.so` | `com.scandit.datacapture:core` | 6.17.0-beta.2: fails | **8.7.6** |
| `libImSDK.so` | `com.tencent.imsdk:imsdk-plus` | 7.1.3933: fails | **9.2.7954** |
| `libdownloadproxy.so`, `libijkhlscache-master.so`, `libliteavsdk.so`, `libtcpcore-master.so`, `libtcpdownloadproxy.so`, `libtcpthirdparties-master.so`, `libtpcore-master.so`, `libtpthirdparties-master.so`, `libtxffmpeg.so`, `libtxsoundtouch.so` | `com.tencent.liteav:LiteAVSDK_Player` | 10.3.0.11144: some fail | **13.7.0.20982** |
| `libliteavsdk.so`, `libtraeimp-rtmp.so`, `libtxffmpeg.so`, `libtxplayer.so`, `libtxsdl.so`, `libtxsoundtouch.so` | `com.tencent.liteav:LiteAVSDK_Smart` | 9.5.11351: some fail | **12.7.0.19072** |
| `libc++_shared.so`, `libmmkv.so` | `com.tencent:mmkv` | 1.2.10: fails | **2.5.0** |
| `libmmkv.so` | `com.tencent:mmkv-static` | 1.2.14: fails | **2.5.0** |
| `libjingle_peerconnection_so.so`, `libtwilio_video_android_so.so` | `com.twilio:video-android` | 2.0.0-preview4: some fail | **7.11.0** |
| `libjingle_peerconnection_so.so`, `libtwilio_voice_android_so.so` | `com.twilio:voice-android` | 3.0.0-beta6: fails | **6.11.1** |
| `libumeng-spy.so` | `com.umeng.umsdk:asms` | 1.5.0: ready | **1.8.7.2** |
| `libmaps-mobile.so` | `com.yandex.android:maps.mobile` | 4.10.0-beta-full-flutter: fails | **4.45.0-full** |
| `libagora-core.so`, `libagora-fdkaac.so`, `libagora-ffmpeg.so`, `libagora-mpg123.so`, `libagora-rtc-sdk.so`, `libagora-soundtouch.so`, `libagora_ai_denoise_extension.so`, `libagora_ai_echo_cancellation_extension.so`, `libagora_ai_noise_suppression_extension.so`, `libagora_ci_extension.so`, `libagora_clear_vision_extension.so`, `libagora_content_inspect_extension.so`, `libagora_dav1d_extension.so`, `libagora_face_capture_extension.so`, `libagora_face_detection_extension.so`, `libagora_fd_extension.so`, `libagora_jnd_extension.so`, `libagora_lip_sync_extension.so`, `libagora_screen_capture_extension.so`, `libagora_segmentation_extension.so`, `libagora_spatial_audio_extension.so`, `libagora_super_resolution_extension.so`, `libagora_video_av1_encoder_extension.so`, `libagora_video_encoder_extension.so`, `libagora_video_quality_analyzer_extension.so`, `libvideo_dec.so` | `io.agora.rtc:full-sdk` | 3.5.2: some fail | **4.6.4** The files are now in 14 packages it brings in. |
| `libagora-core.so`, `libagora-fdkaac.so`, `libagora-ffmpeg.so`, `libagora-rtc-sdk.so`, `libagora-soundtouch.so`, `libagora_ai_denoise_extension.so`, `libagora_ai_echo_cancellation_extension.so`, `libagora_ai_noise_suppression_extension.so`, `libagora_audio_beauty_extension.so`, `libagora_fdkaac.so`, `libagora_lip_sync_extension.so`, `libagora_mpg123.so`, `libagora_spatial_audio_extension.so` | `io.agora.rtc:voice-sdk` | 3.6.0.2: fails | **4.6.4** The files are now in 6 packages it brings in. |
| `libembrace-native.so` | `io.embrace:embrace-android-sdk` | 5.6.1: fails | **9.5.1** The files are now in `io.embrace:embrace-android-instrumentation-crash-ndk:9.5.1`. |
| `libobjectbox-jni.so` | `io.objectbox:objectbox-android` | 2.9.1: fails | **5.4.2** The files are now in `io.objectbox:objectbox-android-db:5.4.2`. |
| `librealm-jni.so` | `io.realm:realm-android-library` | 10.10.1: fails | **10.19.0** |
| `libsentry-android.so`, `libsentry.so` | `io.sentry:sentry-android-ndk` | 5.7.0: fails | **8.69.1** The files are now in `io.sentry:sentry-native-ndk:0.17.8`. |
| `libjnidispatch.so` | `net.java.dev.jna:jna` | 5.5.0: fails; 5.9.0: fails | **5.19.1** |
| `libcronet.155.0.8059.16.so`, `libcronet.98.0.4758.101.so` | `org.chromium.net:cronet-embedded` | 98.4758.101: fails | **500.1.0** The files are now in `org.chromium.net:cronet-bundled:500.1.0`. |
| `libconscrypt_jni.so` | `org.conscrypt:conscrypt-android` | 2.5.2: fails | **2.10.0** |
| `libmaplibre.so` | `org.maplibre.gl:android-sdk` | 11.3.0-vulkan-pre0: fails | **13.9.0** |
| `libc++_shared.so`, `libopencv_java4.so`, `libopencv_java5.so` | `org.opencv:opencv` | 4.9.0: fails | **5.1.0** |
| `libsignal_jni.so`, `libsignal_jni_testing.so` | `org.signal:libsignal-android` | 0.48.0: fails | **0.86.5** |
| `libc++_shared.so`, `libvlc.so`, `libvlcjni.so` | `org.videolan.android:libvlc-all` | 3.3.0: fails | **3.7.8** |
| `libpl_droidsonroids_gif.so` | `pl.droidsonroids.gif:android-gif-drawable` | 1.2.20: fails | **1.2.34** |

`libc++_shared.so` is in many packages, and your app keeps only one copy. If that file fails, find who brings it in with `./gradlew app:dependencies`.

## How we measured

With the same rules as the [checker](./): the alignment, memory that is read and memory that is written in the same page, and the end of the part that Android locks (RELRO). [Why the alignment alone is not enough](no-source-code.md). We read the files; we did not run these newest versions in an app.

The lists, file by file: [newest versions](newest.csv), 2 January 2027, and [old versions](results.csv), 1 January 2027. Something is wrong or out of date? [Tell us](https://github.com/codence-d/android-16kb-checker/issues).

## No version, no replacement, no source code

[SoFold](https://codence-d.itch.io/sofold) is our paid tool, $19 once. It moves the library until it fits in 16 KB pages, without its source code. Try the free ways above first. Then open your file in the [checker](./): it says, before you pay, if SoFold can fix it. We have not tested it on a real phone or in Play Console. [What it can and cannot do, with the results](no-source-code.md). Change a library only if its license lets you.

---

Made and maintained by MetaBuff ([how](https://github.com/codence-d/android-16kb-checker#made-and-maintained-by-metabuff)). Not made by Google or by the makers of these libraries.
