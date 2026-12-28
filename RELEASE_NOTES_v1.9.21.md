# MambaKey v1.9.21 · 空调调温和定时更顺手，首页只留一个哨兵开关

点首页的温度打开「空调与座舱」。车内外温度、设定温度和空调状态放在一起。拖动刻度调温，点时长按钮设置运行时间。座椅加热、通风和两组预约各有入口，调整后可以回到空调面板。即使关闭空调，首页「全车座椅」也能看到还有几席在加热或通风。

保存预约时，提示会说明这条预约是否已启用。保存或切换预约后，首页立即显示已开启的预约中最早的时间。关闭全部预约，首页就不再显示时间。

把哨兵放进快捷栏后，下方的「车辆与安全」就不再重复显示开关。把它移出快捷栏，开关会回到列表里。离车自动开启哨兵的设置保持不变。

首页去掉了快捷栏下方的两条分隔线。快捷键超过四个时，左右滑动就能看到其余按键。车况与胎压仍可从车模旁或「车辆与安全」打开。

## 如何升级到 v1.9.21

**安卓旧版请先覆盖安装 v1.9.21 完整版**，包括已更新到 v1.9.20-h1 的用户。打开「我的 → 应用与设置 → 关于 MambaKey」，按提示下载并安装。保留原应用和数据，安装前请备份重要记录。

旧版安卓同时调整屏幕分辨率和显示大小时，页面可能只显示一部分。这次修复需要更新安卓安装包，热更新无法替换这部分代码。调整显示大小前请先保存正在编辑的内容，调整后页面会重新打开。

**iOS 和鸿蒙已安装 v1.9.20 正式完整版的用户可直接热更新**，无需重新签名。更早版本请先安装 v1.9.21 完整版，按下方说明自行签名。三端安装本次完整版后都无需再更新一次。

### 安装完整版

1. Android 可在应用内更新，或下载 APK 核对校验值后直接覆盖安装。
2. iOS 可使用[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)，也可以下载未签名 IPA。请沿用原应用标识和签名身份重新签名安装。
3. HarmonyOS NEXT 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_b26122807.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_iOS_b26122807_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_HarmonyOS_PuraX_b26122807_unsigned.hap)

## 文件校验值（SHA-256）

```text
65962e1a5a64fea9e32cb9f95c8031499038a0a0c4a650e5b839c4d307624420  MambaKey_v1.9.21_b26122807.apk
b8d42e69f37924789202975bb6811443b5254f7c5e6144ce14e191396c930da4  MambaKey_v1.9.21_iOS_b26122807_unsigned.ipa
284703dc821d306b5b48430f9b297bcce44f71b01be0aff14fa29b435e5eb936  MambaKey_v1.9.21_HarmonyOS_PuraX_b26122807_unsigned.hap
e780b0f98fd972d4f2ac4fb9f0f4461066435b50a0fdbdced131dd34959da272  web-bundle.mkota
dd7ef24948bc2b02359e6036f1969d7d01f11b4de4abca977fc81cbf005781fd  web-ota-manifest.json
```
