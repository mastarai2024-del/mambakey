# MambaKey v1.9.22 · 保存空调预约前，一眼核对时间和时长

设置工作日预约时，保存按钮上方会一直显示「工作日 08:05 · 24℃ · 30分钟」这样的摘要。改成 150 分钟，摘要也会跟着变。只改出发时间，原来的温度、时长和开关状态都会保留。保存后，灰点表示未启用，绿点表示已启用。

安卓小屏的登录按钮和底栏避开系统手势区。调整显示大小时，正在编辑的预约会留在原处。折叠屏展开后，空调面板分两栏显示，座椅和预约可以直接打开。鸿蒙方形外屏的完整页面补上了续航和电量，选时长时也能同时看到六个选项和保存按钮。

首页前四个快捷键按编辑顺序排列。移出哨兵快捷键时，应用会提醒你去「车辆与安全」找开关。后挡除雾图标增加车窗轮廓，方便和极速升温区分。

## 如何升级到 v1.9.22

**安卓旧版请先覆盖安装 v1.9.22 完整版**。这次调整显示大小时保留编辑内容，需要更新安卓原生程序。请先备份重要记录，保留原应用和数据，打开「我的 → 应用与设置 → 关于 MambaKey」，按提示安装。

**iOS 和鸿蒙已安装 v1.9.20 或 v1.9.21 正式完整版的用户可直接热更新**，无需重新签名。更早版本请先安装 v1.9.22 完整版，沿用原应用标识和签名身份自行签名。热更新不会延长签名有效期。

三端完整版均已包含本次页面更新，安装后无需重复更新。

### 安装完整版

1. Android 可在应用内更新，或下载 APK 核对校验值后直接覆盖安装。
2. iOS 可使用[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)，也可以下载未签名 IPA。请沿用原应用标识和签名身份重新签名安装。
3. HarmonyOS NEXT 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.22/MambaKey_v1.9.22_b26122812.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.22/MambaKey_v1.9.22_iOS_b26122812_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.22/MambaKey_v1.9.22_HarmonyOS_PuraX_b26122812_unsigned.hap)

## 文件校验值（SHA-256）

```text
bf3de5aba06129c40677716357684c41c08284a45dce55f336e6b71f83c31fff  MambaKey_v1.9.22_b26122812.apk
fbdcc6e0210099d53e33b5efb3870a7b7b524c2363bb0f96783ec900392b9d9c  MambaKey_v1.9.22_iOS_b26122812_unsigned.ipa
52a627a3f9c27216502682d927f2ef4071f6516a07e7ab77abab7565fcc9acfb  MambaKey_v1.9.22_HarmonyOS_PuraX_b26122812_unsigned.hap
772c16e87825ef8981c1e32aafb0a430ec20b0595edae9209d5a69c040ec0e9c  web-bundle.mkota
865ae4f85cdebb58c179b976d3bb2bfe350faeadf7e5f4fa5603d6f2299bba20  web-ota-manifest.json
```
