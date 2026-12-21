# 「定时点击」vivo X300（OriginOS）安装说明与无障碍弹回根因报告

## 1. 交付文件清单

- **可安装正式签名 APK（Release，v2+v3 签名，4.8 MB，无调试标识）**：
  - `/home/antigravity/定时点击-v1.0.0-x300.apk`
  - 英文文件名镜像：`/home/antigravity/TimedClick-v1.0.0-x300.apk`
  - Gradle 原始产物：`/home/antigravity/TimedClickApp/app/build/outputs/apk/release/app-release.apk`
- **包名**：`com.timedclick.x300`
- **应用名**：`定时点击`
- **支持版本**：`minSdk 26`（Android 8.0+），`targetSdk 35`（Android 15），已适配 Android 15/16 Edge-to-Edge 与 16KB 页大小（纯 Kotlin/Java，无 `.so` 依赖）。
- **SHA-256**：`16d98c7e0738f380df13353efb5b52bd7c5625c8543de9c3a82660ba09f3afed`

---

## 2. 最大卡点根因说明：为什么在 vivo X300 上点「允许」后无障碍开关立刻弹回关闭，且录屏里没有「允许受限设置」？

这是一个由 **Android 13~16 系统安全机制 + OriginOS 定制交互 + 常见连点器代码缺陷** 叠加导致的典型问题，具体拆解为 4 层根因：

### 根因 A（最核心）：Android 13~16 侧载「受限制的设置 / 增强确认模式 (ECM)」与 OriginOS 入口机制
1. **「无障碍弹窗点允许」≠「允许受限设置」**：
   - 在 Android 15/16（vivo X300 搭载 OriginOS 5/6）中，只要 APK 不是通过 vivo 应用商店安装，而是从**微信、QQ、浏览器或第三方文件管理器**直接点开侧载，系统就会把安装包标记为 `PACKAGE_SOURCE_LOCAL_FILE` 或 `PACKAGE_SOURCE_DOWNLOADED_FILE`，并给该应用挂上受限状态（`AppOps: ACCESS_RESTRICTED_SETTINGS = deny`）。
   - 在无障碍页面点开开关后弹出的「请求监控和控制设备 / 查看和控制屏幕 → 允许」只是常规授权确认，**不会解锁 `ACCESS_RESTRICTED_SETTINGS`**。点击允许后，系统 `AccessibilitySecurityPolicy.canRegisterService()` 尝试绑定服务时因 AppOps 拒绝而跳过绑定（logcat 表现为 `Skipping accessibility service ... disallowed by AppOps`），设置页检测到未绑定成功，开关就会**亮一下立刻弹回关闭**。
2. **为什么录屏里看不到「允许受限设置」入口？**
   - **触发前提**：AOSP 机制要求必须先去无障碍里触发过一次受限拦截（使 AppOp 从 `deny` 变为 `ignore`），「应用信息」右上角菜单才会露出「允许受限制的设置」；未触发前直接去应用信息是找不到的。
   - **OriginOS 定制差异与安全窗口**：vivo 官方 OriginOS 5/6 对侧载高敏权限加入了自研的 **「风险受限提示框 → 解除限制（需验证锁屏密码/指纹）」**（由于生物识别/密码窗口带 `FLAG_SECURE`，录屏里会呈现黑屏或被隐藏）；此外部分 OriginOS 固件对某些聊天软件/浏览器侧载来源不会在应用信息右上角显示「允许受限设置」，而需要改用系统自带「文件管理」安装或通过免 Root 的 ADB 解除。

### 根因 B（应用代码层）：无障碍服务绑定瞬间崩溃或配置错误，触发系统瞬间弹回并拉黑
很多市面/旧版定时点击软件在 Android 14/15/16 上存在以下致命写法，导致点「允许」后系统绑定瞬间进程异常，开关直接弹回：
- 在 `AccessibilityService.onServiceConnected()` 里直接调用 `startForeground()` 或 `startForegroundService()`，在 Android 14/15/16 触发 `ForegroundServiceStartNotAllowedException` / `MissingForegroundServiceTypeException` 闪退；
- `AndroidManifest.xml` 中缺少 `android:exported="true"` 或 `android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"`；
- 在 XML 里配了 `android:settingsActivity`，导致打开开关瞬间拉起主界面引起状态错乱；
- 把 `onInterrupt()` 当成断开去调用 `disableSelf()` 或停服务。

