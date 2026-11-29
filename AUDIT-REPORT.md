# LumaOS Pro — Privacy Policy Audit & Publisher Pack (v1.7.0)

**Prepared:** 27 November 2026  
**Policy page updated:** [`index.html`](index.html) (effective **27 November 2026**, version **1.7.0**, replaces 14 November 2026 / v1.5.0)  
**Subject app:** LumaOS Pro (`com.lumaos.pro.launcher`, `versionCode = 170`, `versionName = "1.7.0"`, `minSdk = 26`, `targetSdk = 36`)  
**Source audited:** `rolexsir-org/lumaospro` @ `42f2108` (default branch `main`, audited read-only on 27 November 2026)  
**Auditor note:** every technical statement in [`index.html`](index.html) was verified directly against the shipping Kotlin source, `AndroidManifest.xml`, merged transitive AndroidX library manifests, resource XMLs, backup rules and build scripts. Where documentation or legacy in-app strings disagreed with source code, **source code won** and every discrepancy is recorded in §4.

> **Before submitting v1.7.0 to Google Play, review the actionable items in §4 and §5** — in particular updating the stale pre-1.7.0 in-app strings (`privacy_summary`, `onboarding_privacy_note`, `notification_access_disclosure`, `music_access_body`) that still say "no internet permission" or "only inspects active media sessions", and moving test-only `WRITE_SECURE_SETTINGS` out of `app/src/main/AndroidManifest.xml`.

---

## 1. Audit scope & methodology

