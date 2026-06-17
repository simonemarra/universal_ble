# Handoff — `universal_ble` fork con `clearGattCache`

Aggiunta di un metodo pubblico per ripulire la **GATT cache su Android** (`BluetoothGatt.refresh()`),
no-op su tutte le altre piattaforme. Pensato per essere chiamato dopo un OTA, prima di ri-scoprire i
servizi del device riavviato.

---

## 1. Firma esatta del nuovo metodo pubblico

```dart
// lib/src/universal_ble.dart  (classe UniversalBle)
static Future<void> clearGattCache(String deviceId, {Duration? timeout}) async
```

- **Ritorno:** `Future<void>` (completa senza valore in caso di successo; lancia in caso d'errore).
- **Parametri:**
  - `String deviceId` — id del device (richiesto dal contratto).
  - `Duration? timeout` — **parametro aggiuntivo opzionale** introdotto per coerenza con tutti gli altri
    comandi della facade (es. `discoverServices`, `requestConnectionPriority`): il comando passa per la
    stessa `BleCommandQueue`. Può essere ignorato dal consumatore — l'interfaccia astratta
    `Future<void> clearGattCache()` rimane compatibile chiamando `UniversalBle.clearGattCache(deviceId)`.

Layer toccati (per piattaforma astratta `UniversalBlePlatform`):
```dart
// lib/src/interfaces/universal_ble_platform_interface.dart
Future<void> clearGattCache(String deviceId);   // metodo astratto
```

---

## 2. Comportamento per piattaforma (effettivamente implementato)

| Piattaforma | Comportamento |
|---|---|
| **Android** | Recupera il `BluetoothGatt` attivo per `deviceId` (`deviceId.toBluetoothGatt()`), poi invoca via reflection il metodo nascosto `gatt.javaClass.getMethod("refresh").invoke(gatt)`. **Refresh reale.** |
| **iOS / macOS** | **no-op** (`func clearGattCache(deviceId:) throws {}` in Swift). CoreBluetooth non ha GATT cache lato client. |
| **Windows** | **no-op** (`ClearGattCache` ritorna `std::nullopt`). |
| **Linux** | **no-op** (BlueZ gestisce la cache lato sistema). |
| **Web** | **no-op** (Web Bluetooth non espone una GATT cache lato client). |

### Errori su Android (NON fallisce silenziosamente)
L'implementazione Kotlin (`UniversalBlePlugin.clearGattCache`) lancia un `FlutterError` nei casi:

- **deviceId sconosciuto / non connesso** → `toBluetoothGatt()` lancia
  `UniversalBleErrorCode.DEVICE_NOT_FOUND` (`"Unknown deviceId: ..."`).
- **reflection fallita** (metodo `refresh` non trovato/`invoke` eccezione) →
  `UniversalBleErrorCode.NOT_SUPPORTED` (`"BluetoothGatt.refresh() is unavailable via reflection: ..."`).
- **`refresh()` ritorna `false`** → `UniversalBleErrorCode.FAILED`
  (`"BluetoothGatt.refresh() returned false for deviceId: ..."`).

Lato Dart questi arrivano come **`UniversalBleException`** (la facade le converte tramite
`_executeWithErrorHandling` / l'error parser del pacchetto; sotto è una `PlatformException` con
`code` = numero dell'enum `UniversalBleErrorCode`). In tutti i casi d'errore **il Future viene
rigettato** — non c'è mai un "falso successo".

---

## 3. Come dipendere dal fork (lato progetto consumatore)

### Opzione A — dipendenza `git:` (branch pushato, consigliata per ora)
```yaml
# pubspec.yaml del progetto consumatore
dependencies:
  universal_ble:
    git:
      url: https://github.com/simonemarra/universal_ble.git
      ref: feat/clear-gatt-cache      # branch
      # in alternativa, pin al commit esatto:
      # ref: e1e90f634b967745e7d8d69201e3f9ff2f9c42c8
```

- **Repo fork:** `https://github.com/simonemarra/universal_ble`
- **Branch:** `feat/clear-gatt-cache`
- **Commit:** `e1e90f634b967745e7d8d69201e3f9ff2f9c42c8` (`e1e90f6`)
- **Upstream remote configurato nel fork:** `https://github.com/Navideck/universal_ble`

### Opzione B — dipendenza `path:` (se hai il fork in locale)
```yaml
dependencies:
  universal_ble:
    path: /Users/simone/trackting/sa/app-mobile/libs-and-packages/universal_ble
```

Dopo aver cambiato la dipendenza: `flutter pub get`, poi rebuild completo (è una modifica nativa,
non basta hot-reload).

### Uso
```dart
import 'package:universal_ble/universal_ble.dart';

// dopo l'OTA, con il device ancora connesso:
await UniversalBle.clearGattCache(deviceId);
final services = await UniversalBle.discoverServices(deviceId); // ridiscoperta pulita
```

---

## 4. Toolchain / versioni

- **universal_ble base (tag forkato):** `2.0.4` (branch creato da quel tag).
- **Pigeon usato per rigenerare:** **`26.3.4`** (la `dev_dependency` reale del repo 2.0.4 è
  `pigeon: ^26.3.4`; il task ipotizzava ~26.1.4 ma il pubspec dice 26.3.4 — usata la versione del repo).
- **Comando di rigenerazione:** `bash build_pigeon.sh` → `dart run pigeon --input pigeon/universal_ble.dart`.
- **Flutter:** 3.44.1 (stable) · **Dart:** 3.12.1.
- File generati aggiornati dalla rigenerazione: `lib/src/universal_ble.g.dart`,
  `android/.../UniversalBle.g.kt`, `darwin/.../UniversalBle.g.swift`,
  `windows/src/generated/universal_ble.g.{h,cpp}`.

---

## 5. Cosa è stato verificato / cosa resta

### Verificato ✅
- `flutter analyze` sul package → **No issues found**.
- `flutter analyze` sull'`example/` → **No issues found**.
- `flutter test` (package) → **61/61 test passati**.
- **Build Android** dell'`example/` (`flutter build apk --debug`) → **OK** (APK prodotto).
  Nota: una `OutOfMemoryError`/`Java heap space` del JetifyTransform è ambientale (heap Gradle a 1536M);
  risolta solo per il build alzando temporaneamente `org.gradle.jvmargs` a 4096M e poi **ripristinata**
  (nessuna modifica committata a `example/android/gradle.properties`). Lato consumatore potrebbe servire
  un heap Gradle più alto.
- **Build iOS** dell'`example/` (`flutter build ios --debug --no-codesign`) → **OK** (compila gli stub
  no-op Swift). I file di build auto-modificati dall'integrazione SPM (`Podfile.lock`, `project.pbxproj`,
  `pubspec.lock`) sono stati ripristinati per tenere il commit pulito.

