# WatchAppLock 设计规格

- 设备目标：Android 8.1（API 27）手表，2GB RAM + 32GB ROM，低性能
- 设计包来源：`/workspace/minimalist.zip`（Minimal Dashboard Design System）
- 日期：2026-07-01

## 1. 目标与非目标

### 目标
1. 锁住指定第三方 App（黑名单命中即弹锁屏，校验通过后放行带 TTL）
2. 后台常驻：被系统杀后能自动重启；用户重启设备后自启动
3. 不依赖无障碍作为唯一核心，避免被 ROM 清授权后需重新开启
4. 内存占用低：常驻进程合计目标 < 25MB
5. 设置界面**自适应屏幕比例**（圆屏 / 方屏 / 长条屏均撑满、不变形、不裁切）
6. 保留 root / ADB 增强分支（当前不可用，但作为隐藏开发者选项存在）

### 非目标
- 不做内容加密 / 文件锁
- 不做家长控制远程下发
- 不支持 Android 9+ 专属 API（贴合 8.1）

## 2. 总体架构

原生 Android 壳（Kotlin）+ 按需 WebView 设置界面。

```
┌──────────────────────────────────────────────────┐
│  常驻层（系统绑定 / 前台 Service）                │
│  ├─ LockGuardService (Foreground)                │
│  │   ├─ UsagePoller  ← 锁核心，轮询前台应用        │
│  │   └─ Heartbeat     ← AlarmManager 心跳         │
│  └─ (可选) LockAccessibilityService ← 近实时增强  │
├──────────────────────────────────────────────────┤
│  触发层（瞬时 Activity）                          │
│  └─ LockScreenActivity ← PIN / 图案输入           │
├──────────────────────────────────────────────────┤
│  UI 层（按需，用完即毁）                          │
│  └─ SettingsActivity + WebView ← minimalist UI    │
├──────────────────────────────────────────────────┤
│  自启动                                          │
│  └─ BootReceiver (BOOT_COMPLETED + LOCKED)       │
└──────────────────────────────────────────────────┘
```

锁核心是 `UsageStatsManager` 轮询，不依赖无障碍。无障碍作为可选增强分支，开启可获得近实时拦截，不开也能正常工作。

## 3. 组件与职责

| 组件 | 类型 | 职责 | 内存目标 |
|---|---|---|---|
| `LockGuardService` | Foreground Service | 常驻通知 + UsagePoller 轮询 + 心跳 + 被杀重启 | 8–12MB |
| `UsagePoller` | Service 内 Handler 任务 | 每 1500ms 查 `UsageStatsManager.queryEvents` 取前台包名 | 共享 Service |
| `LockAccessibilityService` | AccessibilityService（可选） | `TYPE_WINDOW_STATE_CHANGED` 近实时拦截 | 10MB（开启时） |
| `LockScreenActivity` | Activity | 全屏 PIN/图案输入，校验通过写 TTL 放行 | 瞬时 |
| `SettingsActivity` | Activity | 承载 WebView，加载 minimalist 设置页 | 用完即毁 |
| `BootReceiver` | BroadcastReceiver | 开机/解锁启动 LockGuardService | — |
| `JsBridge` | `@JavascriptInterface` | WebView ↔ SharedPreferences 双向通信 | — |
| `DeviceProfile` | 工具类 | 探测屏幕比例 / chin / 形状，注入 CSS 变量 | — |

## 4. 锁定与解锁数据流

### 锁定流
1. `UsagePoller` 每 1500ms 查最近 5 秒事件
2. 取最近一条 `MOVE_TO_FOREGROUND` 的 `packageName`
3. 查 `Prefs.lockedSet`（StringSet）
4. 命中且 `unlockedMap[pkg]` 未在 TTL 内 → `startActivity(LockScreenActivity)` 覆盖
5. 同一包名 3 秒内不重复弹（防抖）

### 解锁流
1. `LockScreenActivity` 校验 PIN（本地加盐 SHA-256）
2. 通过 → 写 `unlockedMap[pkg] = now + 30s` → `finish()`
3. 用户回到目标 App，TTL 内不再拦
4. 错误 5 次 → 锁屏延时 30s 再可输

### 设置流
1. `SettingsActivity` 创建 WebView，注入 `JsBridge`
2. 加载 `file:///android_asset/ui/settings.html`（含 minimalist css）
3. `DeviceProfile` 探测屏幕比例，注入 `--screen-shape` / `--viewport-w` / `--viewport-h` / `--safe-inset-*` CSS 变量
4. JS 调 `JsBridge.getLockedApps()` / `toggleLock(pkg)` / `setPin(hash)` 等
5. 写 SharedPreferences，`LockGuardService` 读同一 Prefs

## 5. 保活与自启动（无 root / 无 ADB 为主）

