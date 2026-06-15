# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MoeViewerR is a subscription-based manga/booru image reader for Android (Kotlin/Java, min SDK 22, target SDK 30). Users add subscription packages (`.zip` files of JSON site rules) and browse/search image galleries from sites like Exhentai, Yande.re, and SankakuComplex.

## Build Commands

```bash
# Debug build
./gradlew assembleDebug

# Release build (minify disabled)
./gradlew assembleRelease

# Install to connected device/emulator
./gradlew installDebug

# Run unit tests
./gradlew test

# Run instrumented tests (requires connected device/emulator)
./gradlew connectedAndroidTest

# Run a single unit test class
./gradlew test --tests "com.tsukiseele.moeviewerr.ExampleUnitTest"
```

## Architecture

### Two Internal Packages

The source tree contains two distinct logical packages under `app/src/main/java/`:

1. **`com.tsukiseele.moeviewerr`** — The Android app itself
2. **`com.tsukiseele.sakurawler`** — An embedded web-scraping framework (site rules engine)
3. **`com.tsukiseele.koradownload`** — An embedded download manager (Java)

These are not separate Gradle modules; they live in the single `:app` module.

### Sakurawler (Rules Engine)

The crawler framework decouples the app from hard-coded site logic. Sites are defined as JSON files that map to `Site` objects (`sakurawler/model/Site.kt`). Each site has:

- `homeSection` / `searchSection` / `extraSections` — `Section` objects that contain `indexUrl` (template with `{page:}` and `{keywords:}` placeholders) and CSS/regex selectors
- `requestHeaders` — per-site HTTP headers (e.g. cookies for authenticated sites)
- `flag` — capability flags like `flagStateAbroad`, `flagStateOk`, `loadJs`, `debug`

`SiteManager` (singleton) scans `Config.DIR_SITE_PACK` at startup for `.json` files and `.zip` packs, deserializes them via Gson, and groups them by `site.type` into a `Map<String, List<Site>>`.

`BaseCrawler` is the abstract base for executing a request. It resolves page/keyword URL placeholders, fires the HTTP request via `HttpUtil`, and passes HTML to `HtmlParser` (JSoup-based). Subclass it to override `request()` for JS-rendered pages.

### App Layer

**Entry flow:** `LaunchActivity` (splash + permission check) → `MainActivity`

`MainActivity` hosts:
- A `DrawerLayout` with a left navigation drawer and a right `DrawerRightTreeAdapter` that renders `SiteManager.getSiteMap()` as a collapsible tree
- A `SiteContainerFragment` which manages a `ViewPager` of `SitePagerFragment` tabs

**Fragment hierarchy:**
- `BaseFragment` → `BaseMainFragment` (navigation-drawer-aware) / `SitePagerFragment` (tabbed, has `onDisplay()`/`onHide()`)
- Concrete fragments: `GalleryFragment`, `CatalogFragment`, `ImageViewPagerFragment`, `FavoriteFragment`, `DownloadFragment`, `SubscribeFragment`, `TagManagerFragment`, `SettingsFragment`

When the user selects a site from the right drawer, `MainActivity.openDefaultSite()` adds a new `GalleryFragment` tab to `SiteContainerFragment`.

### Data Holders

Persistent state lives in JSON files under `Config.DIR_APP_DATA` (external app-specific storage). Each holder is a lazy-loaded singleton that reads/writes JSON via Gson:

| Holder | File | Contents |
|---|---|---|
| `SubscribeHolder` | `subscribe.json` | List of subscribed rule URLs |
| `FavoritesHolder` | `favorites.json` | Favorited `Image` objects |
| `TagHolder` | `tags.json` | User-defined tags |
| `PreferenceHolder` | SharedPreferences | App settings |

`Config.init(context)` must be called before any holder is accessed; it uses reflection to `mkdirs()` all `File`-typed fields.

### Key Paths (runtime, on device)

```
/sdcard/Android/data/com.tsukiseele.moeviewerr/files/
  rules/          ← site rule .json/.zip files (Config.DIR_SITE_PACK)
  subscribe.json
  tags.json
  favorites.json
  logger/

/sdcard/Pictures/MoeViewerR/  ← downloaded images (Config.DIR_IMAGE_SAVE)
```

### Image Loading

Glide is used throughout for image display. `MoeAppGlideModule` registers the custom Glide module. `GlideCacheUtil` and `BitmapCacheHolder` handle cache inspection and in-memory bitmap caching (LRU).

### Download Service

`DownloadService` is a bound `Service` that wraps `KoraDownload` (Java, in `koradownload/`). Callers bind to it and submit tasks; progress is delivered via callbacks. `DownloadHolder` tracks active/completed downloads in memory.

## Key Conventions

- **Kotlin-first**: new code should be Kotlin. Java remains only in legacy `koradownload/` and `PinchImageView.java`.
- **`kotlin-android-extensions`** is enabled (synthetic view binding via import); `viewBinding` is commented out in `build.gradle` and not yet adopted.
- **`App.context`** provides a static application `Context` used throughout the codebase instead of passing context manually.
- **Site rule JSON** is the primary extension point. To add a new source, create a `.json` file matching the `Site` schema (see `sakurawler/model/Site.kt` and `Section.kt`) and place it in the rules directory or bundle it in a `.zip`.
- **Permissions required at runtime**: `READ_EXTERNAL_STORAGE` and `WRITE_EXTERNAL_STORAGE` are requested in `LaunchActivity` before any file access.
