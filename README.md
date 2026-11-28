# 知了阅读（PDGReader）

离线运行的 Android 旧书阅读器，包名 `com.pdgreader`，当前版本 `5.0.1 (versionCode 6)`。面向超星 PDG / PDZ / UVZ 等格式的扫描书与文本书，支持解密、目录跳转、缩放翻页和书架管理。

## 支持的文件与导入方式

| 类型 | 说明 |
|---|---|
| PDG 目录 | 图像 PDG、文本 PDG、`0xaa/0xab/0xac` Group4、图文混排页尾部 JPEG 图层合成。**一个目录就是一本书，目录名即书名** |
| PDZ | 加密 PDG 整包，支持 SSCT 证书回扫、AES-CBC + Blowfish 解密；部分变体仍无法解出 |
| UVZ | 内部为 PDG 的压缩包，按 PDG 目录规则阅读 |
| ZIP / RAR | 压缩包，首次阅读时解压到应用私有目录，之后直接读 PDG |
| PDF / DjVu | PDF 由系统渲染；DjVu 由独立进程的 native 库渲染 |

导入入口在「书架」页，共三条路径：

1. **系统文件管理器**：多选压缩包 / PDF / PDZ 等单文件；单个 `.pdg` 会被拒绝，因为它只是书中的一页。
2. **本机文件夹**（内置文件浏览器，不依赖系统目录授权）：勾选整个目录导入，目录名作为书名；也可直接勾选目录内的压缩包。
3. **局域网 / NAS（SMB 直连）**：登录共享后勾选目录或文件，整夹下载时 PDG 页与 `BookContents.dat` / `catalog.dat` 一并收集，原始目录名作为书名。

内置两本示例书（ZIP + PDZ）在首次安装时自动落到书架。

## 阅读器

- 横向单页翻页（`PagerSnapHelper`），四档翻页动效：滑动 / 立体翻书 / 立方体 / 淡入淡出。
- 横屏可切单页 / 双页；双页末页让书缝贴边，不留大间隔。
- 捏合缩放并保持跨页变换；放大态拖到页面边缘继续滑动可翻页并继承缩放。
- 未放大态上下滑动返回：页面跟手浮动 + 提示，松手达标滑出，未达标回弹。
- 顶部工具栏显示文件名与页码；底部目录浮层、进度滑杆与 ±10 跳页。
- 全局字号五档（跟随系统 / 小 / 标准 / 大 / 特大）、页面底色、亮度设置。
- 关键手势取舍：**没有双击、没有边缘点击翻页**；这些都是按使用反馈主动移除的。

书架支持网格 / 列表双视图、自适应列数（3–8）、封面缩略图缓存、自定义封面、格式角标、三点菜单，以及长按拖拽排序（`SORT_CUSTOM` 持久化）。

## 广告与隐私

广告通过 `ads/` 抽象层接入，业务层只依赖 `AdProvider`：

- `PdGReaderApp` 安装 `GroMoreAdProvider`，使用**穿山甲融合 SDK** `com.pangle.cn:mediation-sdk:7.8.1.4`。必须用融合 SDK，单独的 `ads-sdk-pro` 无法识别 `1` 开头的 GroMore 聚合位（会报 `40006`）。
- 开屏广告位 `104903221`，首页信息流 `104903613`（Express 360×160），阅读页顶部 Banner `104903490`（Express 360×100），激励视频测试位 `104893120`。
- `AdGate` 决定同意 / 初始化 / 频次；广告 SDK 只在用户同意隐私政策后初始化。阅读页 Banner 额外有频控（距上次 ≥5 分钟或累计打开 ≥5 次）。
- **当前开屏广告临时关闭**：`SplashActivity.ENABLE_SPLASH_AD = false`，启动页只显示品牌动画后直接进首页；改回 `true` 即恢复，首页与阅读页广告不受影响。

Manifest 声明 `INTERNET` / `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE` / `READ_EXTERNAL_STORAGE (maxSdkVersion=32)` / `MANAGE_EXTERNAL_STORAGE`；前三项用于目录下载与广告请求，存储权限用于内置浏览器读取用户所选书籍。数据（书架、阅读进度、偏好、广告同意状态）全部保存在本机 `SharedPreferences`。隐私政策见根目录 `privacy-policy.html`。

## 架构

