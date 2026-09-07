---
layout: post
title: "Google Maps on the Light Phone III"
date: 2026-09-06 22:40:00 -0400
tags: ["Light Phone", "LightOS", "Android", "microG", "GmsSpoof"]
description: "Signed in, with photos, next to Fog of World. microG, LSPatch, and a small Xposed module that fixes the four places a Google app still breaks without Play Services."
---

The Light Phone III runs Android 14 with no Google Play Services and no root. Google Maps refuses to draw a map on it. This post is the working recipe. microG provides the services. LSPatch injects code. A small Xposed module I wrote, GmsSpoof, fixes the four places where a Google app still breaks. At the end you have Maps with search, transit directions with subway bullets, your Google account, and place photos.

I got Fog of World working the same way two weeks earlier. That took one fix. Maps took five, and keeping Fog of World alive next to it took three more. If you only want a third-party app that uses Google Maps inside it, stop after step 5.

I did all of this on a Light Phone III running LightOS (Android 14, arm64) in September 2026. LightOS updates can undo the phone-side grants. Keep this page.

## What you need

- A Mac or Linux box with `adb`, Java 21, and Android Studio's SDK (for building the module and reading dex files). Windows works but the shell snippets are zsh.
- The Light Phone III with wireless debugging on. Developer options, Wireless debugging, pair, then `adb connect`.
- Aurora Store on the phone, for downloading Maps.
- Patience for one uninstall and reinstall of microG, which wipes its account.

## Why the obvious way fails

Every "microG plus LSPatch" tutorial tells you to add the FakeGApps module. It does nothing here. FakeGApps hooks `system_server`, which needs root LSPosed, and LSPatch injects only into the target app. So FakeGApps loads, checks the package name, sees it is not `android`, and returns.

The fix is a module that hooks `ApplicationPackageManager.getPackageInfo` inside the app's own process and rewrites microG's signature to Google's. That is GmsSpoof. The source is on GitHub at [gi-os/GmsSpoof](https://github.com/gi-os/GmsSpoof) (Apache-2.0 for my code, GPLv3 for the certificate and SigningInfo code adapted from FakeGApps).

That alone gets Fog of World running. Google's own apps do four more checks. Step 6 covers them in the order you hit them.

## The short version

