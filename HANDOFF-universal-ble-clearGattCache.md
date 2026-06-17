# Handoff — `universal_ble` fork with `clearGattCache`

Adds a public method to clear the **Android GATT cache** (`BluetoothGatt.refresh()`), implemented as a
no-op on every other platform. Intended to be called after an OTA, before re-discovering the services of
the rebooted device.

---

## 1. Exact signature of the new public method

```dart
// lib/src/universal_ble.dart  (class UniversalBle)
static Future<void> clearGattCache(String deviceId, {Duration? timeout}) async
```

- **Return:** `Future<void>` (completes with no value on success; throws on error).
- **Parameters:**
  - `String deviceId` — the device id (required by the contract).
  - `Duration? timeout` — **additional optional parameter** introduced for consistency with every other
    facade command (e.g. `discoverServices`, `requestConnectionPriority`): the command goes through the
    same `BleCommandQueue`. The consumer can ignore it — the abstract interface
    `Future<void> clearGattCache()` stays compatible by calling `UniversalBle.clearGattCache(deviceId)`.

Layers touched (on the abstract `UniversalBlePlatform`):
```dart
// lib/src/interfaces/universal_ble_platform_interface.dart
Future<void> clearGattCache(String deviceId);   // abstract method
```

---

## 2. Per-platform behavior (as actually implemented)

| Platform | Behavior |
|---|---|
| **Android** | Resolves the active `BluetoothGatt` for `deviceId` (`deviceId.toBluetoothGatt()`), then invokes the hidden method via reflection: `gatt.javaClass.getMethod("refresh").invoke(gatt)`. **Real refresh.** |
| **iOS / macOS** | **no-op** (`func clearGattCache(deviceId:) throws {}` in Swift). CoreBluetooth has no client-side GATT cache. |
| **Windows** | **no-op** (`ClearGattCache` returns `std::nullopt`). |
| **Linux** | **no-op** (BlueZ manages the cache system-side). |
| **Web** | **no-op** (Web Bluetooth exposes no client-side GATT cache). |

### Android errors (does NOT fail silently)
The Kotlin implementation (`UniversalBlePlugin.clearGattCache`) throws a `FlutterError` when:

- **Unknown / not-connected deviceId** → `toBluetoothGatt()` throws
  `UniversalBleErrorCode.DEVICE_NOT_FOUND` (`"Unknown deviceId: ..."`).
- **Reflection failed** (the `refresh` method is missing / `invoke` throws) →
  `UniversalBleErrorCode.NOT_SUPPORTED` (`"BluetoothGatt.refresh() is unavailable via reflection: ..."`).
- **`refresh()` returns `false`** → `UniversalBleErrorCode.FAILED`
  (`"BluetoothGatt.refresh() returned false for deviceId: ..."`).

On the Dart side these surface as a **`UniversalBleException`** (the facade converts them via
`_executeWithErrorHandling` / the package error parser; underneath it is a `PlatformException` whose
`code` is the numeric value of the `UniversalBleErrorCode` enum). In every error case **the Future is
rejected** — there is never a false success.

---

## 3. How to depend on the fork (consumer project)

### Option A — `git:` dependency (branch pushed, recommended for now)
```yaml
# consumer project pubspec.yaml
dependencies:
  universal_ble:
    git:
      url: https://github.com/simonemarra/universal_ble.git
      ref: feat/clear-gatt-cache      # branch
      # alternatively, pin to the exact commit:
      # ref: e1e90f634b967745e7d8d69201e3f9ff2f9c42c8
```

- **Fork repo:** `https://github.com/simonemarra/universal_ble`
- **Branch:** `feat/clear-gatt-cache`
- **Feature commit:** `e1e90f634b967745e7d8d69201e3f9ff2f9c42c8` (`e1e90f6`)
- **Upstream remote configured in the fork:** `https://github.com/Navideck/universal_ble`

### Option B — `path:` dependency (if the fork is available locally)
```yaml
dependencies:
  universal_ble:
    path: /Users/simone/trackting/sa/app-mobile/libs-and-packages/universal_ble
```

After changing the dependency: run `flutter pub get`, then do a full rebuild (this is a native change,
hot-reload is not enough).

### Usage
```dart
import 'package:universal_ble/universal_ble.dart';

// after the OTA, with the device still connected:
await UniversalBle.clearGattCache(deviceId);
final services = await UniversalBle.discoverServices(deviceId); // clean re-discovery
```

---

## 4. Toolchain / versions

