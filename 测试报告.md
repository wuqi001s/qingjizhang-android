# 轻记账 App 测试报告

- 测试对象：`qingjizhang-android`（单文件 Web 应用 `www/index.html`，Capacitor 6 壳）
- 测试日期：2026-12-11
- 测试方式：headless Chrome（真实 Chromium 引擎）按手机视口运行 `www/` 页面 + 自动化脚本驱动真实点击/输入
- 结果：**核心功能 26/26 通过；边界/健壮性 13/13 通过**；首轮发现的 3 个问题已修复并回归验证；新增的数据备份/恢复功能已实现并测试；APK 已构建签名（见第 1 节）

---

## 1. 为什么没有在虚拟设备上跑

你之前打开 `Medium_Phone_API_37` 卡死，本机复测到了直接原因：

```
$ emulator -accel-check
/dev/kvm is not found: VT disabled in BIOS or KVM kernel module not loaded.
```

- `/dev/kvm` 设备节点不存在；`lsmod` 里有 `kvm`、`kvm_intel`，说明模块已加载，但当前环境（容器/沙箱）没有把 KVM 设备透传进来。
- 没有 `/dev/kvm` 时，x86_64 系统镜像只能退回纯软件模拟（TCG）：单核跑满、极慢，宿主机负载很高，非常容易把桌面拖到卡死——与你上次的现象一致。
- 因此本次**没有启动模拟器**，改为在 Chromium 引擎里以 440×900 / DPR 2（另加 320px 窄屏）运行同一份页面。App 的界面、DOM、localStorage、事件逻辑与 WebView 中完全一致，只有“安卓系统层”（返回键、软键盘、WebView 生命周期）无法覆盖。

> 想在模拟器里测：需要在 BIOS 开启 VT-x 并让 `/dev/kvm` 可访问（宿主机为容器/云环境时通常不可行），否则建议直接用真机安装 APK 测试。

### APK 状态：已构建并签名（可直接安装）

- 产物（项目根目录）：**`qingjizhang-1.0.apk`**（release，2.9MB，`versionName 1.0` / `versionCode 1`，minSdk 22 / targetSdk 34，包名 `com.local.qingjizhang`，应用名「轻记账」）。
- 备用 debug 包：`android/app/build/outputs/apk/debug/app-debug.apk`（3.6MB，用 Android Debug 证书签名）。
- 构建环境全部放在工作区内，没动系统目录（`~` 只读）：JDK 17（`.harness/jdk`）、Android SDK + cmdline-tools + `platforms;android-34` + `build-tools;34.0.0`（`.harness/android-sdk`）、Gradle 8.2.1（`.harness/gradle-home`），Capacitor 6.2.4。
- **权限实测**（`aapt2 dump permissions`）：只有应用自动生成的 `com.local.qingjizhang.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`（AndroidX 内部签名级权限，不涉及隐私），**没有 `INTERNET`**，也没有任何危险权限——系统层面无法联网。
- **签名实测**：v1/v2/v3 签名均通过，`zipalign` 校验通过；证书 `CN=qingjizhang`，SHA-256 `c4cebb30af114deb8d69a5856ba144917f80aeb81f687389cb71fa6111e780e0`。
- **签名文件**：`.harness/keys/qingjizhang-release.jks`（alias `qingjizhang`，密码见 `.harness/keys/README.txt`，有效期约 27 年）。**务必保管**：后续升级/换机重新打包必须用同一个 keystore，否则无法覆盖安装（只能卸载重装，会丢本地数据）。
- 安装提示：如果手机上装过以前构建的调试版（debug 签名），签名不同无法覆盖，需要先卸载——**卸载会清空 localStorage，请先用设置页「导出」备份**，装好后再「导入」。
- 重新构建：

  ```bash
  cd /home/y/AndroidStudioProjects/qingjizhang-android
  npx cap copy android                     # 把最新 www/ 同步进安卓工程
  export JAVA_HOME=$PWD/.harness/jdk PATH=$PWD/.harness/jdk/bin:$PATH \
         GRADLE_USER_HOME=$PWD/.harness/gradle-home ANDROID_USER_HOME=$PWD/.harness/android-home \
         ANDROID_HOME=$PWD/.harness/android-sdk HOME=$PWD/.harness/android-home
  (cd android && ./gradlew assembleDebug)  # 或 assembleRelease，再用 apksigner 签名
  ```

- 联网权限：已按你的命令删除 `android/app/src/main/AndroidManifest.xml` 里的 `INTERNET` 行（项目原始没有 `android/`，工程由 `npx cap add android` 生成）。代价是以后若要加云端同步/在线功能，需要把权限加回来；当前页面本来就没有任何网络请求，不受影响。

---

## 2. 测试环境

| 项目 | 值 |
| --- | --- |
| 浏览器 | `google-chrome --headless=new`（CDP 直连，无 Puppeteer） |
| 视口 | 440×900 DPR2；320×700 窄屏 |
| 服务器 | Node 本地静态服务（与 Capacitor 的 `https://localhost` 同源行为） |
| 数据 | 每轮用例前重置 localStorage，跨用例可预置记录 |
| 脚本 | `.harness/cdp.mjs`、`.harness/run-tests.mjs`、`.harness/run-edge.mjs`、`.harness/diag.mjs` |