```
PDGReader/
├── AndroidApp/                         # Android 主工程（Kotlin）
│   ├── app/src/main/java/com/pdgreader/
│   │   ├── MainActivity.kt             # 主页 / 书架 / 我的三栏容器，导入调度
│   │   ├── ReaderActivity.kt           # 阅读器、翻页动效、横屏双页、广告频控
│   │   ├── SplashActivity.kt           # 品牌页、隐私同意、开屏（当前临时关闭）
│   │   ├── PageViewAdapter.kt          # 页面绑定、缩放状态广播、预读
│   │   ├── view/ZoomablePageView.kt    # 缩放 / 拖拽 / 上下滑返回手势
│   │   ├── PdgDecoder.kt               # JNI 入口 + WASM 缓存校验
│   │   ├── ArchiveExtractor.kt         # ZIP / UVZ / RAR 解压与 Zip Slip 防护
│   │   ├── SessionState / SessionStore / PageCache
│   │   ├── filepicker/                 # 内置本地与 SMB 文件浏览器
│   │   ├── ads/                        # AdManager / AdGate / AdProvider / GroMore
│   │   ├── model/                      # ShelfBook / ShelfRepository / ReadingPrefs
│   │   └── ui/                         # ShelfAdapter / ShelfController / MeController
│   ├── app/src/main/assets/pdg_wasm.wasm   # 解码引擎（预编译 WASI 模块）
│   ├── app/src/main/jniLibs/           # libpdg_decoder.so / libpdg_djvu.so
│   ├── app/src/main/res/               # Material 3 浅色 UI，配色以 colors.xml 为准
│   └── app/src/test/                   # 纯 JVM 单元测试
├── src/ + Cargo.toml                   # Rust JNI 侧：wasmi 解释器与 WASM 加载
├── pdg_wasm.wasm                       # assets 内 WASM 的同步副本（哈希须一致）
├── design/                             # 设计稿、Logo 素材、Ardot 预览图
├── DESIGN-SPEC.md                      # UI 规格（当前实现依据）
├── PROJECT_DOCS.md                     # 架构与协议细节（含历史设计稿记录）
├── privacy-policy*.html                # 上架用隐私政策
└── build_and_deploy.{sh,bat}           # 仅在重编 native 库时使用
```

PDG 解码核心是独立的 C 工程，编译为 WASI `wasm` 后放入 `assets/pdg_wasm.wasm`；Android 侧由 `libpdg_decoder.so`（Rust + wasmi）加载执行。`libpdg_djvu.so` 由 `AndroidApp/native/djvu` 构建。**本仓库只包含预编译产物**，不重新编译解码器时无需 Rust / C 工具链。

## 构建

环境：JDK 21（或 17）、Android SDK（compileSdk / targetSdk 35）、Gradle Wrapper。只需改 Kotlin / 资源时：

```bash
cd AndroidApp
./gradlew assembleDebug testDebugUnitTest
# 签名发行版（需先配置 AndroidApp/keystore.properties）
./gradlew assembleRelease
```

Windows Git Bash 下系统 JDK 可能导致 wrapper 启动失败，用 JDK 21 直接启动：

```bash
cd /d/TG/PDGReader/AndroidApp
JAVA_HOME='C:\jdk21' /c/jdk21/bin/java -jar gradle/wrapper/gradle-wrapper.jar assembleRelease testDebugUnitTest --offline --no-daemon
```

发行版关闭了 R8 混淆（`isMinifyEnabled = false`）：穿山甲融合 SDK 内部引用未在项目中直接声明的类，开启混淆会构建失败。签名配置从 `AndroidApp/keystore.properties` 读取，模板见 `keystore.properties.example`；密钥文件与配置均被 `.gitignore` 排除。

## 测试

`app/src/test/` 下共 41 个纯 JVM 单测：

| 测试类 | 数量 | 覆盖 |
|---|---|---|
| `AdGateTest` | 12 | 同意门控、进程内初始化、去广告、频次、激励豁免 |
| `PdgFileNameSorterTest` | 7 | PDG 分节与正文数值排序 |
| `SpreadPagingTest` | 7 | 横屏双页与末页间隔 |
| `DecryptResultParserTest` | 5 | JNI 返回字节解析 |
| `ShelfFormatTest` | 5 | 书名归一化、进度、配色 |
| `ResumePageTest` | 4 | 阅读进度恢复 |
| `BookmarkParserTest` | 1 | 书签解析 |

本机验证：`assembleRelease` + `testDebugUnitTest` 均通过，41/41，0 failures / errors。

## 入库说明

`.gitignore` 已排除：构建产物（`target/`、`build/`）、签名密钥（`keystore.properties`、`*.keystore`、`*.jks`）、本地 APK 与归档（`releases/`、`_archive/`）、IDE 与工具缓存（`.idea/`、`.workbuddy/`、`.claude/`）。当前仓库尚未配置 GitHub remote；推送前需要先添加远端地址。

## 已知限制

- `从文本细读到教学解读_15503055.pdz` 的页面加密变体尚未解出，阅读页会提示「页面加密变体未知」；外部 PDF 与该 PDZ 的 JPEG 熵数据不同源，无法互相补救。
- 手机竖屏放大态翻页偶尔显示页面中部（平板正常）。
- 广告位 ID 目前写在源码常量中，后续可迁到构建配置。
- 解码器 C 源码不在本仓库内；更新 wasm 时需同步覆盖根目录与 `assets/` 两份文件。

## 文档与许可

界面规格见 [DESIGN-SPEC.md](DESIGN-SPEC.md)，架构与协议细节见 [PROJECT_DOCS.md](PROJECT_DOCS.md)，隐私政策见 `privacy-policy.html`。本项目仅用于学习和研究目的。
