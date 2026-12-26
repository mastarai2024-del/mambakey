# MambaKey v1.9.18 · 行程、充电和我的改版，修复停车后仍显示 D 挡

收到当前车辆上报的 P 挡后，首页会切回驻车视图。迟到的旧 D 挡不会再把页面切回行驶中。车速降到 0 时，应用仍等车辆报告实际挡位。车况过期会提示「挡位待更新」。如果蓝牙和云端信息暂时不一致，部分操作会显示「控制待同步」，请等车况确认后再操作。

**行程**页可按日期查看行驶和停车的用电情况，展开时间轴看每一段记录。周视图和日历都不能选未来日期。

**充电**页的地图只展开选中站的详情，点开就能看枪位，切到列表能比较附近的站。账本可按全部、家充或公充分别看电量、费用和曲线。手动补记时，负数和填反的起止电量会提示改正后再保存。

「**我的**」里的常用设置分成六类，支持搜索后直达。进入「应用与设置 → 关于 MambaKey」可以检查更新，有新版时才会显示「立即更新」。

## 如何升级到 v1.9.18

- **v1.9.16、v1.9.16-h1 和 v1.9.17** 可在旧版「我的」中打开「关于 MambaKey」更新页面，获取三页改版和挡位显示修复。三端热更新都要求原安装包的构建号至少为 26122601。
- **安卓建议用 APK 覆盖安装**，无需卸载。完整版还修复了蓝牙挡位恢复有效时可能漏刷的问题，并在保存账单时再次核对输入。只热更新页面不会改变这两处处理。
- **v1.9.15 及更早版本** 需要先安装 v1.9.18 完整版，补齐签到和公共充电结果核对功能。Pura X 从 v1.9.16 升级时，若需外屏快控与演示状态同步，也请安装鸿蒙完整版。
- **装好 v1.9.18 完整版后**无需再更新页面。两个热更新文件由应用自动读取和校验，不用手动下载。升级前请备份重要记录。

### 安装完整版

1. Android 可在应用内更新，或下载 APK 核对校验值后直接覆盖安装。
2. iOS 可使用[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)，也可以下载未签名 IPA。请沿用原应用标识和签名身份重新签名安装。
3. HarmonyOS NEXT 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.18/MambaKey_v1.9.18_b26122606.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.18/MambaKey_v1.9.18_iOS_b26122606_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.18/MambaKey_v1.9.18_HarmonyOS_PuraX_b26122606_unsigned.hap)

## 文件校验值（SHA-256）

```text
fb676f0d3f27c78fd66eb98355b8133ac53474ef9b742393c858678e3c92ea82  MambaKey_v1.9.18_b26122606.apk
68ce596d63186d01d8772019097467154d6e9b37c17f0d403ed0d3c0c544a282  MambaKey_v1.9.18_iOS_b26122606_unsigned.ipa
cdab05ddb854261419c583bac9a4dcb67431d1712fbf80fd97cf5c9c34c7de36  MambaKey_v1.9.18_HarmonyOS_PuraX_b26122606_unsigned.hap
36d0b49f68556d336ca9cc00c02645b40045a5e451e797539743546008da2290  web-bundle.mkota
c044cd355037fbcd74fba7df88139b3f037d281ed4094cf6bdde63403a8b40fd  web-ota-manifest.json
```
