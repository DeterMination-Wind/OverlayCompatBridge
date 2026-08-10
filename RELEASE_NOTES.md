# OverlayCompatBridge Release Notes

## v0.0.0 (dev, uncommitted)

### 中文

- 版本已回退为 `0.0.0`：build.gradle 与 mod.json 中的版本改动均未提交（当前位于分支 `worktree/overlaycompat-neon-fix` 的工作区）。
- 新增 MindustryX 运行时自动检测与禁用逻辑：在模组构造、update、调度初始化、解析 Overlay 元数据等各阶段检测是否为 MindustryX 运行时，检测方式包括系统属性（`mdtx.loader`、`MDTX-loaded`）、按名称查找 MindustryX 模组（`mindustryx`/`mdtx`）以及查找特征类（`mindustryX.VarsX`、`mindustryX.loader.Main`）。
- 检测到 MindustryX 时进入 `DISABLED_MINDUSTRYX` 状态并停止工作，将悬浮窗交由 MindustryX 原生 OverlayUI 管理，避免重复注入。
- 新增 `jarLocalDev` Gradle 任务构建本地开发测试 jar；mod 名称改为 `overlay-compat-bridge-dev` 以防与正式发布版冲突。

### English

- Version rolled back to `0.0.0`: the version changes in build.gradle and mod.json are uncommitted (working tree on branch `worktree/overlaycompat-neon-fix`).
- Added MindustryX runtime auto-detection and disable logic: at construction, update, scheduled init and overlay metadata resolution, the mod detects a MindustryX runtime via system properties (`mdtx.loader`, `MDTX-loaded`), mod name lookup (`mindustryx`/`mdtx`), and marker classes (`mindustryX.VarsX`, `mindustryX.loader.Main`).
- When MindustryX is detected the bridge enters the `DISABLED_MINDUSTRYX` state and stops, letting the native MindustryX OverlayUI own the overlay to avoid double injection.
- Added the `jarLocalDev` Gradle task for local dev test jars; mod name changed to `overlay-compat-bridge-dev` to avoid conflicts with the release build.

## v1.0.0

### 中文

- 首个公开版本。
- 为普通 Mindustry 客户端提供 OverlayUI 兼容层，让支持该接口的模组可以继续显示悬浮窗口。
- 提供统一的窗口管理器、拖动、缩放、固定、开关和位置记忆体验。
- 齿轮按钮固定在屏幕左侧中部，默认可通过按钮或 `Z` 快捷键打开。

### English

- First public release.
- Adds an OverlayUI compatibility layer for regular Mindustry clients so compatible mods can continue to show floating windows.
- Provides a shared window manager with drag, resize, pin, toggle, and saved layout behavior.
- The gear button is fixed at the left-middle side of the screen and can be opened by the button or the default `Z` hotkey.
