# OverlayCompatBridge Release Notes

## 2026-07-05（懒加载重构，未发布）

### 中文

- 懒加载重构：改为反射方式加载 OverlayUI，延迟到安全运行时机（场景、HUD 就绪后）再初始化，并引入状态机（UNRESOLVED / DEFERRED / BINDING / READY / RETRYABLE_FAILURE / UNAVAILABLE_CLASS）。
- 初始化失败会自动重试，OverlayUI 类不存在或运行环境未就绪时不再崩溃。
- `Z` 快捷键仅在 OverlayUI 就绪（READY）时切换；初始化失败时按 `Z` 无反应。
- 齿轮按钮可通过设置 `gameUI.overlayButton=false` 隐藏。

### English

- Lazy-loading refactor: OverlayUI is resolved via reflection and initialized only when the runtime is safe (scene and HUD ready), driven by a state machine (UNRESOLVED / DEFERRED / BINDING / READY / RETRYABLE_FAILURE / UNAVAILABLE_CLASS).
- Failures are retried automatically; the mod no longer crashes when the OverlayUI class is missing or the runtime is not ready.
- The `Z` hotkey only toggles when the overlay is READY; pressing `Z` does nothing when initialization failed.
- The gear button can be hidden by setting `gameUI.overlayButton=false`.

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