---

## 3. 核心功能用例（26/26 通过）

| # | 用例 | 结果 |
| --- | --- | --- |
| 1 | 初始状态：空账本、汇总 0、空状态可见 | ✅ |
| 2 | 记一笔：输入金额 → 完成 → 自动回明细并更新汇总 | ✅ |
| 3 | 计算器：`10+5` 求值后再保存 | ✅ |
| 4 | 金额边界：0 金额校验、前导小数点、两位小数、退格 | ✅ |
| 5 | 记账日期：日期抽屉、改成历史日期 | ✅ |
| 6 | 分类：切一级重置二级；自定义二级分类可添加并使用 | ✅ |
| 7 | 筛选：时间 × 分类组合、空结果提示 | ✅ |
| 8 | 明细：按日期倒序分组、日小计正确 | ✅ |
| 9 | 编辑：回填并保存（金额/名称/备注/分类） | ✅ |
| 10 | 编辑：改日期后重新分组；取消不生效 | ✅ |
| 11 | 删除：移除并更新汇总 | ✅ |
| 12 | 统计：区间合计/笔数/Top 分类/占比/二级明细 | ✅ |
| 13 | 统计：趋势图 6 柱、周/月切换 | ✅ |
| 14 | 持久化：刷新后记录/自定义分类/统计保持 | ✅ |
| 15 | 安全：名称/备注里的 HTML 按纯文本渲染（无 XSS） | ✅ |
| 16 | 性能：1000 条记录，加载约 0.54–0.60s，统计渲染 2–5ms | ✅ |
| 17 | 清空：二次确认生效、设置页文案同步 | ✅ |
| 18 | 隐私锁：规则校验、开启、锁屏、错误提示、正确解锁 | ✅ |
| 19 | 隐私锁：重启自动锁屏，锁屏后数据完好 | ✅ |
| 20 | 关闭隐私锁后重启不再锁屏 | ✅ |
| 21 | 备份：导出包含记录与自定义二级分类，可复制 | ✅ |
| 22 | 恢复：导入二次确认后覆盖，记录与自定义分类恢复 | ✅ |
| 23 | 恢复：非法 JSON / 空备份被拒绝，不覆盖现有数据 | ✅ |
| 24 | 布局：440px 无横向滚动，底部导航固定 | ✅ |
| 25 | 布局：超长名称/备注不撑破卡片 | ✅ |
| 26 | 布局：320px 设置页（含备份面板）无横向溢出 | ✅ |

功能性结论：**日常记账主流程、编辑/删除、筛选、统计口径（周/月/全部、分类占比合计 100%）、持久化、隐私锁、数据备份/恢复都正常，未发现算错账的功能缺陷。**

边界/健壮性用例（`run-edge.mjs`，13/13）：损坏 JSON、缺字段/非法字段记录、金额极值 0.01 与 99999999.99、负结果表达式、重复自定义分类、空白名称回退、连续快速记 20 笔、未来日期、编辑中切 tab、320px 窄屏、9 位数大额布局、PIN `0000` 前导零。

---

## 4. 数据备份与恢复（本轮新增，已测试）

设置页 → **数据备份与恢复**：

- **导出**：把全部记录、自定义二级分类、版本号导出成 JSON（`format: "qingjizhang-backup"`）。支持两种保存方式：
  - `复制`：复制 JSON 到剪贴板，粘到备忘录/微信/电脑保存（WebView 里最可靠）；
  - `下载 .json`：浏览器里会触发文件下载；部分安卓 WebView 没有下载管理器，失败时用复制即可。备份只在你自己的设备上流转，不经过任何服务器。
- **导入**：粘贴备份 JSON → 点“导入”，先显示“将导入 N 笔记录，覆盖当前 M 笔”，需点“确认覆盖”才生效；非法 JSON、空备份、格式不对都会报错且**不会**动现有数据。
- 导入会整体替换记录与自定义分类（不是合并）；原始 localStorage 里那种纯记录数组也能识别。
- 数据清洗：导入时和加载本地数据走同一套 `normalizeRecords`，非法/≤0 金额、缺日期记录会被修正或丢弃（丢弃项在控制台有 warn）。

---

## 5. 首轮发现并已修复的问题

以下 3 个问题在首轮测试中暴露，现已修改 `www/index.html` 并回归通过：

### P1（高）记录缺 `date` 时明细列表渲染崩溃 —— 已修复

- 首轮现象：注入缺 `date`（或 `date: null`）的记录后，明细 0 行、筛选汇总空白，控制台
  `TypeError: Cannot read properties of undefined (reading 'localeCompare')`，`render()` 中断。
- 根因：排序里直接 `b.date.localeCompare(a.date)`。
- 修复：
  1. 新增 `normalizeRecords()`，在 `loadFromStorage` 加载时统一归一化：缺 `date` 补今天、缺 `id` 补随机 id、`name/note/time/subCategory` 兜底、`amount` 转数字，**金额非法（非有限数或 ≤0）的记录丢弃并 `console.warn`**；`category` 缺失回退“其他支出”。
  2. 排序改为防御式：`String(b.date || '').localeCompare(String(a.date || ''))`。
