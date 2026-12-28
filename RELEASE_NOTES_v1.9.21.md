# MambaKey v1.9.21 · 空调调温和定时更顺手，首页只留一个哨兵开关

点首页的温度打开「空调与座舱」。车内外温度、设定温度和空调状态放在一起。拖动刻度调温，点时长按钮设置运行时间。座椅加热、通风和两组预约各有入口，调整后可以回到空调面板。即使关闭空调，首页「全车座椅」也能看到还有几席在加热或通风。

保存或切换预约后，首页立即显示已开启的预约中最早的时间。关闭全部预约，首页就不再显示时间。

把哨兵放进快捷栏后，下方的「车辆与安全」就不再重复显示开关。把它移出快捷栏，开关会回到列表里。离车自动开启哨兵的设置保持不变。

首页去掉了快捷栏下方的两条分隔线。快捷键超过四个时，左右滑动就能看到其余按键。车况与胎压仍可从车模旁或「车辆与安全」打开。

## 如何升级到 v1.9.21

**已安装 v1.9.20 正式完整版的车友可直接热更新**，包括已更新到 v1.9.20-h1 的用户。打开「我的 → 应用与设置 → 关于 MambaKey」，按提示更新即可。iOS 和鸿蒙无需为这次热更新重新签名。已安装 v1.9.21 完整版的用户无需再更新一次。

安卓完整版还更新了启动底色。调整系统显示大小前，请先保存正在编辑的内容，调整后页面会重新打开。如果同时更改屏幕分辨率后画面显示不全，请重新启动应用。

**v1.9.19 及更早版本、构建号 26122703 的测试版请先安装 v1.9.21 完整版。** 三端热更新要求原生构建号至少为 26122704。更早的安装包缺少保存锁车、解锁电量的能力。升级前请备份重要记录，保留原应用并覆盖安装。

### 安装完整版

1. Android 可在应用内更新，或下载 APK 核对校验值后直接覆盖安装。
2. iOS 可使用[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)，也可以下载未签名 IPA。请沿用原应用标识和签名身份重新签名安装。
3. HarmonyOS NEXT 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_b26122805.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_iOS_b26122805_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.21/MambaKey_v1.9.21_HarmonyOS_PuraX_b26122805_unsigned.hap)

## 文件校验值（SHA-256）

```text
0ee2d267fae2504f0d956de3561f41a395876553ed17e0ff7c3833c57b114c58  MambaKey_v1.9.21_b26122805.apk
6ea09f55ad5b3ac10aabd639b4a795764d09991790db635d8dd1b03aa63955b1  MambaKey_v1.9.21_iOS_b26122805_unsigned.ipa
3b64ac97788423f99e854720b4b764645fb99bd36bee15da43194e02b1c6228c  MambaKey_v1.9.21_HarmonyOS_PuraX_b26122805_unsigned.hap
12df7ca5b1fd7ddba8442e476eb9da948d8c53c3747fbfa886dcdc9891ff7046  web-bundle.mkota
9730f5fc86b2b1494d58f0eb39e904d2e47a78ee186a29a93fd3c582efb62270  web-ota-manifest.json
```
