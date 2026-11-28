# 知了阅读（PDGReader）

离线运行的 Android 旧书阅读器，包名 `com.pdgreader`，当前版本 `5.0.1 (versionCode 6)`。面向超星 PDG / PDZ / UVZ 等格式的扫描书与文本书，支持解密、目录跳转、缩放翻页和书架管理。

## 支持的文件与导入方式

| 类型 | 说明 |
|---|---|
| PDG 目录 | 图像 PDG、文本 PDG。**一个目录就是一本书，目录名即书名** |
| PDZ | 加密 PDG 整包，部分变体仍无法解出 |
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

```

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

## 文档与许可

本项目仅用于学习和研究目的,严禁用于商用。


## 意见反馈/福利
请进QQ群：754935605   回答：Github

