# 轻记账 · Qingjizhang

一个**纯本地离线**的个人记账 App：单页 Web 应用 + Capacitor 6 Android 壳，**零联网权限**，所有账目只存在你自己的手机里。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Android](https://img.shields.io/badge/Android-6.0%2B%20(API%2022)-green.svg)](#安装)
[![No Network](https://img.shields.io/badge/permissions-none%20(storage%20only)-brightgreen.svg)](#隐私)

## 截图

| 明细 | 记一笔 | 统计 | 设置 / 备份 |
|:---:|:---:|:---:|:---:|
| ![](docs/screenshots/records.png) | ![](docs/screenshots/add.png) | ![](docs/screenshots/stats.png) | ![](docs/screenshots/settings.png) |

## 功能

- **记一笔**：内置计算器键盘（`10+5` 直接求值）、一/二级分类（二级可自定义）、记账日期可回填
- **明细**：按日期倒序分组、日小计、时间 × 分类组合筛选
- **统计**：区间合计 / 笔数 / Top 分类占比、二级分类明细、周 / 月趋势柱状图
- **编辑与删除**：回填后修改金额、名称、备注、分类、日期
- **隐私锁**：4 位 PIN，重启自动锁屏，数据在锁屏后仍完好
- **备份 / 恢复**：导出 JSON（含自定义分类）可复制或下载；导入二次确认，非法文件拒绝覆盖
- **纯前端实现**：全部逻辑在单个 `www/index.html` 里，数据存 `localStorage`，无后端、无账号、无遥测

## 隐私

这是本项目最核心的设计约束，不是宣传话术：

- `android/app/src/main/AndroidManifest.xml` **不含 `INTERNET` 权限**，系统层面禁止发起任何网络请求：

  ```bash
  grep -n "android.permission.INTERNET" android/app/src/main/AndroidManifest.xml || echo '无联网权限 ✅'
  ```

- 没有任何第三方 SDK、统计、崩溃上报
- 账目数据存于 WebView 的 `localStorage`，卸载 App 即清除
- 用户输入一律按纯文本渲染，已覆盖 XSS 用例

## 安装

到 [Releases](https://github.com/wuqi001s/qingjizhang-android/releases) 下载 `qingjizhang-1.0.apk`（约 2.9MB，release 签名），传到手机安装即可。

> 要求 Android 6.0（API 22）及以上。
> 如果手机里装过旧的 **debug** 版，签名不同无法覆盖升级——请先在旧版「设置 → 导出」备份，卸载后装新版，再「导入」。

## 从源码构建

```bash
npm install
npx cap copy android      # 把 www/ 同步进 Android 工程
npx cap open android      # 用 Android Studio 打开，Build → Build APK(s)
```

完整流程（含命令行打包、zipalign、apksigner 签名与验证）见 **[docs/PACKAGING.md](docs/PACKAGING.md)**。

## 项目结构

```
www/index.html              # 全部前端逻辑与样式（单文件，约 2900 行）
android/                    # Capacitor 6 Android 工程（已移除 INTERNET 权限）
docs/PACKAGING.md           # 打包 / 签名指南
docs/TEST-REPORT.md         # 测试报告（26/26 核心用例 + 13/13 边界用例通过）
docs/screenshots/           # README 截图
capacitor.config.json       # Capacitor 配置
```

## 测试

`docs/TEST-REPORT.md` 记录了完整测试过程：headless Chrome（真实 Chromium 引擎）按手机视口驱动真实点击/输入，核心功能 26/26、边界健壮性 13/13 通过，首轮发现的 3 个问题已修复并回归。

> 本机缺少 `/dev/kvm`，x86_64 模拟器只能软件模拟并会把系统拖到卡死，因此改用 headless Chrome 直跑 `www/`。

## 贡献

欢迎提 Issue / PR。注意两条硬约束：**不要引入任何联网能力**，**不要引入第三方追踪 SDK**。

## License

[MIT](LICENSE)
