# Privacy verification report — 1.8 publication hold

**Status: NOT VERIFIED FOR RELEASE. Do not publish the draft as the 1.8 policy yet.** The available default-branch source was reviewed on 29 November 2026 at [`rolexsir-org/lumaospro@27fedce28340fb0878825a6721023a7d76f8e0fb`](https://github.com/rolexsir-org/lumaospro/tree/27fedce28340fb0878825a6721023a7d76f8e0fb). Its `app/build.gradle.kts` identifies the package as `com.lumaos.pro.launcher`, but sets `versionCode = 170` and `versionName = "1.7.0"`. No GitHub release or tag identifies a 1.8 build. This is a source audit, **not** evidence that this commit is the shipped 1.8 artifact.

[POLICY-1.8-DRAFT.md](POLICY-1.8-DRAFT.md) is a clean replacement drafted from this source. `index.html` is deliberately unchanged, so this branch does not publish the unverified draft. The existing public policy has obsolete Focus and weather claims for the reviewed source and needs replacement when the release is verified; it must not be treated as verified for 1.8. The official URL remains `https://rolexsir-org.github.io/lumaOS-privacy/`.

## Confirmed in the reviewed source

Paths below are relative to `app/src/main/` unless otherwise stated. These observations are limited to the specified commit and do not establish production runtime behavior or a shipped release's contents.

| Practice | Evidence |
|---|---|
| Launcher app metadata, layouts, preferences, launch history and local diagnostics | `java/com/lumaos/pro/launcher/core/apps/AppRepository.kt`, `core/prefs/LumaPrefs.kt`, `core/usage/LaunchHistoryStore.kt`, `diagnostics/DiagnosticsStore.kt` |
| Calendar widget reads the title, start and all-day status of the next visible event; Screen Time reads usage events when access is granted. Initial layout seeding may query monthly usage stats if available. | `widgets/builtin/BuiltinWidgetData.kt`, `widgets/builtin/WidgetSettingsActivity.kt`, `core/apps/DefaultDockResolver.kt` |
| Notification listener reads notification content for the shade; notifications are held in memory. The same listener supports music and media controls. Widget display involves Android's host. | `notifications/NotificationExtractor.kt`, `notifications/NotificationHub.kt`, `widgets/music/MusicWidgetProvider.kt`, `widgets/music/MusicBridge.kt`, `controls/MediaSessionSource.kt` |
| Focus sessions, schedules, reminders, history and per-mode configuration are stored in DataStore. Work/Study launcher-level launch pause is not system-wide. No accessibility service is declared; the optional summary queries app usage events on demand. | `focus/FocusSessionManager.kt`, `focus/FocusUsageAccess.kt`, `context/ContextEngine.kt`, `launcher/home/FocusRestrictionView.kt`, `AndroidManifest.xml`, `docs/FOCUS_PROTECTION.md` at repository root |
| Vault objects and metadata use AES-GCM; PIN/recovery wrappers and optional Android Keystore biometric protection are implemented. Private plaintext scratch files can exist for recording and PDF viewing; cleanup is best-effort. Exported individual items are ordinary files. | `vault/core/VaultCrypto.kt`, `VaultStreamAead.kt`, `VaultKeyring.kt`, `VaultPaths.kt`, `vault/platform/VaultManager.kt`, `VaultMedia.kt`, `vault/ui/VaultScreenActivity.kt` |
| Vault lives in `noBackupFilesDir`. Eligible shared preferences and DataStore, including Focus state and weather coordinates, are included in Android backup rules. Manual launcher export carries a selected subset; a separate Vault backup is user-initiated. The device-transfer rules specify `file` domain for `databases/`, not the `database` domain, so database transfer cannot be assumed. | `vault/platform/VaultManager.kt`, `res/xml/backup_rules.xml`, `res/xml/data_extraction_rules.xml`, `backup/BackupCodec.kt`, `vault/core/VaultBackup.kt` |
| The app launches Android speech recognition and receives returned text; the recognition provider may process audio externally. Search, widgets, pickers and exports can involve separately governed components. | `launcher/HomeActivity.kt`, `widgets/WidgetHostController.kt`, `vault/ui/VaultScreenActivity.kt` |
| The sole direct HTTP endpoint found in app Kotlin source is Open-Meteo's forecast endpoint in `WeatherRefreshJob.kt`. Both job scheduling and fetch reject non-debug builds; the release widget reports weather unavailable. Debug builds can send manually entered latitude and longitude over HTTPS. The `example.com` URI in `DefaultDockResolver.kt` is an intent-resolution probe, not an HTTP request. | `widgets/builtin/WeatherRefreshJob.kt`, `widgets/builtin/BuiltinWidgetSettings.kt`, `core/apps/DefaultDockResolver.kt`; static search for URLs, HTTP clients, sockets and WebViews in `app/src/main` |
| The direct production dependencies declared are AndroidX, Compose, DataStore and Kotlin coroutines; no advertising or analytics SDK is declared. No account or developer-server integration was identified in the app source reviewed. | `app/build.gradle.kts`, `gradle/libs.versions.toml`, source search |

## Manifest and permission inventory

The following are declared in the **main source manifest**, not independently verified in a merged 1.8 release manifest. Runtime requests were checked in `WidgetSettingsActivity.kt`, `VaultCaptureActivity.kt`, `VaultRecorderActivity.kt` and `SettingsActivity.kt`; special access routes were checked in `FocusProtectionSection.kt`, `NotificationAccess.kt`, `MusicAccessActivity.kt` and `DeviceControls.kt`.

| Declaration | Purpose / grant |
|---|---|
| `READ_CALENDAR` | Runtime grant for Calendar widget. |
| `CAMERA`, `RECORD_AUDIO` | Runtime grants for Vault camera/scanner and recorder. |
| `POST_NOTIFICATIONS` | Runtime grant on Android 13+ for optional context alerts and Focus reminders. |
| `PACKAGE_USAGE_STATS` | Special Usage Access for widgets and Focus summary; initial layout ranking can use it if already granted. |
| `BIND_NOTIFICATION_LISTENER_SERVICE` | System binding for the notification listener; user grants Notification Access. Not a normal runtime permission. |
| `WRITE_SETTINGS` | Special access for supported system controls such as brightness and rotation. |
| `ACCESS_NOTIFICATION_POLICY` | Special Do Not Disturb access for supported sound/context controls. |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Network capability and connectivity state; release weather transport is disabled in reviewed source. |
| `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE` (up to API 28), `BLUETOOTH` (up to API 30), `NFC` | Device-control state or legacy controls. |
| `MODIFY_AUDIO_SETTINGS`, `SET_WALLPAPER` | Sound and user-selected wallpaper controls. |
| `USE_BIOMETRIC`, `USE_FINGERPRINT` | Android biometric authentication. |
| `RECEIVE_BOOT_COMPLETED`, `REQUEST_DELETE_PACKAGES` | Reschedule alarms on reboot; invoke Android's user-confirmed uninstall flow. |
| `WRITE_SECURE_SETTINGS` | Protected declaration; ordinary Play installations cannot normally obtain it. No app source use found. |

No location, contacts, call-log, SMS or broad media-library permission is declared in the main manifest. No `BIND_ACCESSIBILITY_SERVICE` service declaration is present. Transitive manifests may add declarations: inspect the actual merged release manifest before finalizing this inventory.

## Claims and release facts not verified

1. **Shipped 1.8 identity and equivalence:** no 1.8 source revision, signed APK/AAB, release tag, or Play-distributed artifact was available. All draft statements require comparison with the exact 1.8 release and its configuration.
2. **Merged manifest and full dependency graph:** only the main manifest, source build declarations and version catalog were reviewed; a current 1.8 merged manifest and resolved transitive release dependencies were not obtained. No physical-device permission or runtime tests were performed.
3. **Actual network traffic:** static source inspection is not a packet capture. Verify the release artifact, library behavior and observed destinations on device, including weather behavior. Providers may receive network metadata and apply their own retention policies.
4. **Backups and deletion:** Android cloud backup and device-to-device behavior depend on OS, OEM and settings; a device test was not performed. Secure physical erasure, provider deletion and the extent of data retained by external apps cannot be guaranteed.
5. **Children and contact:** target-audience/age declarations, the current Play listing and its working developer contact were not independently verified. The draft does not claim a particular target audience or age threshold. Confirm the contact and age disclosures before publishing.
6. **Security and legal compliance:** source shows implemented mechanisms, not an independent security certification or guarantee; jurisdiction-specific rights and Play Data Safety declarations need owner/legal review.
7. **In-app disclosures:** `res/values/strings.xml` still says the app has no Internet permission and notification access is only for media sessions. Both conflict with the reviewed manifest and notification code. Correct and verify the shipped app disclosures separately; this repository update does not change app functionality.

## Before publication

- Obtain the exact 1.8 source revision and signed release artifact and confirm package, version and provenance.
- Compare all draft claims with that revision, resolved release dependencies and merged manifest; inspect the artifact for accessibility services and runtime permission requests.
- Test Focus, Vault, backups, permission flows and release network destinations on a device; reconcile Play Data Safety and in-app disclosures.
- Confirm the privacy contact and children's disclosures. Only then replace `index.html` at the existing URL with the verified final policy, removing the draft-only warning and checking links and rendering. Do not publish this draft merely because it is present on the working branch.
