# app-updates

Public host for over-the-air (OTA) updates of Adel's Android apps, without Google Play.
Every app gets a stable, public, no-authentication URL for its version file and its APK.
Nothing here is secret: these files are meant to be read by any installed copy of the app.

## URLs for one app

Replace `<app>` with the app id (lowercase, letters and digits, e.g. `tasbihana`):

| What | URL |
| --- | --- |
| Version JSON | `https://adel404.github.io/app-updates/apps/<app>/version.json` |
| APK | `https://adel404.github.io/app-updates/apps/<app>/<app>.apk` |

Raw fallback, if GitHub Pages is ever unavailable (same files, same branch):

- `https://raw.githubusercontent.com/adel404/app-updates/main/apps/<app>/version.json`
- `https://raw.githubusercontent.com/adel404/app-updates/main/apps/<app>/<app>.apk`

The APK file name never changes: a new release overwrites it, so the URL in an app
never needs to change. The version JSON always describes whatever APK is at that URL.

## Layout

```
apps/
  <app>/
    version.json      current version of this app
    <app>.apk         current APK of this app
  _template/
    version.json      copy this when adding a new app
  _selftest/
    probe.apk         not an app: a small zip used to check the hosting path serves binaries
  index.html          the page at the root of the Pages site; add a row per app
  .nojekyll           tells GitHub Pages to serve files as they are (needed for _template and _selftest)
```

To add an app: create `apps/<app>/`, copy `apps/_template/version.json` into it, upload the
APK as `apps/<app>/<app>.apk`.

## version.json fields

| Field | Meaning |
| --- | --- |
| `app` | App id, must match the folder name. |
| `displayName` | Name shown to the user. |
| `versionCode` | Integer, must go up with every release. The app compares this with its own versionCode. |
| `versionName` | Human readable version, e.g. `1.2.0`. |
| `minSupportedVersionCode` | Optional: below this installed version the app should force the update. |
| `mandatory` | Optional: `true` means the app should not let the user skip the update. |
| `apkUrl` | Absolute URL of the APK. |
| `apkSizeBytes` | Size of the APK, for a progress bar and a sanity check. |
| `sha256` | SHA-256 of the APK file, so the app can refuse a corrupted or swapped download. |
| `releaseNotes` | Short text shown in the update dialog. |
| `publishedAt` | ISO-8601 UTC timestamp. |
| `placeholder` | `true` only on stub files that carry no real release. Never set it on a real one. |

A file with `versionCode` 0 is a stub: no app should offer an update from it.

## Publishing a new version

1. Upload the new APK as `apps/<app>/<app>.apk`, replacing the old one.
2. Update `apps/<app>/version.json`: `versionCode`, `versionName`, `apkSizeBytes`, `sha256`, `releaseNotes`, `publishedAt`. Remove `placeholder` if it is there.
3. Wait about a minute for GitHub Pages to rebuild, and up to 10 minutes for the CDN cache to expire.

Get the size and hash:

```bash
stat -c %s myapp.apk
sha256sum myapp.apk
```

Limits: a single file in a repository must stay under 100 MB (keep APKs under 50 MB), and a
GitHub Pages site is limited to 1 GB. Old APKs are not kept, only the current one.

## App side check (Kotlin)

```kotlin
data class UpdateInfo(
    val versionCode: Int, val versionName: String, val apkUrl: String,
    val apkSizeBytes: Long = 0, val sha256: String = "", val releaseNotes: String = "",
    val mandatory: Boolean = false, val minSupportedVersionCode: Int = 0
)

// Call off the main thread (e.g. Dispatchers.IO).
fun checkForUpdate(appId: String): UpdateInfo? {
    val url = "https://adel404.github.io/app-updates/apps/$appId/version.json"
    val json = java.net.URL(url).openConnection().apply {
        connectTimeout = 10_000
        readTimeout = 10_000
        setRequestProperty("Cache-Control", "no-cache")
    }.getInputStream().bufferedReader().use { it.readText() }
    val o = org.json.JSONObject(json)
    if (o.optInt("versionCode", 0) <= 0) return null      // stub file
    return UpdateInfo(
        versionCode = o.getInt("versionCode"),
        versionName = o.getString("versionName"),
        apkUrl = o.getString("apkUrl"),
        apkSizeBytes = o.optLong("apkSizeBytes", 0),
        sha256 = o.optString("sha256", ""),
        releaseNotes = o.optString("releaseNotes", ""),
        mandatory = o.optBoolean("mandatory", false),
        minSupportedVersionCode = o.optInt("minSupportedVersionCode", 0)
    )
}
```

Compare `versionCode` with `BuildConfig.VERSION_CODE` (or `packageManager.getPackageInfo(...).longVersionCode`),
and when it is larger, show the dialog and hand `apkUrl` to a download manager. Android also needs
`<uses-permission android:name="android.permission.INTERNET" />` and, to launch the installer,
`FileProvider` plus `ACTION_VIEW` with `application/vnd.android.package-archive`.