| 层 | 手段 | 说明 |
|---|---|---|
| 核心 | 前台 Service + 常驻通知 | 8.1 强制，`startForegroundService` 5 秒内 `startForeground` |
| 兜底 1 | JobScheduler 15min | 检查 Service 存活，死了重启（API 23+ 支持） |
| 兜底 2 | AlarmManager `setAndAllowWhileIdle` | Doze 下也能触发的心跳 |
| 自启 | BootReceiver | `BOOT_COMPLETED` + `LOCKED_BOOT_COMPLETED` 双广播 |
| 引导 | 电池优化白名单 | `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` |
| 引导 | ROM 自启动白名单 | 文案引导（MTK/展讯 ROM 无法统一跳转） |

不采用：1px 像素 Activity（耗电易被检测）、双进程互拉（内存吃不消）。

## 6. 可选增强分支（隐藏开发者选项）

连点版本号 7 次解锁"开发者选项"页面，包含两个分支：

### ADB 模式（有数据线时）
- 引导执行 `adb shell dumpsys deviceidle whitelist +<pkg>` 加入 Doze 白名单
- `adb shell pm grant <pkg> android.permission.PACKAGE_USAGE_STATS` 免交互授权
- UI 显示检测到的 ADB 状态与一键复制命令

### Root 模式
- 装为系统应用（`/system/priv-app/WatchAppLock/`）→ 系统级保活
- 或写 `/system/etc/init/watchapplock.rc` 守护脚本
- Root 检测后显示对应开关

当前设备无 ADB/root，这两分支默认隐藏，不影响主流程可用性。

## 7. 内存优化（针对 2+32 手表）

- 仅 `LockGuardService` 常驻，目标 8–12MB
- 无障碍默认不启用，启用时 +10MB（用户选择）
- WebView 仅打开设置时创建，`onDestroy` 立即销毁并 `System.gc()`
- 锁名单用 `SharedPreferences` StringSet，不维护内存大列表
- `unlockedMap` 用 `HashMap<String, Long>` 限定容量（LRU 清理超过 50 条）
- 锁屏 Activity 极简布局（纯色、无图）
- `targetSdkVersion 27`，避开更高版本后台限制
- 依赖最小化：仅 Kotlin 标准库 + AndroidX core，不引入 AppCompat 大包

## 8. 自适应屏幕比例（硬性要求）

### 物理层探测（`DeviceProfile`）
- `Display.getRealSize()` 取真实像素
- `WindowManager` 取 `DisplayCutout`（API 27 部分支持）/ 圆屏 chin
- `Resources.configuration.screenLayout` 判断 round
- 计算比例：`w/h`，分类 `square`（0.9–1.1）/ `tall`（>1.1）/ `wide`（<0.9）/ `round`（isRound）

### Activity 层
- `LockScreenActivity` / `SettingsActivity`：
  - `android:resizeableActivity="true"`
  - `android:configChanges="screenSize|smallestScreenSize|screenLayout|orientation|density"`
  - 代码强制 `setRequestedOrientation(SCREEN_ORIENTATION_PORTRAIT)` 防翻转抖动
  - 沉浸式：`FLAG_LAYOUT_IN_SCREEN | FLAG_LAYOUT_NO_LIMITS` 撑满

### WebView 层（设置界面）
- `WebView` 设 `layout_width/height = match_parent`
- 注入 `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
- `setInitialScale(100)` + `setUseWideViewPort(true)`
- `onSizeChanged` 时把像素值通过 `evaluateJavascript("updateViewport(...)")` 传给页面

### CSS 层（minimalist 包适配）
从 `minimalist.zip` 提取 `colors_and_type.css` + `components.css`，在 `:root` 追加自适应变量：

```css
:root {
  --screen-shape: square;       /* square | tall | wide | round */
  --viewport-w: 1;              /* px, JS 动态写入 */
  --viewport-h: 1;
  --safe-inset-top: 0px;
  --safe-inset-bottom: 0px;
  --safe-inset-left: 0px;
  --safe-inset-right: 0px;
  --tap-target: 48px;           /* 最小触控目标 */
}
```

布局规则（强制自适应，不裁切不变形）：

```css
html, body {
  width: 100%;
  height: 100%;
  margin: 0;
  padding:
    var(--safe-inset-top)
    var(--safe-inset-right)
    var(--safe-inset-bottom)
    var(--safe-inset-left);
  box-sizing: border-box;
  /* 圆屏去 chin：底部额外留出 chin 高度，由 --safe-inset-bottom 承载 */
}

.app-shell {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  /* 关键：用 flex 撑满，子项用 min-height:0 防溢出 */
}

.scroll-area {
  flex: 1 1 auto;
  min-height: 0;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
}

/* 圆屏：内容靠中、边缘留白 */
:root[data-shape="round"] .app-shell {
  padding: 8% 10%;
  border-radius: 50%;
}

/* 长条屏：单列、字号略小 */
:root[data-shape="tall"] {
  font-size: 14px;
}