### Da verificare lato consumatore ⚠️
- **Smoke test su hardware Android reale** (NON eseguito qui: nessun device fisico collegato):
  connetti → `clearGattCache(deviceId)` → verifica che non lanci e che una successiva
  `discoverServices` ritorni i servizi aggiornati post-OTA.
- Build **Windows / macOS / Linux / Web** se quelle piattaforme sono target del consumatore
  (gli stub no-op sono in essere, ma non sono stati compilati su quei target in questa sessione).

---

## 6. Caveat noti

- **`BluetoothGatt.refresh()` è hidden API.** Non fa parte dell'SDK pubblico Android; da Android 9 (API 28)
  è nella **greylist** delle non-SDK interfaces. In pratica la reflection su `refresh` continua a funzionare
  (è una "unsupported greylist", non bloccata), ma Google può cambiarne lo stato: l'implementazione **lancia**
  se la reflection fallisce, così il consumatore se ne accorge invece di avere un falso successo.
- **Timing consigliato:** chiama `clearGattCache(deviceId)` **mentre il device è ancora connesso**, subito
  **prima** di una nuova `discoverServices()` (o di disconnect+reconnect). `refresh()` invalida la cache
  on-device; la ridiscoperta successiva rilegge l'attribute table. Alcuni stack/OEM richiedono comunque
  un ciclo disconnect→reconnect dopo il refresh perché la nuova discovery prenda effetto — se dopo l'OTA
  i servizi risultano ancora stale, fai: `clearGattCache` → `disconnect` → `connect` → `discoverServices`.
- **Affidabilità:** `refresh()` è noto per essere "best effort". Può ritornare `true` ma non garantire al
  100% la ri-lettura immediata su tutti i chipset; resta comunque il metodo standard de-facto usato
  dall'ecosistema per questo problema.
- **Confronto con altre librerie:**
  - `flutter_blue_plus` espone `BluetoothDevice.clearGattCache()` (Android-only; no-op/sconsigliato
    altrove) — stessa identica tecnica (reflection su `refresh()`).
  - `flutter_reactive_ble` **non** espone un'API ufficiale: gli utenti tipicamente forkano o usano un
    platform channel custom per chiamare `refresh()`.
  In altre parole questo fork porta `universal_ble` allo stesso livello di `flutter_blue_plus` per questa
  funzionalità, con in più il **lancio esplicito** in caso d'errore (semantica richiesta dal consumatore).

---

## 7. Raccomandazione: PR upstream a Navideck?

**Sì, vale la pena.** Motivi:
- È una feature piccola, isolata, multi-piattaforma e correttamente coperta su tutti i target (niente
  cui Pigeon possa non compilare) — bassa frizione per la review.
- Evita la manutenzione del fork: ogni futura release di `universal_ble` richiederebbe altrimenti un rebase
  della modifica Pigeon + rigenerazione.
- È una lacuna reale e ricorrente (gestione OTA su Android), già risolta dai competitor.

Suggerimenti per la PR:
- Aprirla da `simonemarra:feat/clear-gatt-cache` verso `Navideck/universal_ble:main`
  (il branch è già allineato al tag 2.0.4; potrebbe servire un rebase su `main` se divergente).
- Aggiungere una riga al `CHANGELOG.md` e una nota nel `README.md` (sezione Android-specific).
- Eventualmente discutere col maintainer se preferisce il nome `clearGattCache` o `refreshGattCache`,
  e se renderlo esplicitamente Android-only nella doc della facade.

> **Fino al merge upstream**, il consumatore resta sulla dipendenza `git:` al branch/commit indicati al §3.
