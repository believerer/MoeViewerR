# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 基本约定

- **全程使用中文**与用户沟通，包括代码注释、提交信息、回复等所有输出。

## 项目概述

MoeViewerR 是一款订阅式 Android 漫画/Booru 图库阅读应用（Kotlin/Java，minSdk 22，targetSdk 30）。用户通过添加订阅包（包含 JSON 站点规则的 `.zip` 文件）来浏览和搜索 Exhentai、Yande.re、SankakuComplex 等图库。

## 构建命令

```bash
# 调试构建
./gradlew assembleDebug

# 正式构建（未开启代码混淆）
./gradlew assembleRelease

# 安装到已连接的设备/模拟器
./gradlew installDebug

# 运行单元测试
./gradlew test

# 运行仪器测试（需要已连接的设备/模拟器）
./gradlew connectedAndroidTest

# 运行单个测试类
./gradlew test --tests "com.tsukiseele.moeviewerr.ExampleUnitTest"
```

## 架构说明

### 三个内嵌包

源码树 `app/src/main/java/` 下包含三个逻辑独立的包，但均位于单一 `:app` Gradle 模块中：

1. **`com.tsukiseele.moeviewerr`** — Android 应用主体
2. **`com.tsukiseele.sakurawler`** — 内嵌的网页抓取框架（站点规则引擎）
3. **`com.tsukiseele.koradownload`** — 内嵌的下载管理器（Java）

### Sakurawler 规则引擎

该框架将应用与硬编码的站点逻辑解耦。站点定义为 JSON 文件，映射为 `Site` 对象（`sakurawler/model/Site.kt`）。每个站点包含：

- `homeSection` / `searchSection` / `extraSections` — `Section` 对象，内含 `indexUrl`（带 `{page:}` 和 `{keywords:}` 占位符的模板 URL）及 CSS/正则选择器
- `requestHeaders` — 各站点的 HTTP 请求头（如认证站点的 Cookie）
- `flag` — 能力标志，如 `flagStateAbroad`、`flagStateOk`、`loadJs`、`debug`

`SiteManager`（单例）在启动时扫描 `Config.DIR_SITE_PACK` 目录下的 `.json` 文件和 `.zip` 规则包，通过 Gson 反序列化后按 `site.type` 分组，存入 `Map<String, List<Site>>`。

`BaseCrawler` 是执行请求的抽象基类。它解析 URL 中的页码/关键词占位符，通过 `HttpUtil` 发起 HTTP 请求，并将 HTML 传给基于 JSoup 的 `HtmlParser`。如需支持 JS 渲染页面，可继承并重写 `request()` 方法。

### 应用层

**启动流程：** `LaunchActivity`（启动图 + 权限检查）→ `MainActivity`

`MainActivity` 包含：
- 一个 `DrawerLayout`，左侧为导航抽屉，右侧为 `DrawerRightTreeAdapter` 渲染的可折叠站点树（数据来自 `SiteManager.getSiteMap()`）
- 一个 `SiteContainerFragment`，管理由 `SitePagerFragment` 组成的 `ViewPager` 标签页

**Fragment 层级：**
- `BaseFragment` → `BaseMainFragment`（感知导航抽屉）/ `SitePagerFragment`（标签式，含 `onDisplay()`/`onHide()`）
- 具体 Fragment：`GalleryFragment`、`CatalogFragment`、`ImageViewPagerFragment`、`FavoriteFragment`、`DownloadFragment`、`SubscribeFragment`、`TagManagerFragment`、`SettingsFragment`

用户从右侧抽屉选择站点后，`MainActivity.openDefaultSite()` 向 `SiteContainerFragment` 添加新的 `GalleryFragment` 标签页。

### 数据持久化

持久化状态以 JSON 文件形式存储于 `Config.DIR_APP_DATA`（应用外部专属存储）。每个 Holder 均为懒加载单例，通过 Gson 读写 JSON：

| Holder | 文件 | 内容 |
|---|---|---|
| `SubscribeHolder` | `subscribe.json` | 已订阅的规则 URL 列表 |
| `FavoritesHolder` | `favorites.json` | 收藏的 `Image` 对象 |
| `TagHolder` | `tags.json` | 用户自定义标签 |
| `PreferenceHolder` | SharedPreferences | 应用设置 |

访问任何 Holder 前必须先调用 `Config.init(context)`；该方法通过反射对所有 `File` 类型字段调用 `mkdirs()`。

### 运行时关键路径（设备上）

```
/sdcard/Android/data/com.tsukiseele.moeviewerr/files/
  rules/          ← 站点规则 .json/.zip 文件 (Config.DIR_SITE_PACK)
  subscribe.json
  tags.json
  favorites.json
  logger/

/sdcard/Pictures/MoeViewerR/  ← 下载的图片 (Config.DIR_IMAGE_SAVE)
```

### 图片加载

全局使用 Glide 加载图片。`MoeAppGlideModule` 注册自定义 Glide 模块。`GlideCacheUtil` 和 `BitmapCacheHolder` 负责缓存检查及基于 LRU 的内存图片缓存。

### 下载服务

`DownloadService` 是一个绑定式 `Service`，封装了 Java 实现的 `KoraDownload`（位于 `koradownload/`）。调用方绑定后提交下载任务，进度通过回调传递。`DownloadHolder` 在内存中跟踪进行中和已完成的下载。

## 代码约定

- **Kotlin 优先**：新代码应使用 Kotlin，Java 仅保留于遗留的 `koradownload/` 和 `PinchImageView.java`。
- **`kotlin-android-extensions`** 已启用（通过 import 进行合成视图绑定）；`viewBinding` 在 `build.gradle` 中已注释，尚未启用。
- **`App.context`** 提供静态应用级 `Context`，在代码库中广泛使用，无需手动传递 context。
- **站点规则 JSON** 是主要的扩展点。新增图源时，按照 `Site` schema（参见 `sakurawler/model/Site.kt` 和 `Section.kt`）创建 `.json` 文件，放入规则目录或打包进 `.zip`。
- **运行时权限**：`LaunchActivity` 在任何文件访问前请求 `READ_EXTERNAL_STORAGE` 和 `WRITE_EXTERNAL_STORAGE`。
