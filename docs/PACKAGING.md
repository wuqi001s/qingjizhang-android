# 轻记账 · 安卓独立 APK 打包指南（纯本地零联网）

> 当前状态：`android/` 工程已生成、联网权限已删除、APK 已构建并签名（见下方「现成产物」）。这份指南保留下来，方便你以后改功能后自己重新打包。

## 现成产物

- **`qingjizhang-1.0.apk`**：可直接安装的正式包，约 2.9MB，release 签名（v1/v2/v3），已无任何联网权限。构建产物不入仓库，请从 [`Releases`](https://github.com/wuqi001s/qingjizhang-android/releases) 页面下载，或按下方第 4 步自行打包。
- `android/app/build/outputs/apk/debug/app-debug.apk`：调试包，备用。
- 签名证书：`.harness/keys/qingjizhang-release.jks`（alias `qingjizhang`，密码见同目录 `README.txt`）。
  **务必保管好这个文件**：以后重新打包要用同一个签名才能覆盖升级，否则只能卸载重装（会丢本地数据）。
  ⚠️ 该证书及其密码**不在仓库里**（`.harness/` 已被 `.gitignore` 排除），请自行离线备份；不要提交到任何公开仓库。

## 第 1 步：准备工具（只需一次）

1. **Node.js（LTS）**：官网下载默认安装即可。
2. **Android Studio**：官网下载安装，首次打开按向导下载 Android SDK。
3. **JDK 17**：Android Studio 自带的 JBR 即可；或单独安装 JDK 17。

## 第 2 步：初始化/同步安卓工程

本目录已经包含 `android/` 工程。只有在你修改了 `www/` 之后才需要同步：

```bash
npm install            # 第一次才需要
npx cap copy android   # 把最新 www/ 同步进安卓工程
```

（`npx cap add android` 只在本目录还没有 `android/` 时执行一次，现在不用再做。）

## 第 3 步：确认关闭联网权限（已完成）

`android/app/src/main/AndroidManifest.xml` 里原本有一行：

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

已经删除，也可以随时用命令检查/执行：

```bash
grep -n "android.permission.INTERNET" android/app/src/main/AndroidManifest.xml || echo '无联网权限'
```

以后如果加了云端同步之类功能，需要把这行加回来。

## 第 4 步：打包

**方式 A：Android Studio（最简单）**

```bash
npx cap open android
```

等 Gradle Sync 完成 → 菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)** → 点 **locate** 找到 `app-debug.apk`，传到手机安装。

**方式 B：命令行（本项目实际使用的流程，无需打开 Android Studio）**

需要 JDK 17 + Android SDK（`platforms;android-34`、`build-tools;34.0.0`）。本仓库已把工具链放在 `.harness/` 下：

```bash
cd /home/y/AndroidStudioProjects/qingjizhang-android
npx cap copy android
export JAVA_HOME=$PWD/.harness/jdk PATH=$PWD/.harness/jdk/bin:$PATH \
       GRADLE_USER_HOME=$PWD/.harness/gradle-home ANDROID_USER_HOME=$PWD/.harness/android-home \
       ANDROID_HOME=$PWD/.harness/android-sdk HOME=$PWD/.harness/android-home
(cd android && ./gradlew assembleRelease)

BT=.harness/android-sdk/build-tools/34.0.0
$BT/zipalign -f -p 4 android/app/build/outputs/apk/release/app-release-unsigned.apk .harness/aligned.apk
export KS_PASS='<你的 keystore 密码>'   # 不要把密码写进任何被提交的文件
$BT/apksigner sign --ks .harness/keys/qingjizhang-release.jks \
  --ks-pass env:KS_PASS --ks-key-alias qingjizhang --key-pass env:KS_PASS \
  --out qingjizhang-1.0.apk .harness/aligned.apk
$BT/apksigner verify --print-certs qingjizhang-1.0.apk
```

> 注意：`HOME` 指向工作区是特殊操作，因为这台机器的真实用户目录是只读的（npm/Gradle 缓存写不进去）。换到普通电脑上不需要设置 `HOME`，只需正常安装 JDK 17 和 SDK。

## 安装到手机

1. 把 `qingjizhang-1.0.apk` 传到手机（数据线/微信文件传输/网盘均可）。
2. 点击安装，若提示“允许安装未知来源应用”就允许。
3. 若手机里装过旧的 debug 版，签名不同会提示升级失败——先卸载旧版。**卸载会清空本地账本，请先在旧版设置页「导出」备份，装好新版后再「导入」。**

## 以后想修改功能或界面

```bash
# 改 www/index.html 后：
npx cap copy android
# 然后按上面第 4 步重新打包；用同一个 keystore 签名即可覆盖升级，数据保留
```
