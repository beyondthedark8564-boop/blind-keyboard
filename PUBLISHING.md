# Publishing a new build

Every build is one GitHub release on this repository. The two asset names never change, so the
download links never change and nothing has to be re-sent to anyone.

## Steps

1. Build the APK: `bash build.sh` in the project folder. It needs JDK 11, Android build-tools 34
   and the platform 34 `android.jar` (see BUILDING.md). Output: `build/BlindKeyboard_1.0_universal.apk`.
2. Raise `android:versionCode` in `app/src/main/AndroidManifest.xml` and `--version-code` in
   `build.sh`. `versionName` stays `1.0` - that is the user's rule.
3. Note the file's exact size, MD5 and SHA-256.
4. Create a release: tag `v1.0.<versionCode>`, title `Blind Keyboard 1.0 (build N)`.
5. Attach exactly two files, with exactly these names:
   - `BlindKeyboard.apk`
   - `update.json`
6. Publish the release. That is all - the links below now serve the new build.

## Links that never change

- APK: https://github.com/beyondthedark8564-boop/blind-keyboard/releases/latest/download/BlindKeyboard.apk
- Manifest: https://github.com/beyondthedark8564-boop/blind-keyboard/releases/latest/download/update.json

## update.json

The app reads this to decide whether a newer build exists. Same field names as Smart Eloquence,
plus a SHA-256 the app checks after downloading.

```json
{
  "versionCode": 9,
  "versionName": "1.0",
  "apkUrl": "https://github.com/beyondthedark8564-boop/blind-keyboard/releases/latest/download/BlindKeyboard.apk",
  "size_bytes": 132176,
  "md5": "...",
  "sha256": "...",
  "notes": ["one line per change"],
  "whats_new": ["same lines; what the What's New button shows"],
  "updated": "2026-12-26"
}
```

`apk_url` is accepted as a spelling of `apkUrl`. `whats_new` is preferred over `notes` if both
are present.

## Never publish

`release.jks` and `keystore-password.txt` stay out of this repository. A release key in a public
repo would let anyone sign an update that installs as this app. Keep this repo source and
release assets only.