- 回归：缺日期的记录补为“今天”并正常显示，坏金额记录被过滤，列表/汇总/统计不再中断。

### P2（中）非法金额导致 `¥NaN` —— 已修复

- 首轮现象：`amount: 'abc'` 时合计和行金额显示 `¥NaN`，并污染统计。
- 修复：由 P1 的记录归一化在入口处拦截非法金额；同时 `formatMoney` 与 `formatShortMoney` 对非有限数回退为 `0`，作为最后一道保险。
- 回归：注入非法金额后界面显示 `¥10.00`（仅合法记录），无 `NaN`。

### P3（中）320px 窄屏 + 大额金额横向溢出 —— 已修复

- 首轮现象：320px 下汇总 `¥100000000.00` 时 `scrollWidth 442 > 320`，“累计”整列被挤出屏幕。
- 修复（`www/index.html` 样式与脚本）：
  1. `.hero-stats` 改为 `grid-template-columns: minmax(0, 1.35fr) minmax(0, 1fr) minmax(0, 1fr)`，`.hero-main-val` / `.hero-sub-val` 增加 `overflow:hidden; text-overflow:ellipsis; white-space:nowrap` 兜底。
  2. 新增 `fitHeroNumbers()`：渲染汇总时若数字超宽，按 1px 步长缩小字号（本月最小 17px、本周/累计最小 10px），尽量完整显示而不是截断；并用 `ResizeObserver` + `resize` 监听在宽度变化（横竖屏/分屏）时重新适配。
- 回归：320px 下 `¥100000000.00` 三个数值均完整显示，`scrollWidth = clientWidth = 320`；正常金额外观不变（字号恢复基准值）。
- 行为变化提示：**localStorage 里金额非法/金额 ≤0 的旧记录会在加载时被静默丢弃（控制台有 warn）**。正常 UI 录入不会产生这类数据，如你有历史手工数据需要保留，可先告诉我再调整策略。

### 顺带确认无问题

- 损坏的 localStorage JSON：不白屏，按空账本处理。
- 内部所有文本都用 `textContent` 渲染，名称/备注中的 `<img onerror>` 不会执行。
- 页面无任何网络请求、外部字体或 CDN（grep 确认无 `http(s)://`、`fetch`、`XMLHttpRequest`），删除 `INTERNET` 权限不影响运行。

---

## 6. 其他建议（体验/隐私，非缺陷，本轮未改）

1. **回到前台不会重新上锁**：锁屏只在页面加载时触发（`www/index.html` 末尾初始化处），Capacitor WebView 切后台再回来一般不会重载，与设置页“打开 App 时自动锁定”的文案不完全一致。建议监听 `visibilitychange` 或接 `@capacitor/app` 的 `appStateChange`，切后台超过 N 秒即锁。
2. **PIN 无尝试次数限制**：4 位数字 + FNV 哈希，连点即可穷举。家用记账够用，但要防“拿到手机的人”，建议错 5 次后延时/锁定。
3. ~~**没有导出/备份**~~ —— 已采纳，见第 4 节（导出/导入 JSON，纯本地）。
4. **`allowBackup`**：Capacitor 默认 `android:allowBackup="true"`，系统云备份可能把账本带出设备。若“纯本地”是卖点，建议 manifest 设 `android:allowBackup="false"`。

---

## 7. 复跑测试

```bash
cd /home/y/AndroidStudioProjects/qingjizhang-android
node .harness/run-tests.mjs   # 核心 26 项，截图在 .harness/shots/
node .harness/run-edge.mjs    # 边界 13 项
node .harness/diag.mjs        # 大额溢出元素定位
```

（脚本内含临时静态服务器与 headless Chrome 启动，无需开机模拟器。若 `npm install` 遇到 `EROFS` 只读报错，是因为 `~/.npm` 不可写，可加 `--cache .harness/.npm-cache --logs-dir .harness/npm-logs`，本机就是这样装好的 Capacitor 依赖。）

## 8. 截图

| 截图 | 内容 |
| --- | --- |
| `.harness/shots/01-records.png` | 明细页（分组、日小计、筛选） |
| `.harness/shots/02-add.png` | 记一笔（分类、金额键盘、日期） |
| `.harness/shots/03-stats.png` | 统计页（周趋势、分类占比） |
| `.harness/shots/04-stats-month.png` | 统计页月趋势 |
| `.harness/shots/05-settings.png` | 设置页（隐私锁、备份/恢复、清空） |
| `.harness/shots/06-narrow-320.png` | 320px 明细 |
| `.harness/shots/07-narrow-stats.png` | 320px 统计 |
| `.harness/shots/08-big-amount-320.png` | 320px 大额金额（修复后） |
| `.harness/shots/09-diag-big.png` | 320px 大额金额诊断（修复后，三列均完整显示） |
| `.harness/shots/10-backup-export.png` | 备份导出面板（JSON 预览、复制、下载） |