**本应用已从代码层彻底根除上述所有问题**：
- 无障碍服务 [`TimedClickAccessibilityService`](app/src/main/java/com/timedclick/x300/click/TimedClickAccessibilityService.kt) 与前台等待服务 [`SchedulerForegroundService`](app/src/main/java/com/timedclick/x300/scheduler/SchedulerForegroundService.kt) 完全解耦，无障碍服务内部**绝不调用 `startForeground()`**；
- XML 极简配置：`canPerformGestures="true"`、`canRetrieveWindowContent="false"`（系统级禁止读页面）、不订阅任何事件类型、**无 `settingsActivity`**；
- 所有生命周期回调全量 `try/catch`，`onInterrupt()` 仅记日志绝不断开；
- 应用内区分三态检测：**已连接可用** vs **开关已开但系统未绑定（受限设置拦截）** vs **未开启**，并内置**安装来源诊断**与**原地实测靶点**。

### 根因 C：覆盖安装缓存 & 多无障碍服务冲突
- 覆盖安装新 APK 后，旧的无障碍绑定句柄可能失效，需要**先关闭开关 → 等待 5 秒 → 再重新打开**；
- 同机开启 Key Mapper、MacroDroid 等其他无障碍工具会争夺手势通道或引发系统保护断开，无障碍列表中应**仅保留「定时点击」开启**。

### 根因 D（诚实说明系统限制与免无障碍备选方案）
- 本应用额外内置了**不依赖系统无障碍、免 Root 的备选点击引擎：Shizuku 单次注入**（通过 Android 原生「无线调试」激活 Shizuku，使用 `UserService` 调用 `InputManagerGlobal.injectInputEvent` / `input tap` 执行单次点击）。
- **必须如实说明的系统边界**：在部分国行 OriginOS 6 固件上，如果开发者选项中没有「USB安全权限 / 允许模拟点击」开关，系统可能会拒绝 Shell（UID 2000）的 `INJECT_EVENTS` 注入（本应用会如实报 `SecurityException`，绝不假装修好）。若同时遇到「侧载无障碍被 ECM 拦截且无界面入口」+「Shizuku 模拟点击被固件拒绝」，**不 Root 条件下唯一的合法解法**是通过电脑或无线 ADB 执行一次官方的 `adb install` 或 `adb shell appops set com.timedclick.x300 ACCESS_RESTRICTED_SETTINGS allow` 解除侧载受限，再手动打开无障碍开关。

---

## 3. vivo X300（OriginOS）中文安装与配置步骤（含真实菜单名）

### 第一步：正确安装 APK（优先避开侧载受限）
1. 将 `定时点击-v1.0.0-x300.apk` 传到手机本地（例如 `Download` 目录）。
2. **推荐**：打开手机桌面系统自带的 **「文件管理」** App → 找到该 APK → 点击安装（尽量不要直接在微信/浏览器里点开安装，以减少触发侧载受限概率）。
3. 如果电脑连接方便，用 `adb install -r 定时点击-v1.0.0-x300.apk` 安装通常直接标记为 `PACKAGE_SOURCE_OTHER`，最不容易触发侧载受限。
4. 若之前装过旧版且开过无障碍：**覆盖安装后先去无障碍把开关关掉，等 5 秒再重新开**。

