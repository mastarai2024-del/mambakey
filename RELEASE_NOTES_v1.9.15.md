# MambaKey v1.9.15 · 行驶中拦截尾门操作，切车后核对预约和桌面控车对象

## 如何升级到 v1.9.15

三端都改了后台控车、桌面组件或预约功能。**v1.9.15 之前的版本（含 v1.9.14）须先安装 v1.9.15 完整版**，构建号 `26122510`。升级前请备份重要记录。

1. **Android** 可在「我的 → 关于 MambaKey」点「立即更新」，也可以下载 APK，核对校验值后直接覆盖安装，无需卸载或重签。
2. **iOS** 可通过[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)或下载未签名 IPA，沿用原应用标识和签名身份重新签名安装。
3. **HarmonyOS NEXT** 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

真实模式启动后会自动检查更新，安装前仍需你确认。装好完整版后，可在「我的 → 关于 MambaKey」检查并获取配套热更新 `v1.9.15-h1`（构建号 `26122511`）。热更新文件由应用校验和加载，无需手动安装。

## 本版更新

- **安卓离车提醒**。刚收到行驶挡位时，时间更早或相同的停车记录不会触发补锁。同一辆车用两个账号，桌面和通知也会拦住行驶中操作尾门。车已锁、尾门仍开着时，提醒会保留。
- **安卓车况核对**。离车后首次检查和后续补查都要核对车况。车门和尾门状态不全、车辆不符或查询报错时，不会据此补锁或确认哨兵已开启。
- **预约空调**。安卓切换车辆后重新设置同一时段，原来的闹钟不会提前启动新车空调。单次预约延误超过 30 分钟会自动关闭，不顺延到第二天。保存或启停失败时，两条预约仍按原设置显示，编辑内容也会保留。
- **调温和运行时间**。例如设置运行 90 分钟，过了 23 分钟再调温，按剩余 67 分钟发送。需要同时下发时长的车型，无法核实时会提示刷新车况。
- **鸿蒙**。桌面卡片仍显示上一辆车时会先更新。自动哨兵会核对蓝牙锁车和联网控制是否为同一辆车。切换联网车辆不再打断蓝牙钥匙切换。后台续期会保留其他账号的新登录。空调分两步执行时，启动和调温的结果都会核对，预约调温失败也会在主页提示。
- **iOS**。锁态未知时，桌面组件不再显示已闭锁。重新登录后，旧的车辆列表不会改回之前的选车。启动时暂时读不到账号会保留原预约，取消第一条也不影响第二条。预约已发出时可刷新车况确认。
- **鸿蒙和 iOS**。唤醒车辆期间切换账号或车辆，原来的控车请求会停止重试。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.15/MambaKey_v1.9.15_b26122510.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.15/MambaKey_v1.9.15_iOS_b26122510_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.15/MambaKey_v1.9.15_HarmonyOS_PuraX_b26122510_unsigned.hap)

## 文件校验值（SHA-256）

```text
453eda592137dc5d63b1aed6c29b12dee4a4adf2a1585d94c7e73d925b6a2a4a  MambaKey_v1.9.15_b26122510.apk
107cdcb92c8d29c20566c5d4f3e7bdc6a4ea2b81d5bf34817ebf7748cf10cbc5  MambaKey_v1.9.15_iOS_b26122510_unsigned.ipa
e62348847df6c6b53ffce5d1be191dc509478ed1e7db06407e8c01adff03cd8a  MambaKey_v1.9.15_HarmonyOS_PuraX_b26122510_unsigned.hap
e667f2d08737323d89a465883f38a54fddb5fc8c57928367606c2aa077492eb5  web-bundle.mkota
1bd15f87e67648dee63053207fd5575c222c89321588a6823cb569dd55dd1922  web-ota-manifest.json
```