The [v1.0.0 release](https://github.com/gi-os/GmsSpoof/releases/tag/v1.0.0) has the three files I can legally redistribute: `GmsSpoof-v1.0.0.apk` (the module), `microG-lspatched.apk` (microG with the module already injected, step 6b done for you), and `microG-Companion-resigned.apk` (step 7 done for you). Install those three plus the LSPatch manager, then patch Maps on the phone itself: LSPatch manager → Manage → + → Google Maps → Local, signature bypass level 2, and tick GmsSpoof in its module list. No laptop needed. Google Maps itself I cannot ship; you patch your own copy.

The rest of this post is the long version, for when something goes wrong or you want the next Google app.

## Step 1: microG

Download the plain builds from the microG GmsCore releases page. Not the `-hw` build, not the `-user` build.

```bash
adb install -r com.google.android.gms-<code>.apk
adb install -r com.android.vending-<code>.apk
```

Open microG's settings and turn on Google device registration and Google SafetyNet. Google's login page asks the device for an Android ID and a DroidGuard result. With either off, it refuses your password with "this browser or app may not be secure." Leave Cloud Messaging off.

Ignore the Self-Check screen. It runs inside microG's own process, where the module is not active, so most rows stay red. Normal.

## Step 2: LSPatch

Use the JingMatrix fork. The LSPosed team archived the original LSPatch repository in 2023.

```bash
brew install --cask temurin@21
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
mkdir -p ~/dev/lspatch && cd ~/dev/lspatch
curl -s https://api.github.com/repos/JingMatrix/LSPatch/releases/latest \
  | grep -o 'https://[^"]*\.jar' | xargs -n1 curl -sLO
```

Install `manager.apk` from the same release on the phone and leave it there. It serves the module to each patched app at every launch.

## Step 3: build GmsSpoof

Download `GmsSpoof-v1.0.0.apk` from the [releases page](https://github.com/gi-os/GmsSpoof/releases/tag/v1.0.0), `adb install` it, and skip to step 4. Or clone [gi-os/GmsSpoof](https://github.com/gi-os/GmsSpoof) and build it.

If you build it: open `SpoofSignature.java` and check two arrays. `TARGET_APPS` lists the apps the module runs inside. `SPOOFED_PACKAGES` lists the packages those apps see as Google-signed. For Maps both already contain the right entries.

```bash
cd GmsSpoof
echo "sdk.dir=$HOME/Library/Android/sdk" > local.properties
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Keep the project out of iCloud or OneDrive. Gradle caches inside a cloud-synced folder take minutes to hydrate.

## Step 4: patch Google Maps

Install the full Google Maps from Aurora Store first. Not Maps Go, which is a web app that needs Chrome and a second app for navigation. Then pull the split APKs off the phone.

```bash
mkdir -p ~/dev/apks/maps && cd ~/dev/apks/maps
adb shell pm path com.google.android.apps.maps | tr -d '\r' | sed 's/^package://' \
  | while read p; do adb pull "$p" .; done

"$JAVA_HOME/bin/java" -jar ~/dev/lspatch/lspatch*.jar *.apk -o patched -l 2 --manager -v -f
adb uninstall com.google.android.apps.maps
adb install-multiple -r -t patched/*.apk
```

Two flags matter. `--manager` loads the module over binder from the LSPatch app. Embedded mode (`-m module.apk`) crashes at startup with `NoClassDefFoundError` in the LSPatch stub. `-l 2` lets the app keep seeing its own original signature.

On the phone, open the LSPatch manager: Manage → Google Maps → Modules → check GmsSpoof. This toggle is per app and there is no adb command for it. If you skip it, the log shows `LSPatch: Load modules` followed by `Modules initialized` with nothing between, and the app behaves as if unpatched.

Grant location to both Maps and microG, because microG serves fused location from its own process.

```bash
for p in ACCESS_FINE_LOCATION ACCESS_COARSE_LOCATION ACCESS_BACKGROUND_LOCATION; do
  adb shell pm grant com.google.android.apps.maps android.permission.$p
  adb shell pm grant com.google.android.gms android.permission.$p
done
adb shell dumpsys deviceidle whitelist +com.google.android.apps.maps
adb shell dumpsys deviceidle whitelist +com.google.android.gms
```

Launch it without knowing the activity name:

```bash
adb shell monkey -p com.google.android.apps.maps -c android.intent.category.LAUNCHER 1
```

## Step 5: check the log

```bash
adb logcat -b all -c
adb shell monkey -p com.google.android.apps.maps -c android.intent.category.LAUNCHER 1 >/dev/null; sleep 8
adb logcat -d | grep GmsSpoof | sort | uniq -c
adb logcat -b all -d | grep -c "FATAL EXCEPTION"
```

You want `hooks installed in com.google.android.apps.maps`, several `spoofed signature for com.google.android.gms`, and a zero on the second command. The map should draw. For a third-party app like Fog of World, you are done here.

One logcat gotcha on this phone: `adb logcat -d -s AndroidRuntime:E` misses crashes. Use `-b all` and grep for `FATAL EXCEPTION`.

## Step 6: the four things a Google app still breaks

Each of these hides the next one. GmsSpoof handles all four, so if you installed the module from step 3 you will not see them. This section explains what it does and why, so you can debug the next Google app.

### 6a. The app dies on the "fonts" thread

Trace: `NullPointerException: Attempt to invoke virtual method 'boolean android.content.Context.isRestricted()' on a null object reference` at `FontsContract.fetchFonts` or `buildTypeface`.

LSPatch manager mode swaps in a second `LoadedApk` while Android is binding the app. Android builds the app context from the first one, and at the end of bind calls `FontsContract.setApplicationContextForResources(appContext)`. That reads `getApplication()` from a `LoadedApk` that never received an Application, so the static context is null. The first request for a downloadable font (Google Sans, in every Google app) crashes the fonts thread and kills the process. Fog of World never requests provider fonts, which is why it never hit this.

GmsSpoof hooks both `fetchFonts` and `buildTypeface` and substitutes the live Application when the context is null. Fixing only the first moves the crash to the second. It also answers `com.google.android.gms.fonts` requests from `/system/fonts/Roboto-Regular.ttf` with a weight axis, so Google Sans renders as Roboto.

### 6b. microG refuses your account

Symptom: the Google login page says "This account already exists on your device" and Maps keeps offering to sign in. Log: `GmsAuthProvider: Not granting extended access to [com.google.android.apps.maps], signature: 969a40d3...`

microG keeps a hardcoded table of Google package names and Google's certificate hash, and only those packages can read the account list. LSPatch re-signed Maps with its own key. To microG, Maps is now any third-party app.

The fix is to patch microG with LSPatch as well, and run GmsSpoof inside microG with Maps in `SPOOFED_PACKAGES`. Inside microG's process, Maps now reads as Google-signed. The release's `microG-lspatched.apk` is exactly this; if you use it, skip the patch commands and go straight to `adb uninstall` and `adb install -r -t microG-lspatched.apk`.

```bash
mkdir -p ~/dev/apks/gms && cd ~/dev/apks/gms
adb shell pm path com.google.android.gms | tr -d '\r' | sed 's/^package://' | while read p; do adb pull "$p" .; done
"$JAVA_HOME/bin/java" -jar ~/dev/lspatch/lspatch*.jar *.apk -o patched -l 2 --manager -f
adb uninstall com.google.android.gms      # wipes the account and device registration
adb install-multiple -r -t patched/*.apk
```

Re-run the location grants from step 4, enable GmsSpoof for microG in the LSPatch manager, turn device registration and SafetyNet back on, and add your account in microG's settings. Sign into Maps after that, not before.

Fog of World keeps working through this. It trusts microG through its own in-process spoof and never cared about microG's real signature.

### 6c. The app closes with no crash dialog

Trace: `AssertionError: ExecutionException: ExceptionInInitializerError` at `LSPAppComponentFactoryStub.<clinit>` via `Class.newInstance`, on a thread called `LowPri_1`.

Google apps load code out of the Play Services APK at runtime through `createPackageContext("com.google.android.gms", CONTEXT_INCLUDE_CODE)`. They use it for Dynamite modules and for ProviderInstaller. With microG patched, its `AppComponentFactory` is LSPatch's stub, and Android instantiates that stub inside the Google app's process, where it cannot bootstrap. `ExceptionInInitializerError` is an Error, not an Exception, so the app's fallback code never catches it.

Avoiding the stub is not enough. The patched APK's `classes.dex` is only LSPatch's loader. The real microG code sits nested inside it at `assets/lspatch/origin/`. GmsSpoof extracts that original APK once into the app's code cache and hooks `createPackageContext` for the Play Services package. It hands back a `ContextWrapper` that looks like microG: `getApplicationInfo().sourceDir` points at the original APK, `getClassLoader()` is a `PathClassLoader` over it (with GmsSpoof's own APK as parent, which matters in 6d), `getResources()` comes from `PackageManager.getResourcesForApplication`, and `getPackageName()` says `com.google.android.gms`. The base context underneath is a real code context for GmsSpoof's package, so the stub is never touched.

Two things I tried first, so you don't. Throwing `NameNotFoundException` makes 6d impossible to fix. Hooking `LoadedApk.getClassLoader` never fires, because framework-to-framework calls are inlined in the boot image.

### 6d. Every image, font, and photo stays blank

Log, once you hook the HTTP layer: `IOException: Blocked unpatched use of SSL stack.` and later `RuntimeException: Unable to find a default SSL provider.`

Google apps install their own security provider, `Ssl_Guard`, at position 1. Its `SSLContext` entries point at a socket factory that throws until Play Services has "patched" the TLS stack. In practice that means until `ProviderInstaller.installIfNeeded()` returns without error. That call loads `com.google.android.gms.common.security.ProviderInstallerImpl` from the Play Services code context and calls `insertProvider(Context)`. If it fails, the app blocks every `HttpsURLConnection`. Map tiles, RPCs, and sign-in still work because they go through Cronet. Place photos, transit line bullets, downloaded fonts, and saved-place icons do not.

After that call succeeds, the app's factory does `SSLContext.getInstance("Default")`. If the guard still sits first in the provider list, it walks the providers, logs them, and throws regardless. I read that method in the dex to be sure. The walk is diagnostic only. So the only success path is a provider that offers `SSLContext.Default` sitting above `Ssl_Guard`, inserted after the app has installed the guard.

GmsSpoof ships its own `ProviderInstallerImpl` class. Because 6c parents the microG classloader on GmsSpoof's APK, the app finds this class first and calls `insertProvider`, which removes and re-inserts a provider named `GmsCore_OpenSSL` at position 1. It is an alias of the platform Conscrypt provider, so it is the same TLS stack Android uses everywhere. The provider order after the fix is `[GmsCore_OpenSSL, Ssl_Guard, AndroidNSSP, AndroidOpenSSL, ...]`, and photos load.

One catch cost me a night. Google's ProviderInstaller client only falls back to `ProviderInstallerImpl` when Dynamite is unavailable. If it can reach microG's `DynamiteLoaderImpl`, it asks Dynamite for a `providerinstaller` module, microG answers version 0, and the client gives up. That is why plain microG never shows Maps photos either (microG issue #3003). So GmsSpoof hides `DynamiteLoaderImpl` from Google's own apps and leaves it visible for everyone else. Fog of World needs it.

## Step 7: keep your other apps alive

Patching microG in 6b changes its signing key, and three things downstream care.

**microG Companion crashes** (`Permission Denial: ... requires com.google.android.gms.permission.READ_SETTINGS`). That permission is signature-level and defined by microG, so Companion must carry the same key. Do not LSPatch Companion. Its own bootstrap crashes, and it needs no module anyway, only the key. Sign the original with LSPatch's default keystore, which ships inside the jar. The release's `microG-Companion-resigned.apk` is this file already signed.

```bash
cd ~/dev/apks/vending && unzip -o -j ~/dev/lspatch/lspatch*.jar 'assets/keystore' -d .
APKSIGNER=$(ls "$HOME/Library/Android/sdk/build-tools/"*/apksigner | tail -1)
"$APKSIGNER" sign --ks keystore --ks-pass pass:123456 --ks-key-alias key0 --key-pass pass:123456 \
  --out vending-resigned.apk base.apk
adb uninstall com.android.vending; adb install -r -t vending-resigned.apk
```

**Paid apps lose their license check** (`requires com.android.vending.CHECK_LICENSE`). Companion defines that permission. Uninstalling it revokes every app's grant, reinstalling it does not give them back, and `pm grant` refuses to touch a normal-level permission. The fix is to reinstall the paid app over itself, which re-grants at install and keeps its data:

```bash
mkdir -p ~/dev/apks/fog && cd ~/dev/apks/fog
adb shell pm path com.ollix.fogofworld | tr -d '\r' | sed 's/^package://' | while read p; do adb pull "$p" .; done
adb install-multiple -r -t *.apk
```

**Apps using the Maps SDK need microG's renderer.** The SDK loads `CreatorImpl` out of the Play Services APK, and microG's `DynamiteContextFactory` builds that classloader from `getApplicationInfo().sourceDir` of a plain, no-code package context. The 6c wrapper covers that case too, which is why it hooks every `createPackageContext` for the Play Services package and not only the ones asking for code. If a third-party map app dies with `JNI DETECTED ERROR: java_object == null` in its own native view, look a few lines up for `ClassNotFoundException: CreatorImpl`; that is this.

## Step 8: put it in the toolbox

Light's Dashboard has a Developer Mode that sideloads an APK into the LightOS toolbox, so Maps launches from the Light shell instead of the hidden Android layer. Set Maps' location to "Allow all the time" and battery to Unrestricted, or turn-by-turn freezes when the screen sleeps.

The screen is 1080 by 1240 and black and white. Maps' bottom sheets clip a little at the edge. Satellite view is useless. Standard map with labels is readable.

## What breaks later

Both Maps and microG are re-signed, so neither updates through a store. Keep the pulled split APKs. A new Maps version means pulling the new splits, patching, uninstalling, and re-enabling the module in the manager. A new microG means the same plus re-adding your account.

LightOS updates can reset the location grants and the doze allowlist. Re-run the block in step 4 after each one.

## Debugging notes

These cost me the most time.

- Google apps log almost nothing about their own network and image layers. To see HTTP results, hook `com.android.okhttp.internal.huc.HttpsURLConnectionImpl`, the concrete HTTPS class. Hooking `HttpURLConnectionImpl` fires for nothing.
- Never call `getResponseCode()` from inside a hook on `getResponseCode`. It recurses and blows the stack on every read. The symptom is indistinguishable from "images never load." An hour went to that one. Read `param.getResult()` instead.
- `BitmapFactory.decodeStream` returning null with `inJustDecodeBounds` set is a size probe, not a decode failure.
- To read an obfuscated check, use `dexdump -d` from `$ANDROID_HOME/build-tools/*/` on the dex that contains the error string, find the `(in L<class>;)` line above it, and read the `const-string` and `invoke-` lines. Homebrew has no smali package.
- A crash on a background thread gives no dialog on LightOS. Check `adb shell pidof com.google.android.apps.maps` and grep for `FATAL EXCEPTION` before assuming the app is stuck.

## Credits

microG by Marvin Wißfeld and contributors. LSPatch by the LSPosed team, maintained by JingMatrix. The certificate constant and SigningInfo reflection in GmsSpoof come from whew-inc/FakeGApps. The rest of the module and this writeup are mine.