1. Cloned `rolexsir-org/lumaospro` (`42f2108`) **read-only** into an ephemeral scratch directory outside this workspace and removed all scratch clones upon completion. Zero files in `rolexsir-org/lumaospro` were modified.
2. Audited the complete commit history from `316f901` (v1.5.0 audit baseline) to `42f2108` (v1.7.0, 32 commits / 250 changed files, including PRs #39, #45, #47 and #48).
3. Inspected `app/src/main/AndroidManifest.xml`, `app/build.gradle.kts`, `gradle/libs.versions.toml`, `app/proguard-rules.pro`, `toolchain/manual-build/resolve.py` + `build.py`, and extracted every transitive runtime AAR `AndroidManifest.xml` to verify the exact **merged release manifest** (permissions, activities, services, receivers and providers).
4. Audited every subsystem touching user data, permissions, IPC, storage, cryptography or network I/O:
   - `widgets/builtin/*` (Digital Clock, Analog Clock, Battery, Storage, Calendar, Screen Time, Weather, `WeatherRefreshJob`, `WeatherCache`, `BuiltinWidgetSettings`, `WidgetSettingsActivity`) and `widgets/WidgetHostController.kt`
   - `widgets/music/*`, `notifications/*`, `controls/*` (`DeviceControls.kt`, `MediaSessionSource.kt`, `QuickControlsController.kt`), and `launcher/home/LumaShade.kt`
   - `context/*` (`FocusAccessibilityService.kt`, `FocusAccessConsent.kt`, `FocusAccessDisclosureActivity.kt`, `ContextEngine.kt`, `ContextAutomation.kt`, `ContextScheduleManager.kt`) and `focus/FocusRestrictionActivity.kt`
   - `vault/core/*`, `vault/platform/*`, `vault/ui/*`, and `launcher/model/HiddenAppMigration.kt`
   - `core/prefs/LumaPrefs.kt`, `backup/BackupCodec.kt`, `res/xml/backup_rules.xml`, `res/xml/data_extraction_rules.xml`, `wallpaper/*`, `ui/glass/LumaGlassNoise.kt`, `icons/IconPackManager.kt`, `diagnostics/DiagnosticsStore.kt`, `optimizer/Optimizer.kt`, `core/apps/*`, and `core/usage/LaunchHistoryStore.kt`
5. Ran whole-tree static sweeps across `app/src/main/` for network sockets/HTTP/WebView APIs, storage/SQLite/`SharedPreferences` paths, hardware/advertising identifiers, clipboard access, reflection and logging, then mechanically validated the updated [`index.html`](index.html) (§9).

---

## 2. Source files inspected

| Area | Files verified in `rolexsir-org/lumaospro` @ `42f2108` |
|---|---|
| Manifest, build & transitive AARs | `app/src/main/AndroidManifest.xml`; `app/build.gradle.kts`; `gradle/libs.versions.toml`; `gradle.properties`; `app/proguard-rules.pro`; `build.sh`; `toolchain/manual-build/resolve.py`; `toolchain/manual-build/build.py` |
| Built-in & hosted widgets | `widgets/WidgetHostController.kt`; `widgets/battery/BatteryWidgetProvider.kt`; `widgets/music/{MusicWidgetProvider,MusicBridge,MusicLogic,MusicAccessActivity}.kt`; `widgets/builtin/{DigitalClockWidgetProvider,AnalogClockWidgetProvider,CalendarWidgetProvider,ScreenTimeWidgetProvider,StorageWidgetProvider,WeatherWidgetProvider,WeatherRefreshJob,WeatherCache,BuiltinWidgetData,BuiltinWidgetSettings,WidgetSettingsActivity}.kt`; `res/xml/luma_*_widget.xml` |
| Quick Controls & notifications | `controls/{DeviceControls,QuickControlsController,QuickControlsModels,MediaSessionSource}.kt`; `notifications/{NotificationHub,NotificationExtractor,NotificationModels,NotificationCards,NotificationAccess}.kt`; `launcher/home/LumaShade.kt` |
| Focus Protection & Contexts | `context/{FocusAccessibilityService,FocusAccess,FocusAccessConsent,FocusAccessDisclosureActivity,FocusEnforcement,ContextEngine,ContextScheduleManager,ContextAutomation,VoiceCommandParser}.kt`; `focus/FocusRestrictionActivity.kt`; `res/xml/focus_accessibility_config.xml` |
| LumaOS Vault & Hidden Apps | `vault/core/{VaultCrypto,VaultKeyring,VaultStreamAead,VaultRecoveryCode,VaultPaths,VaultObjectStore,VaultMetadataStore,VaultModels,VaultBackup,VaultConcealment,VaultUnlockGuard}.kt`; `vault/platform/{VaultManager,VaultDeviceKeyGuard,VaultBiometricGate,VaultGuardSigner,VaultConcealmentStore,VaultLifecycleGuard,VaultMedia,VaultClipboard}.kt`; `vault/ui/Vault*Activity.kt` (all 10 activities); `launcher/model/HiddenAppMigration.kt` |
| Launcher core, storage & backups | `core/{LumaApp,LumaCore}.kt`; `core/prefs/LumaPrefs.kt`; `core/apps/{AppRepository,ShortcutRepository,DefaultDockResolver}.kt`; `core/usage/{LaunchHistoryStore,Frecency}.kt`; `core/util/LumaLog.kt`; `backup/{BackupCodec,MiniJson}.kt`; `res/xml/{backup_rules,data_extraction_rules}.xml` |
| Wallpaper, icons & diagnostics | `wallpaper/{WallpaperActivity,WallpaperImageStore,WallpaperCatalog}.kt`; `ui/glass/LumaGlassNoise.kt`; `ui/theme/{LumaThemeManager,WallpaperPaletteExtractor}.kt`; `icons/{IconPackManager,LivingIconCatalog}.kt`; `diagnostics/{DiagnosticsStore,DiagnosticsRepository}.kt`; `optimizer/Optimizer.kt`; `intelligence/{IntelligenceEngine,Samplers}.kt` |
| User-facing strings & docs | `res/values/{strings,strings_v2,strings_shade,strings_wallpaper_music,strings_premium,widget_builtin_strings}.xml`; `PRIVACY_POLICY_DRAFT.md`; `CHANGELOG.md`; `docs/{VAULT,VAULT_THREAT_MODEL,ACCESSIBILITY_DISCLOSURE,WIDGET_SYSTEM_AUDIT}.md` |

---

## 3. Key technical facts verified for v1.7.0 → published in `index.html`

| Technical fact in v1.7.0 (`42f2108`) | Source evidence | Policy section |
|---|---|---|
| **Single network call in entire app**: `HttpsURLConnection` HTTPS `GET https://api.open-meteo.com/v1/forecast?latitude=<lat>&longitude=<lon>&current=temperature_2m,weather_code&temperature_unit=celsius`, 5 s connect/read timeouts, redirects disabled, 8 KiB response cap, scheduled (`JOB_ID = 62481`, ~30 min) only while ≥1 Weather widget has manual coordinates | `WeatherRefreshJob.kt:33-138`; whole-tree grep confirms zero other HTTP/socket/WebView calls (only `https://www.example.com` intent probe in `DefaultDockResolver.kt`) | Lede, §2, §3, §9, §14, §15 |
| **Zero GPS/location permissions**: Weather uses manual decimal coordinates (`-90..90`, `-180..180`); Quick Controls reads only boolean `LocationManager.isLocationEnabled` | `AndroidManifest.xml`; `WidgetSettingsActivity.kt`; `BuiltinWidgetSettings.kt`; `DeviceControls.kt:460-476` | Lede, §2, §8, §9, §15 |
| **Calendar widget (`READ_CALENDAR`)**: reads only `TITLE`, `BEGIN`, `ALL_DAY` of the single next visible (`VISIBLE = 1`), non-canceled event in `[now, now + 7d]`; rendered via `RemoteViews`, never persisted | `CalendarWidgetProvider.kt`; `BuiltinWidgetData.kt:75-128` | §2, §3, §9, §17 |
| **Screen Time widget & initial grid seeding (`PACKAGE_USAGE_STATS`)**: 7-day `queryEvents` (`SCREEN_INTERACTIVE` / `NON_INTERACTIVE` / `DEVICE_SHUTDOWN` / `STARTUP` on API 28+; `queryUsageStats(INTERVAL_DAILY)` on API 26–27) in RAM only; plus one-time 30-day `queryUsageStats(INTERVAL_MONTHLY)` in `DefaultDockResolver` when seeding an empty layout | `ScreenTimeWidgetProvider.kt`; `BuiltinWidgetData.kt:135-256`; `DefaultDockResolver.kt:164-176` | §2, §3, §5, §7, §9, §17 |
| **One notification listener, three surfaces**: `MusicNotificationListener` feeds `NotificationHub` (≤60 notifications, ≤24 messages/card, `VISIBILITY_SECRET` masked, cleared on disconnect), Quick Controls `MediaSessionSource` (active while shade open), and `MusicBridge` (local bitmap / `content://` / `file://` art only — never fetches `http(s)` art URLs) | `MusicWidgetProvider.kt`; `NotificationHub.kt`; `NotificationExtractor.kt`; `MediaSessionSource.kt`; `MusicBridge.kt` | §2, §8, §9, §17 |
| **Focus Protection dual-gate consent**: `FocusAccessibilityService` (`typeWindowStateChanged`, `canRetrieveWindowContent="false"`, `event.packageName` only) refuses to act unless **both** system Accessibility toggle is on **and** `FocusAccessConsent` (`focus_access_consent_*`, stripped from `BackupCodec`) is `GRANTED` via `FocusAccessDisclosureActivity` | `FocusAccessibilityService.kt`; `FocusAccessConsent.kt`; `FocusAccessDisclosureActivity.kt`; `BackupCodec.kt` | §2, §4, §7, §16, §17 |
| **Vault Hidden Apps & `conceal.bin`**: authoritative list lives inside encrypted `meta.bin` (`VaultSettings.hiddenApps`, included in `.lvbk` backups); `no_backup/vault/conceal.bin` (+ `.bak`) mirrors component keys under a dedicated non-exportable Keystore AES-256-GCM key without user-auth gating so cold-boot drawer filtering works pre-unlock; `launch.migrated` stores only `"1:legacy-hidden-apps"` | `VaultConcealment.kt`; `VaultConcealmentStore.kt`; `VaultHiddenAppsActivity.kt`; `HiddenAppMigration.kt` | §2, §4, §6.5, §12, §13 |
| **Two Vault `staging/` scratch cases**: `.m4a` active voice recording (`MediaRecorder`) and `.pdf` active document viewing (`PdfRenderer`), shredded on close and swept on every lock & unlock | `VaultRecorderActivity.kt`; `VaultViewerActivity.kt`; `VaultMedia.kt` (`VaultTransientFiles.createForPdf`); `VaultManager.kt` | §6.4, §6.7, §11, §12 |
| **Vault deletion & auto-lock**: `commitAndScrubPrevious` overwrites `meta.bin.bak` (and shreds `.tmp`/`.bak.bak`) before zeroing ≤8 MiB of `<id>.obj`; leaving a Vault screen conceals immediately while the inactivity timer (`30s`/`1m`/`3m`/`5m`/`10m`, default `3m`) runs unless optional `lockOnLeave` (`false` by default) is enabled | `VaultMetadataStore.kt`; `VaultObjectStore.kt`; `VaultModels.kt`; `VaultLifecycleGuard.kt` | §6.7 |
| **Android backup rules include `shared_prefs/builtin_widgets.xml`, exclude `widget_weather_cache.xml`**: both `backup_rules.xml` and `data_extraction_rules.xml` specify `<include domain="sharedpref" path="."/>`, `<exclude domain="sharedpref" path="widget_weather_cache.xml"/>`, `<include domain="file" path="datastore/"/>` | `res/xml/backup_rules.xml`; `res/xml/data_extraction_rules.xml`; `BuiltinWidgetSettings.kt`; `WeatherCache.kt` | §2, §4, §9, §12, §13 |
| **Hardened component exposure & R8 log stripping**: `WidgetSettingsActivity` validates widget provider ownership (`info.provider.packageName == packageName && info.configure?.className == javaClass.name`); `MusicAccessActivity` and all 10 Vault activities are `exported="false"`; R8 strips `LumaLog.v/d/i` in release builds | `WidgetSettingsActivity.kt:52-68`; `AndroidManifest.xml`; `app/build.gradle.kts`; `app/proguard-rules.pro` | §5, §14, §16 |

---

## 4. Audit findings & discrepancies in `rolexsir-org/lumaospro` @ `42f2108`

### Closed since the v1.5.0 (`316f901`) audit
- **v1.5.0 F-1 (version mismatch)** — **CLOSED:** `app/build.gradle.kts` now sets `versionCode = 170`, `versionName = "1.7.0"` with matching `CHANGELOG.md` entries.
- **v1.5.0 F-4 (`ACCESS_NOTIFICATION_POLICY` missing)** — **CLOSED:** declared in `AndroidManifest.xml:37`.
- **v1.5.0 F-5 (`WRITE_SETTINGS` & `ACCESS_WIFI_STATE` missing)** — **CLOSED:** declared in `AndroidManifest.xml:38,40`.
- **v1.5.0 F-6 (`PACKAGE_USAGE_STATS` missing)** — **CLOSED:** declared in `AndroidManifest.xml:51` and used by `ScreenTimeWidgetProvider` + `DefaultDockResolver`.
- **v1.5.0 F-7a (`sharedpref` backup rule unused)** — **RESOLVED BY USE:** `builtin_widgets.xml` and `widget_weather_cache.xml` now live in `shared_prefs/`, with `widget_weather_cache.xml` explicitly excluded.

### Open findings in `rolexsir-org/lumaospro` v1.7.0 (`42f2108`)

1. **AF-1 · HIGH (Google Play User Data consistency) · Stale pre-1.7.0 in-app disclosure strings & repo draft.**
   Several strings shipped inside `app/src/main/res/values/` were written before v1.7.0 added `WeatherRefreshJob`, `NotificationHub`, `CalendarWidgetProvider` and `ScreenTimeWidgetProvider`:
   - `res/values/strings.xml:194` (`privacy_summary`) still states *"LumaOS Pro has no network permission"* and states notification access *"is used only for media sessions and does not read or store notification contents"*.
   - `res/values/strings.xml:13` (`onboarding_privacy_note`) states *"Nothing leaves your device."* without noting the optional Weather widget's HTTPS request to Open-Meteo.
   - `res/values/strings_shade.xml:95` (`notification_access_disclosure`) states *"LumaOS Pro has no internet permission."*
   - `res/values/strings_wallpaper_music.xml:95` (`music_access_body`) states *"LumaOS Pro only inspects active media sessions — it never reads, logs, or transmits notification text, messages, or app alerts"*, even though granting `MusicNotificationListener` also enables `NotificationHub` in the pull-down shade.
   - `PRIVACY_POLICY_DRAFT.md` in the app repo still reflects v1.5.0 ("8 permissions", "no `INTERNET` permission").
   *Recommendation:* update those four XML strings and `PRIVACY_POLICY_DRAFT.md` in `rolexsir-org/lumaospro` so every in-app summary matches [`index.html`](index.html) word for word before Play review.

2. **AF-2 · MEDIUM (Play Console manifest review) · `WRITE_SECURE_SETTINGS` declared in `app/src/main/AndroidManifest.xml:53`.**
   Added in commit `30533e5` so Robolectric SDK 34 unit tests (`ContextEngineTest`) can write `Settings.Secure` (`enabled_accessibility_services`). Android never grants `signature|privileged|development` permissions to normal Play installs and zero production code writes `Settings.Secure`, **but** shipping `WRITE_SECURE_SETTINGS` in `src/main` rather than `app/src/test/AndroidManifest.xml` (or `src/debug`) can trigger automated Play Console warnings. [`index.html`](index.html) (§3) transparently documents its presence and non-grantable status; moving it to `src/test/AndroidManifest.xml` in the next app commit is recommended.

3. **AF-3 · LOW · Device-to-device transfer database domain mismatch (`data_extraction_rules.xml`).**
   `<device-transfer>` still specifies `<include domain="file" path="databases/" />` (`files/databases/`) instead of `domain="database"`, so `lumaos_launches.db` and `lumaos_diagnostics.db` are likely omitted during D2D setup despite `privacy_summary` mentioning them. [`index.html`](index.html) (§13 `#backup-caveat`) continues to disclose this transparently.

4. **AF-4 · LOW (Privacy note, accurately disclosed) · Manual Weather coordinates in `builtin_widgets.xml` are eligible for Android Auto Backup.**
   Because `backup_rules.xml` and `data_extraction_rules.xml` include `domain="sharedpref" path="."` and exclude only `widget_weather_cache.xml`, per-widget manual latitude/longitude (`<id>.lat`, `<id>.lon`) in `builtin_widgets.xml` can be backed up by Android Auto Backup if enabled on the device. [`index.html`](index.html) (§2, §12, §13) explicitly discloses this. If undesired, move `.lat`/`.lon` to a separate excluded prefs file.

5. **AF-5 · INFO · Unused fields.**
   `VaultBackupSettings.autoBackup` (`VaultModels.kt`) and `VaultManager.PREFS` remain unreferenced in production paths; [`index.html`](index.html) (§6.7) explicitly notes that scheduled automatic Vault backups are not yet implemented.

---

## 5. Complete merged-manifest permission & service-binding matrix (v1.7.0)

| # | Permission / binding | Protection / grant | Source | Verified production usage |
|---|---|---|---|---|
| 1 | `INTERNET` | normal | `AndroidManifest.xml` | `WeatherRefreshJob.kt` HTTPS `GET` to `https://api.open-meteo.com/v1/forecast` only |
| 2 | `ACCESS_NETWORK_STATE` | normal | `AndroidManifest.xml` | `WeatherRefreshJob` network constraint + `DeviceControls` Wi-Fi/cellular transport check |
| 3 | `READ_CALENDAR` | **runtime** | `AndroidManifest.xml` | `CalendarWidgetProvider` -> `BuiltinWidgetData.nextEvent` (7-day window, single next visible event) |
| 4 | `CAMERA` | **runtime** | `AndroidManifest.xml` | `VaultCaptureActivity` private camera & scanner only |
| 5 | `RECORD_AUDIO` | **runtime** | `AndroidManifest.xml` | `VaultRecorderActivity` encrypted voice memos only |
| 6 | `POST_NOTIFICATIONS` | **runtime (API 33+)** | `AndroidManifest.xml` | `ContextAutomation` optional context-switch notifications |
| 7 | `PACKAGE_USAGE_STATS` | **Special Access (Usage Access)** | `AndroidManifest.xml` | `ScreenTimeWidgetProvider` (7-day screen time) + `DefaultDockResolver` (first-run 30-day ranking if already granted) |
| 8 | `WRITE_SETTINGS` | **Special Access (Modify system settings)** | `AndroidManifest.xml` | `DeviceControls` brightness, auto-brightness & rotation lock |
| 9 | `ACCESS_NOTIFICATION_POLICY` | **Special Access (DND)** | `AndroidManifest.xml` | `ContextAutomation` + `DeviceControls` Focus/DND & silent ringer mode |
| 10 | `SET_WALLPAPER` | normal | `AndroidManifest.xml` | `WallpaperActivity` apply to system home, lock, or both |
| 11 | `MODIFY_AUDIO_SETTINGS` | normal | `AndroidManifest.xml` | `DeviceControls` media/ring/notification/alarm volume sliders & ringer mode |
| 12 | `ACCESS_WIFI_STATE` | normal | `AndroidManifest.xml` | `DeviceControls` Wi-Fi enabled state |
| 13 | `CHANGE_WIFI_STATE` (`maxSdkVersion=28`) | normal (API ≤ 28) | `AndroidManifest.xml` | `DeviceControls` direct Wi-Fi toggle on Android 8–9 |
| 14 | `BLUETOOTH` (`maxSdkVersion=30`) | normal (API ≤ 30) | `AndroidManifest.xml` | `DeviceControls` Bluetooth adapter state on Android 8–11 (zero BT permissions on API 31+) |
| 15 | `NFC` | normal | `AndroidManifest.xml` | `DeviceControls` `NfcAdapter.isEnabled` check only |
| 16 | `USE_BIOMETRIC` | normal | `AndroidManifest.xml` | `VaultBiometricGate` `BiometricPrompt` crypto-object unlock |
| 17 | `USE_FINGERPRINT` | normal (legacy) | `AndroidManifest.xml` | Legacy biometric declaration (`UNSUPPORTED_OS` on API 26–27) |
| 18 | `RECEIVE_BOOT_COMPLETED` | normal | `AndroidManifest.xml` | `ContextBootReceiver` reschedules Context alarms on boot/clock/timezone change |
| 19 | `REQUEST_DELETE_PACKAGES` | normal | `AndroidManifest.xml` | `ACTION_DELETE` system uninstall confirmation dialog |
| 20 | `WRITE_SECURE_SETTINGS` | `signature\|privileged\|development` | `AndroidManifest.xml` | Test-only (`30533e5`); never granted on Play installs, zero production writes |
| 21 | `com.lumaos.pro.launcher.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | `signature` (AndroidX) | `androidx.core` AAR | Protects internal dynamic broadcast receivers on API < 33 |
| S1 | `BIND_ACCESSIBILITY_SERVICE` | System Accessibility + in-app `FocusAccessConsent` | `<service FocusAccessibilityService>` | Focus Protection Layer 2 (`typeWindowStateChanged`, `canRetrieveWindowContent="false"`, `event.packageName` only) |
| S2 | `BIND_NOTIFICATION_LISTENER_SERVICE` | System Notification Access | `<service MusicNotificationListener>` | Notification Shade (`NotificationHub`), Quick Controls media card (`MediaSessionSource`), and Music widget (`MusicBridge`) |

---

## 6. Storage & backup map (v1.7.0)

```text
/data/data/com.lumaos.pro.launcher/
  files/datastore/lumaos_settings.preferences_pb   settings, layouts, themes, optical seeds, focus_access_consent_*
                                                   ── Cloud Backup ✅  D2D ✅  JSON export ✅ (whitelisted subset; strips consent & photo refs)
  shared_prefs/builtin_widgets.xml                 widget corner radii + manual Weather lat/lon
                                                   ── Cloud Backup ✅  D2D ✅  JSON export ❌
  shared_prefs/widget_weather_cache.xml            ≤32 Open-Meteo temperature/WMO cache entries
                                                   ── Cloud Backup ❌ (explicitly excluded)  D2D ❌  JSON export ❌
  files/wallpaper_images/<uuid>.img                ≤12 × 12 MB imported wallpaper copies (EXIF preserved)
                                                   ── Cloud Backup ❌  D2D ❌  JSON export ❌
  databases/lumaos_launches.db                     frecency & hourly launch histogram (Luma launches only)
                                                   ── Cloud Backup ❌  D2D ⚠️ (AF-3 domain mismatch)  JSON export ❌
  databases/lumaos_diagnostics.db                  ≤200 optimizer events + ≤30 startup samples
                                                   ── Cloud Backup ❌  D2D ⚠️ (AF-3 domain mismatch)  JSON export ❌
  cache/luma_wp_blur_<hash>.png                    blurred wallpaper derivative for glass surfaces
                                                   ── Cloud Backup ❌  D2D ❌  JSON export ❌
  no_backup/vault/keyring.json                     wrapped VMK (PIN PBKDF2 + Recovery HKDF + optional Keystore Biometric)
  no_backup/vault/guard.json                       Keystore-HMAC-SHA256 attempt counter & lockout deadline (≤15 min)
  no_backup/vault/meta.bin (+ .bak)                AES-256-GCM index (items, folders, settings, Vault Hidden Apps, ≤200 events; .bak scrubbed on delete)
  no_backup/vault/conceal.bin (+ .bak)             Keystore AES-256-GCM boot mirror of Vault Hidden Apps (readable pre-PIN by app UID, opaque off-device)
  no_backup/vault/launch.migrated                  plain one-time marker ("1:legacy-hidden-apps", no app names)
  no_backup/vault/objects/<32-hex>.obj             streaming AES-256-GCM item ciphertexts
  no_backup/vault/staging/                         short-lived .m4a recording & .pdf viewer scratch files, shredded on close + lock/unlock
                                                   ── ALL no_backup/vault/* excluded from Cloud Backup, D2D & JSON export; moves only via encrypted .lvbk
```

---

## 7. Google Play Data Safety & Sensitive Permissions checklist (v1.7.0)

- [ ] **Privacy policy URL:** `https://rolexsir-org.github.io/lumaOS-privacy/`
- [ ] **Account required?** No.
- [ ] **Ads / Analytics / `AD_ID`:** None (`No` to all ad/analytics questions).
- [ ] **Weather widget coordinate transmission (review carefully against Play Console's Location definition):**
  - LumaOS Pro requests **zero** device location permissions (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` absent) and never reads GPS/network location.
  - Only if a user places and configures the optional Weather widget, their **manually typed** decimal latitude/longitude is sent over HTTPS (`TLS`) to `https://api.open-meteo.com/v1/forecast` (`App functionality`, optional, ephemeral on the wire, no user/device ID attached). Verify in Play Console whether user-typed weather coordinates should be declared under Location (Approximate/Precise -> Optional / App functionality / Encrypted in transit) or excluded as non-device-sensor input; §15 of [`index.html`](index.html) states the exact technical facts so neither reading can contradict the policy.
- [ ] **On-device-only data (Not collected / Not shared with third parties by LumaOS Pro):** Installed apps, Calendar next-event preview (`READ_CALENDAR`), Screen Time intervals (`PACKAGE_USAGE_STATS`), Notification Shade & media sessions (`BIND_NOTIFICATION_LISTENER_SERVICE`), Focus Protection foreground package (`BIND_ACCESSIBILITY_SERVICE`), local SQLite launch/diagnostics DBs, and encrypted LumaOS Vault content.
- [ ] **Accessibility Service declaration (`FocusAccessibilityService`):** User-initiated Focus Protection Layer 2; `typeWindowStateChanged` only; `canRetrieveWindowContent="false"`; reads `event.packageName` only; gated by prominent in-app `FocusAccessDisclosureActivity` (`Agree` / `Decline` / `Withdraw consent`) before opening Android Settings.
- [ ] **Notification Listener declaration (`MusicNotificationListener`):** Powers pull-down Notification Shade, Quick Controls Now Playing card, and Music widget; RAM-only (≤60 notifications), never written to disk or transmitted. *(Ensure AF-1 string updates ship in the APK before submitting video/screenshots!)*

---

## 8. Mechanical verification of `index.html`

| Check | Result |
|---|---|
| HTML5 tag balance / void-element-aware parse | **0 errors**, 0 unclosed tags |
| Internal `#anchor` integrity | **103** internal links across **46** unique IDs, **0 broken** |
| Duplicate `id` attributes | **0** |
| `aria-labelledby` resolution | **100% resolved** (0 broken) |
| Heading hierarchy (`h1` → `h2` → `h3`) | **0 skipped levels** |
| Scripts / event handlers | **0** `<script>` tags, **0** `on*=` attributes |
| External assets / CDNs / trackers | **0** (system font stacks + inline CSS only; sole `https://` attribute is `<link rel="canonical">`) |
| Unfinished placeholders (`TODO`, `TBD`, `FIXME`, `{{}}`) | **0** |
| Stale v1.5.0 claims (`no INTERNET permission`, `no calendar`, `no usage-stats`, `eight permissions`, `only plaintext`) | **0 remaining** |
| Payload size | **151,465 bytes** raw / **43,631 bytes** gzipped (single self-contained HTML file) |