### 第二步：开启无障碍（解决开关弹回）
1. 确保系统中已关闭 Key Mapper、MacroDroid 等其他无关无障碍服务（无障碍列表里**只开本应用**）。
2. 打开本应用「定时点击」，点 **「系统无障碍设置」**（或手动进入：**设置 → 快捷与辅助 → 无障碍 → 已下载的服务**，部分系统叫 **已安装的应用**）。
3. 点击 **「定时点击（单次点击）」** → 打开总开关（**不要开下方的快捷方式悬浮球**）→ 弹出权限说明时点 **「允许」**。
4. **若点「允许」后开关弹回关闭，或弹出受限提示，按以下顺序逐一处理**：
   - **情况 1（弹出「风险受限提示框」）**：直接点 **「解除限制」**，验证锁屏密码/指纹后再打开开关。
   - **情况 2（没有弹窗，直接弹回）**：先在无障碍页点一次开关触发记录 → 回到本应用点 **「应用详情(受限设置)」**（对应路径：**设置 → 应用 → 应用管理 → 定时点击**）→ 点击页面**右上角「⋮ / 两点」**或滑到**最底部** → 点 **「允许受限制的设置 / 允许受限设置」** 并验证锁屏密码/指纹 → 再回到无障碍重新打开开关。
   - **情况 3（检查 OriginOS 特殊权限）**：点本应用内 **「i管家/特殊权限」**（或手动进入 **i管家 → 实用工具 → 权限管理** / **设置 → 隐私与权限 → 权限管理 → 特殊权限**），确认无拦截项。
   - **情况 4（若以上界面均无入口，免 Root 一次性 ADB 解锁）**：
     - 进入 **设置 → 关于手机 → 连续点击「软件版本号」7 次**，开启开发者选项；
     - 进入 **设置 → 系统管理与升级（或系统管理）→ 开发者选项**，打开 **「USB 调试」**（或 **「无线调试」**）；
     - 电脑端执行一次（无需 Root）：
       ```bash
       adb shell appops set com.timedclick.x300 ACCESS_RESTRICTED_SETTINGS allow
       ```
     - 再回手机 **设置 → 快捷与辅助 → 无障碍 → 已下载的服务 → 定时点击** 开启开关即可稳定保持！
     - 验证是否真正绑定（非假开）：
       ```bash
       adb shell dumpsys accessibility | grep -E "Bound services|Enabled services"
       ```
       `Bound services` 中出现 `TimedClickAccessibilityService` 即表示已真正生效。
5. 回到本应用，看到绿色 **「✅ 无障碍服务已连接可用」** 后，点 **「原地实测点1次」**，若右侧按钮变为 **「✅ 已真实命中 (#1)」** 即验收通过！

### 第三步：开启悬浮窗与建议项
1. 点击本应用 **「悬浮窗权限」**（路径：**设置 → 应用 → 权限管理 → 权限 → 悬浮窗 → 定时点击 → 开启**）。
2. 建议开启 **「精确闹钟(建议)」**（路径：**设置 → 应用 → 特殊应用权限 → 闹钟和提醒 → 定时点击 → 开启**）。
3. **后台高耗电 / 忽略电池优化（可选，非开始硬条件）**：如希望长时间等待更稳，可点 **「后台高耗电(可选)」**（路径：**设置 → 电池 → 后台耗电管理 → 定时点击 → 允许后台高耗电**）；抢场前 2 分钟才启动的话不设置也能直接开始。

### 第四步：每日「康体通」使用流程
1. 打开 **「定时点击」**：
   - 如需修改时间，点 **「解锁修改」** → 滚动设定绝对目标时刻（如单次 `2026-12-15 06:59:59.65`，或每天重复 `06:59:59.65`）→ 点 **「锁定保存」** 防误触；
   - 可选切到「网络校时」并点一次「立即校时」（触发前 20 秒会自动冻结偏移）。
2. 点 **「显示悬浮准星」** → 切到 **「康体通」**，自己手动登录并停在 **「继续」** 按钮页 → 把红色准星中心点拖到「继续」按钮上（松手自动记住坐标）。
3. 切回「定时点击」点 **「开始定时等待」** → 立刻切回 **「康体通」** 停在「继续」页保持亮屏即可。
   - 切后台期间本应用**绝不会把自己拉回前台**（低优先级静默通知、无点击拉起、悬浮窗不抢焦点）；
   - 若期间锁屏、熄屏或无障碍断开，会立刻安全停止并提示，绝不盲点；
   - 出手前 0.35 秒自动隐藏准星和控制条；
   - 到点只点击一次进入排队，点完不再任何操作（每天重复模式会自动排到明天，当天绝不连点），并可在主页查看精确到毫秒的实际点击时间与本地日志。

---

## 4. 最小权限审计结果

APK 已通过 `aapt2 dump badging` 审计，仅含以下必要权限，**绝无通讯录、短信、通话记录、相册/存储、定位、相机、麦克风权限**：
- `INTERNET` / `ACCESS_NETWORK_STATE`（仅用于可选网络 NTP 校时）
- `SYSTEM_ALERT_WINDOW`（悬浮准星）
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE`（前台保活等待）
- `POST_NOTIFICATIONS`（低优先级静默状态通知）
- `SCHEDULE_EXACT_ALARM`（精确唤醒，未授时自动降级前台等待）
- `WAKE_LOCK`（最后 8 秒精密等待短时防休眠）
- `moe.shizuku.manager.permission.API_V23`（可选 Shizuku 备选通道）
