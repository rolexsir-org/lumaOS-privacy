# LumaOS Pro Privacy Policy

**Policy version:** 1.8  
**Effective date:** 30 November 2026  
**App:** LumaOS Pro (`com.lumaos.pro.launcher`)

> **Unpublished draft:** This text is based on the available app source, not a verified 1.8 release artifact. See [AUDIT-REPORT.md](AUDIT-REPORT.md) before publication.

## Information processed on your device

LumaOS Pro uses information on your device to provide its launcher and optional features. This can include installed app names, icons and identifiers; home-screen layouts, settings, themes and imported wallpapers; launcher-generated app launch history and diagnostic records; and Focus Protection settings, sessions and history.

If you enable the corresponding features and grant access, the app can also read calendar event details for the Calendar widget, Android usage history for the Screen Time widget and Focus usage summary, and notifications and media-session details for the notification shade and music controls. Notification access can expose notification titles, text and message content from other apps, not just music information. The shade processes these to display notifications; its notification data is held in memory. Widget hosts and Android may retain displayed widget information independently.

The app does not request contacts, call-log, SMS or device-location permissions. The app's source contains no developer account system, advertising or analytics SDK. These statements do not describe data independently collected by Android or other apps you choose to use.

## Information sent outside your device

Android backup may copy eligible app settings, layouts, Focus data and manually entered weather coordinates to your backup provider or another device, depending on your settings and Android's backup and transfer behavior. A settings export or Vault backup is saved wherever you choose; a cloud provider selected in the system picker may receive it.

If you use voice commands, Android passes audio to the speech-recognition app on your device. That provider may process audio locally or remotely under its own policy and returns recognized text to LumaOS Pro. If you search outside the launcher, open another app, use a third-party widget, or choose a file provider, the selected service may process the information you provide to it under its own policy.

The app declares Internet access. In the release configuration represented by the available source, weather fetching is disabled; the optional Weather widget can store manually entered coordinates locally but does not fetch forecasts. The app does not request device location for this feature.

## Permissions and access

Some permissions are granted by Android automatically; others require your permission or a choice in Android settings. You can decline optional access or revoke it in Android settings, though the related feature may stop working.

- **Calendar:** read the next visible event for the Calendar widget.
- **Usage Access:** show screen-time information and an optional Focus usage summary; when already granted, usage history can also help select apps for an initial home layout.
- **Notification Access:** display and manage notifications in the launcher shade and provide media controls and the Music widget. Android grants the listener access to notifications from other apps.
- **Camera and microphone:** use the Vault's private camera, scanner and voice recorder when requested.
- **Notifications:** post optional Focus reminders and context alerts.
- **Modify system settings and Do Not Disturb access:** support applicable brightness, rotation, sound and Focus or context controls.
- **Biometrics:** optionally unlock the Vault using Android's biometric prompt.
- **Other declared permissions:** Internet and network state; Wi-Fi, legacy Bluetooth and NFC state; sound controls; wallpaper changes; reboot scheduling; and user-confirmed app uninstall. The manifest also declares a protected secure-settings permission, which ordinary Play-installed apps cannot normally use.

## Vault and Focus Protection

Vault stores its content and metadata in app-private storage using encryption, with PIN and recovery-key protection and optional biometric unlock. Some operations, including recording audio and viewing PDFs, use temporary unencrypted files in private storage; the app attempts to delete them after use and during Vault lock or unlock. Deletion cannot guarantee physical erasure on every device. Vault content is excluded from Android backup, but you can create a separate encrypted Vault backup or export individual items. Exported items are ordinary files outside the Vault and may be accessible to other apps or providers. Keep your PIN and recovery key safe; losing access to them may make your Vault content unrecoverable. Hidden Apps hides selected entries within the launcher, not from Android or other apps.

Focus Protection provides sessions, schedules, optional reminders and history. For Work and Study, its optional launch pause can interrupt a selected app launch initiated through LumaOS Pro. It does not block launches from notifications, Recents, other apps or other launchers. Focus Protection does not use an accessibility service or monitor the foreground app. Its optional usage summary reads Android usage history only when enabled and Usage Access is granted; it does not block apps.

## Retention and deletion

Settings and local records remain on the device until you change or delete them, clear app storage or uninstall the app. Clear app storage or uninstalling removes app-private data, including the Vault; make any needed backups first. Copies you export, original files imported into the Vault, system wallpapers, Android backups and data held by other providers may remain separately and must be managed there. Android backup and device-transfer behavior can vary by device and settings.

## Children’s privacy

Parents and guardians can manage device permissions, app storage and any backups. If you believe information about a child has been provided to the developer through a support request, contact the developer using the channel below.

## Security, rights and contact

The app uses Android's app-private storage and Vault protections described above. No security measure or deletion method is absolute, particularly on a compromised device or after an export.

Depending on where you live, you may have rights to request access to, correction or deletion of personal information, or to object to or restrict certain processing. You can manage much of the app's data directly on your device. For privacy questions or requests, contact the developer using the **Developer contact** on the LumaOS Pro Google Play listing. Other services handle requests about their own processing under their policies.

The official policy URL is https://rolexsir-org.github.io/lumaOS-privacy/.
