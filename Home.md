# YOMII (JM Comic Android) Wiki

欢迎来到 **YOMII** 的 Wiki 首页。YOMII 是 **JM Comic 的非官方第三方 Android 客户端**，基于 Kotlin + Jetpack Compose 构建，并通过 Chaquopy 内嵌 Python `jmcomic` 库来获取数据。

> **注意**：本项目与 JM Comic 官方无任何关联，应用内所有漫画内容均来自第三方站点，版权归原作者及原出版方所有。


## 🚀 快速开始

### 环境要求
- Android Studio（建议使用最新稳定版）
- JDK 17+
- Android SDK（最低支持版本请参考 `app/build.gradle.kts`）

### 构建与运行
```bash
# 克隆仓库
git clone https://github.com/1976764/jm-comic-android.git

# 进入项目目录
cd jm-comic-android

# 使用 Gradle 构建 Debug APK
./gradlew assembleDebug
```

构建成功后，APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。也可以直接在 Android Studio 中打开项目并点击 **Run** 安装到设备或模拟器。

> **提示**：由于项目使用 Chaquopy 嵌入 Python 环境，首次构建可能需要下载 Python 解释器依赖，请保持网络畅通。具体的 Chaquopy 配置可在 `app/build.gradle.kts` 中查看。


## 📖 功能特性

YOMII 提供了完整的漫画阅读体验，主要功能包括：

- **发现与浏览**：首页推荐、分类浏览，快速找到感兴趣的作品。
- **搜索**：支持关键词搜索漫画。
- **漫画详情**：查看漫画简介与完整章节列表。
- **阅读体验**：连续滚动阅读模式，支持图片预加载与本地缓存。
- **离线下载**：将漫画章节下载到本地，无网络时也能阅读。
- **账号体系**：支持登录，并在多设备间同步收藏。


## 🛠️ 技术栈

YOMII 采用了现代 Android 开发技术组合，兼顾原生 UI 性能与 Python 生态的复用能力。

| 层面 | 技术 |
|---|---|
| **语言** | Kotlin |
| **UI 框架** | Jetpack Compose |
| **Python 集成** | Chaquopy（内嵌 `jmcomic` 库） |
| **构建系统** | Gradle（Kotlin DSL） |
| **架构模式** | 推荐参考官方 Android 架构指南（MVVM / MVI） |

**为什么用 Chaquopy？** Chaquopy 允许在 Android 应用中无缝运行 Python 代码，并与 Kotlin/Java 互相调用，从而直接复用成熟的 `jmcomic` Python 库作为数据获取层，避免重复实现复杂的接口逻辑。


## 📁 项目结构概览

```
jm-comic-android/
├── app/                    # Android 应用模块（Kotlin + Compose UI）
├── gradle/                 # Gradle Wrapper 与版本管理
├── logo/                   # 应用 Logo 资源
├── build.gradle.kts        # 项目级构建配置
├── settings.gradle.kts     # 模块与仓库设置
├── gradle.properties       # Gradle 全局属性
├── LICENSE                 # 许可协议
├── THIRD-PARTY-NOTICES     # 第三方依赖许可证声明
└── README.md
```

> 详细模块说明与代码组织方式，请参阅子页面 **架构说明**（待完善）。


## 📄 许可协议

本项目采用 **PolyForm Noncommercial License 1.0.0**，**禁止商业使用**。使用、修改或分发本项目前，请务必阅读完整的 [LICENSE](https://github.com/1976764/jm-comic-android/blob/main/LICENSE) 文件。


## ⚠️ 免责声明

- YOMII 是**非官方第三方客户端**，与 JM Comic 官方无隶属、背书或赞助关系。
- 应用内展示、下载的所有漫画内容均来自第三方站点，**版权归原作者及原出版方所有**。
- 本项目仅作为技术学习与交流之用，请勿用于任何商业或侵权用途。


## 🔗 相关链接

- **GitHub 仓库**：https://github.com/1976764/jm-comic-android
- **Issue 追踪**：https://github.com/1976764/jm-comic-android/issues
- **Releases**：https://github.com/1976764/jm-comic-android/releases


*Wiki 内容持续完善中。如果你希望补充架构细节、贡献指南或常见问题，欢迎提交 Issue 或 PR。*