/* 宽屏（罕见）：允许双列 */
:root[data-shape="wide"] .grid-apps {
  grid-template-columns: repeat(2, 1fr);
}
```

- 所有图片 / 图标用 `max-width:100%` + `height:auto`
- 字号用 `clamp()`：`font-size: clamp(12px, 4.5vw, 16px)`
- 触控目标 `min-width/height: var(--tap-target)`
- `LockScreenActivity` 原生锁屏也遵循同一比例规则：圆屏内容居中留 chin，方屏撑满

### 测试矩阵
| 屏型 | 分辨率示例 | 验证点 |
|---|---|---|
| 圆屏 | 454×454 | 内容不裁切、底部留 chin、图标居中 |
| 方屏 | 400×400 | 撑满、无黑边 |
| 长条 | 240×280 | 单列、可滚动、字号适配 |
| 宽屏 | 280×240 | 双列布局生效 |

## 9. 权限授予链（首次运行引导）

1. 使用情况访问权限（必须）→ `Settings.ACTION_USAGE_ACCESS_SETTINGS`
2. 通知渠道（8.1 必须）→ 创建 channel + 引导开启
3. 电池优化白名单 → `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`
4. ROM 自启动白名单 → 文案引导
5. 无障碍（可选）→ `ACTION_ACCESSIBILITY_SETTINGS`

## 10. 设置界面内容（minimalist 包）

复用 `minimalist.zip` 的 `colors_and_type.css` + `components.css`，组件用 button / card / table / navigation。单列布局，触控目标 ≥ 48px。

页面结构：
1. **已锁应用** — card 列表 + 开关（table 组件改造）
2. **锁定方式** — PIN / 图案单选
3. **保活设置** — 常驻开关、自启开关、电池白名单引导按钮
4. **安全选项** — 修改密码、防卸载、伪装崩溃
5. **关于** — 版本号（连点 7 次解锁开发者选项）

### JsBridge 接口
```
getLockedApps(): string[]
toggleLock(pkg: string, on: boolean): void
getLockMode(): "pin" | "pattern"
setLockMode(mode: string): void
verifyPin(pin: string): boolean
setPin(pin: string): void
getKeepAlive(): boolean
setKeepAlive(on: boolean): void
getAutoStart(): boolean
setAutoStart(on: boolean): void
isAccessibilityEnabled(): boolean
openAccessibilitySettings(): void
requestBatteryOptimizationExemption(): void
getDevMode(): boolean
getAdbStatus(): string
getRootStatus(): string
```

## 11. 错误处理

- 使用情况权限未开：Settings 首屏红色卡片引导跳转
- 通知权限未开：引导开启，否则前台 Service 在 8.1 上 5 秒后 ANR
- PIN 错误 5 次：锁屏延时 30s
- UsageStats 查询返回空：跳过本轮，不误锁
- JobScheduler 重启失败：降级用 AlarmManager 每 5min 唤醒
- WebView 加载失败：降级显示原生设置页（极简）

## 12. 测试要点

- UsagePoller 拦截准确性（前后台切换、多任务）
- 解锁 TTL 30s 内不重复锁
- 保活：手动 `adb shell am force-stop` 后 JobScheduler 重启（有 ADB 时验证）
- BootReceiver 开机触发
- 自适应：圆屏 / 方屏 / 长条屏布局无裁切无变形
- 内存：`dumpsys meminfo <pkg>` 常驻 < 25MB
- 锁屏防绕过：近期任务清不掉锁屏（`EXCLUDE_FROM_RECENTS` + `TASK_LOCKING`）

## 13. 项目结构

```
WatchAppLock/
├── app/
│   ├── src/main/
│   │   ├── AndroidManifest.xml
│   │   ├── kotlin/com/watchapplock/
│   │   │   ├── LockGuardService.kt
│   │   │   ├── UsagePoller.kt
│   │   │   ├── LockAccessibilityService.kt        # 可选增强
│   │   │   ├── LockScreenActivity.kt
│   │   │   ├── SettingsActivity.kt
│   │   │   ├── BootReceiver.kt
│   │   │   ├── JsBridge.kt
│   │   │   ├── DeviceProfile.kt
│   │   │   ├── Prefs.kt
│   │   │   └── PinHasher.kt
│   │   ├── assets/
│   │   │   └── ui/
│   │   │       ├── settings.html
│   │   │       ├── colors_and_type.css            # 来自 minimalist.zip
│   │   │       ├── components.css                  # 来自 minimalist.zip
│   │   │       ├── app.css                         # 自适应补丁
│   │   │       └── app.js
│   │   └── res/
│   │       ├── layout/lock_screen.xml              # 极简原生
│   │       ├── values/strings.xml
│   │       └── xml/accessibility_service_config.xml
│   └── build.gradle
└── settings.gradle
```

## 14. 风险与缓解

| 风险 | 缓解 |
|---|---|
| ROM 自启动管理杀 Service | 引导加白名单 + JobScheduler + AlarmManager 双兜底 |
| UsageStats 轮询延迟 | 无障碍可选增强提供近实时；默认 1.5s 延迟可接受 |
| 手表 ROM 砍掉 WebView 组件 | 降级原生设置页（极简） |
| 圆屏 chin 裁切 | `--safe-inset-bottom` 承载 chin 高度 |
| 用户卸载 App 绕过锁 | 启用"设备管理员"防卸载（可选） |
