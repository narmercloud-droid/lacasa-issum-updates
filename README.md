# lacasa-issum-updates

Update server for the La Casa Issum kitchen terminal.

## How auto-update works

1. App reads [`latest.json`](https://raw.githubusercontent.com/narmercloud-droid/lacasa-issum-updates/main/latest.json)
2. If `versionCode` is newer than the installed app, it downloads the APK
3. Android shows the install screen once (tap Install) Ã¢â‚¬â€ no PC/USB needed

**First time only:** install a **release-signed** build. Debug-signed installs cannot update over a release-signed APK without uninstalling first.

## Publish a new version

From `La Casa Issum/terminal-ui` (requires `android/keystore.properties` + release JKS):

```powershell
powershell -ExecutionPolicy Bypass -File scripts/publish-update.ps1 -Push
```

## Latest release

| Field | Value |
|-------|-------|
| Version | **1.6.75** (tag `v1.6.75`) |
| Manifest | [latest.json](https://raw.githubusercontent.com/narmercloud-droid/lacasa-issum-updates/main/latest.json) |

Package: `de.lacasa.terminal`