- **universal_ble base (forked tag):** `2.0.4` (branch created from that tag).
- **Pigeon used to regenerate:** **`26.3.4`** (the actual `dev_dependency` of repo 2.0.4 is
  `pigeon: ^26.3.4`; the task assumed ~26.1.4 but the pubspec says 26.3.4 — the repo's version was used).
- **Regeneration command:** `bash build_pigeon.sh` → `dart run pigeon --input pigeon/universal_ble.dart`.
- **Flutter:** 3.44.1 (stable) · **Dart:** 3.12.1.
- Generated files updated by the regeneration: `lib/src/universal_ble.g.dart`,
  `android/.../UniversalBle.g.kt`, `darwin/.../UniversalBle.g.swift`,
  `windows/src/generated/universal_ble.g.{h,cpp}`.

---

## 5. What was verified / what remains

### Verified ✅
- `flutter analyze` on the package → **No issues found**.
- `flutter analyze` on `example/` → **No issues found**.
- `flutter test` (package) → **61/61 tests passed**.
- **Android build** of `example/` (`flutter build apk --debug`) → **OK** (APK produced).
  Note: a JetifyTransform `OutOfMemoryError`/`Java heap space` is environmental (Gradle heap at 1536M);
  worked around for the build only by temporarily raising `org.gradle.jvmargs` to 4096M and then
  **reverting it** (no committed change to `example/android/gradle.properties`). The consumer side may
  need a higher Gradle heap.
- **iOS build** of `example/` (`flutter build ios --debug --no-codesign`) → **OK** (compiles the Swift
  no-op stubs). Build files auto-modified by the SPM integration (`Podfile.lock`, `project.pbxproj`,
  `pubspec.lock`) were reverted to keep the commit clean.

### To be verified on the consumer side ⚠️
- **Smoke test on real Android hardware** (NOT run here: no physical device connected):
  connect → `clearGattCache(deviceId)` → verify it does not throw and that a subsequent
  `discoverServices` returns the updated post-OTA services.
- **Windows / macOS / Linux / Web** builds if those platforms are consumer targets
  (the no-op stubs are in place but were not compiled for those targets in this session).

---

## 6. Known caveats

- **`BluetoothGatt.refresh()` is a hidden API.** It is not part of the public Android SDK; since Android 9
  (API 28) it sits in the **greylist** of non-SDK interfaces. In practice reflection on `refresh` still
  works (it is an "unsupported greylist" entry, not blocked), but Google may change its status: the
  implementation **throws** if the reflection fails, so the consumer notices instead of getting a false
  success.
- **Recommended timing:** call `clearGattCache(deviceId)` **while the device is still connected**, right
  **before** a new `discoverServices()` (or before a disconnect→reconnect). `refresh()` invalidates the
  on-device cache; the following discovery re-reads the attribute table. Some stacks/OEMs still require a
  disconnect→reconnect cycle after the refresh for the new discovery to take effect — if services are
  still stale after the OTA, do: `clearGattCache` → `disconnect` → `connect` → `discoverServices`.
- **Reliability:** `refresh()` is known to be "best effort". It can return `true` yet not guarantee an
  immediate re-read on every chipset; it is nonetheless the de-facto standard method the ecosystem uses
  for this problem.
- **Comparison with other libraries:**
  - `flutter_blue_plus` exposes `BluetoothDevice.clearGattCache()` (Android-only; no-op/discouraged
    elsewhere) — exactly the same technique (reflection on `refresh()`).
  - `flutter_reactive_ble` does **not** expose an official API: users typically fork it or use a custom
    platform channel to call `refresh()`.
  In other words, this fork brings `universal_ble` to the same level as `flutter_blue_plus` for this
  feature, with the added benefit of **explicitly throwing** on error (the semantics required by the
  consumer).

---

## 7. Recommendation: open an upstream PR to Navideck?

**Yes, it is worth it.** Reasons:
- It is a small, isolated, multi-platform feature, correctly covered on every target (nothing that could
  make Pigeon fail to compile) — low review friction.
- It avoids fork maintenance: otherwise every future `universal_ble` release would require rebasing the
  Pigeon change + regeneration.
- It addresses a real, recurring gap (Android OTA handling) that competitors already solve.

PR suggestions:
- Open it from `simonemarra:feat/clear-gatt-cache` to `Navideck/universal_ble:main`
  (the branch is aligned with tag 2.0.4; a rebase onto `main` may be needed if it has diverged).
- Add a line to `CHANGELOG.md` and a note in `README.md` (Android-specific section).
- Optionally discuss with the maintainer whether they prefer the name `clearGattCache` or
  `refreshGattCache`, and whether to mark it explicitly Android-only in the facade doc.

> **Until the upstream merge**, the consumer stays on the `git:` dependency pinned to the branch/commit
> listed in §3.
