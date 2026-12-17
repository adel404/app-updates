# متجر البحر — app store and over-the-air updates

Public store and OTA update host for Adel's Android apps, without Google Play.
Nothing here is secret: the store pages are public, and installed apps read the version files to check for updates.

- Store: https://adel404.github.io/app-updates/
- Repository: https://github.com/adel404/app-updates

## URLs for one app

Replace `<app>` with the app id (lowercase letters and digits, e.g. `tasbihana`):

| What | URL |
| --- | --- |
| App page | `https://adel404.github.io/app-updates/app.html?id=<app>` |
| Release history | `https://adel404.github.io/app-updates/releases.html?id=<app>` |
| Version JSON (read by the app) | `https://adel404.github.io/app-updates/apps/<app>/version.json` |
| APK | `https://adel404.github.io/app-updates/apps/<app>/<app>.apk` |

Raw fallback if GitHub Pages is ever unavailable (same files, same branch):

- `https://raw.githubusercontent.com/adel404/app-updates/main/apps/<app>/version.json`
- `https://raw.githubusercontent.com/adel404/app-updates/main/apps/<app>/<app>.apk`

The APK file name never changes: a new release overwrites it, so the URL inside an app never changes.
The version JSON always describes whatever APK sits at that URL.

## How the store is built

Every app owns a folder. Adding an app means adding files, not touching code:

```
apps/
  index.json          the list of app ids the store shows
  <app>/
    app.json          display data: name, description, category, developer, icon, downloads
    version.json      the current version, read by the app itself
    releases.json     version history, shown on the release page
    <app>.apk         the current APK
    icon.png          the app icon (or any file named in app.json "icon")
  _template/          copy this folder to start a new app
_selftest/
  probe.apk           not an app: a small zip that checks .apk files are served publicly
assets/               store styles and logic (style.css, store.js)
index.html            store home: search, categories, sorting
app.html              one app page
releases.html         release history for one app
developer.html        every app from one developer
.nojekyll             tells GitHub Pages to serve files as they are
```

### Adding an app

1. Copy `apps/_template/` to `apps/<app>/`.
2. Fill `app.json` (name, description, category, developer, downloads).
3. Fill `version.json` with the real version numbers, the APK size and its SHA-256.
4. Put the first release in `releases.json`.
5. Upload the APK as `apps/<app>/<app>.apk` and the icon as `apps/<app>/icon.png`.
6. Add the app id to `apps/index.json`.
7. Wait about a minute for Pages to rebuild, and up to 10 minutes for the CDN cache to expire.

### Publishing a new version

1. Upload the new APK over `apps/<app>/<app>.apk`.
2. Update `apps/<app>/version.json`: `versionCode`, `versionName`, `apkSizeBytes`, `sha256`, `releaseNotes`, `publishedAt`.
3. Add the same entry to the top of `releases.json` (leave `apkUrl` out if you did not keep that version's APK).
4. Update `downloads` in `app.json` if you are tracking it by hand.

```bash
stat -c %s myapp.apk
sha256sum myapp.apk
```

## version.json fields

| Field | Meaning |
| --- | --- |
| `app` | App id, must match the folder name. |
| `displayName` | Name used when `app.json` is missing. |
| `versionCode` | Integer, must go up with every release. The app compares this with its own versionCode. |
| `versionName` | Human readable version, e.g. `1.2.0`. |
| `minSupportedVersionCode` | Optional: below this installed version the app should force the update. |
| `mandatory` | Optional: `true` means the app should not let the user skip the update. |
| `apkUrl` | Absolute or site-relative URL of the APK. |
| `apkSizeBytes` | Size of the APK, used by the store and for a download progress bar. |
| `sha256` | SHA-256 of the APK, so the app can refuse a corrupted or swapped download. |
| `releaseNotes` | Short text shown in the update dialog and on the app page. |
| `publishedAt` | ISO-8601 UTC timestamp. |
| `placeholder` | `true` only on stub files that carry no real release. Never set it on a real one. |

A file with `versionCode` 0 is a stub: no app should offer an update from it.

## app.json fields

| Field | Meaning |
| --- | --- |
| `id` | App id, must match the folder name. |
| `name` | Name shown in the store. |
| `description` | Two lines, shown on the card and on the app page. |
| `category` | One word, becomes a filter chip on the home page. |
| `developer` | Display name of the developer. |
| `developerId` | Short slug for the developer page, e.g. `adel`. |
| `icon` | File name inside the app folder, default `icon.png`. |
| `downloads` | Optional number used by the "most downloaded" sort. Set it by hand, or later from a counter. |
| `hidden` | `true` keeps the app out of the store listing while its page still works. |
| `section` | `bahr` for Adel's own apps (gold identity, shown first), `picks` for curated open-source apps. Missing means `bahr`. |
| `license` | Open-source apps only: the license name, e.g. `GPL-3.0-or-later`. Shown on the card and on the app page. |
| `source` | Open-source apps only: link to the source code. |
| `website` | Official page of the project. Shown on the app page. |
| `fdroid` | The app's F-Droid page, used when there is no other official page. |
| `antiFeatures` | Optional list copied from F-Droid (e.g. `NonFreeNet`), kept for reference. |
| `apkUpstream` | Where the APK came from before it was hosted here (e.g. the F-Droid download URL). |

## The two store sections

The home page has a section switcher above the categories:

- **برامج البحر** — Adel's own apps. Gold card identity, a `من البحر` badge, and they always come first in the "الكل" view. The section shows a friendly empty state until the first app lands there.
- **برامج هتفيدك** — curated open-source apps. Each card carries a `مفتوح المصدر` badge and its license, and each app page shows the original developer, the license, the official page and the source code link.

An app joins a section only through its `app.json` `section` field; nothing in the code changes when apps are added.

## Scale

The home page reads `apps/index.json`, then one small `app.json` per app with a concurrency cap of 8, renders the cards, then fills in the version badges. That keeps 50+ apps fast: no single large catalogue file to download, and no code change when an app is added. Each app is two or three small JSON files plus its APK.

## Limits worth knowing

- A single file in a repository must stay under 100 MB (keep APKs under 50 MB), and a GitHub Pages site is limited to 1 GB.
- Pages serves through a CDN with a 10 minute cache, so a fresh publish can take up to 10 minutes to show everywhere.
- Only the current APK is kept unless old versions are also uploaded to `apps/<app>/releases/`.
- The `downloads` number is manual. Real per-download counting needs a small counter service (for example a Cloudflare Worker in front of the APK URL).

## Custom domain (apps.bahr.today)

Not configured yet. To do it: in the DNS panel of `bahr.today` (the domain uses Name.com name servers), add

```
Type: CNAME   Host: apps   Value: adel404.github.io   TTL: default
```

Then a `CNAME` file containing `apps.bahr.today` is added to this repository and "Enforce HTTPS" is enabled in the Pages settings. Nothing on the domain should change before that.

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

Compare `versionCode` with `BuildConfig.VERSION_CODE` (or `packageManager.getPackageInfo(...).longVersionCode`), and when it is larger, show the dialog and hand `apkUrl` to a download manager. Android also needs `<uses-permission android:name="android.permission.INTERNET" />` and, to launch the installer, `FileProvider` plus `ACTION_VIEW` with `application/vnd.android.package-archive`.
