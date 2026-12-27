# MambaKey v1.9.21 · 空调调温和定时更顺手，首页只留一个哨兵开关

点首页的温度打开「空调与座舱」。车内外温度、设定温度和空调状态放在一起。拖动刻度调温，点时长按钮设置运行时间。座椅加热、通风和两组预约各有入口，调整后可以回到空调面板。

把哨兵放进快捷栏后，下方的「车辆与安全」就不再重复显示开关。把它移出快捷栏，开关会回到列表里。离车自动开启哨兵的设置保持不变。

首页的空调和快捷操作下方去掉了多余的两条线。车况与胎压仍可从车模旁或「车辆与安全」打开。

## 如何升级到 v1.9.21

**已安装 v1.9.20 正式完整版的车友可直接热更新**，包括已更新到 v1.9.20-h1 的用户。打开「我的 → 应用与设置 → 关于 MambaKey」，按提示更新即可。iOS 和鸿蒙无需为这次热更新重新签名。已安装 v1.9.21 完整版的用户无需再更新一次。

**v1.9.19 及更早版本、构建号 26122703 的测试版请先安装 v1.9.21 完整版。** 三端热更新要求原生构建号至少为 26122704。更早的安装包缺少保存锁车、解锁电量的能力。升级前请备份重要记录，保留原应用并覆盖安装。

### 安装完整版

1. Android 可在应用内更新，或下载 APK 核对校验值后直接覆盖安装。
2. iOS 可使用[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)，也可以下载未签名 IPA。请沿用原应用标识和签名身份重新签名安装。
3. HarmonyOS NEXT 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_b26122802.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_iOS_b26122802_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_HarmonyOS_PuraX_b26122802_unsigned.hap)

## 文件校验值（SHA-256）

```text
9accb346ff6a5efdbe4a4652559beb1fbe13c3733f11474f1406d6b4f4579357  MambaKey_v1.9.21_b26122802.apk
1d4ecf42301a9fd8eddf78b1133cb967c1aa80f8bd92c19f8cc1fcfed05976f0  MambaKey_v1.9.21_iOS_b26122802_unsigned.ipa
ac9def11602d344e7f2e6bb22cedb07db7983cfebef2b2c57c7a4c201b26a917  MambaKey_v1.9.21_HarmonyOS_PuraX_b26122802_unsigned.hap
cfce789854f2603e9225cbd06748d2851a8416379303221d2fb5ae7caa884db5  web-bundle.mkota
69c96697c17d7c4c077d3fdd66b0cb04e3f282ff9315deded7b3434e60327c50  web-ota-manifest.json
```
