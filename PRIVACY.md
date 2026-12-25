# TypeDex · 权限与隐私 / Permissions and privacy

## 1.5.9 预览版

查询图鉴和手动计算伤害无需开启悬浮窗、屏幕共享或无障碍服务。可在 Android 设置中撤销已授予的权限。

| 功能 | 需要的授权和数据用途 |
| --- | --- |
| 浮窗识别 | 悬浮权限用于显示工具，前台服务和通知用于维持会话。普通模式经系统授权后按需取帧，同一次授权可复用。识别在本机完成，画面只在内存中处理。 |
| 自动登记 6 只 | 发起自动登记后，无障碍服务按顺序点击盒子左侧队伍行。助手通过当前截屏模式获取画面，在手机上用 PaddleOCR 和 ML Kit 核对招式与特性。 |
| 录屏兼容 | Android 11 及以上，开启应用同名的无障碍服务会同时授权手势和截屏。仅在应用内开启录屏兼容并发起识别或登记时，服务才按需截取全屏。切回普通模式会停止使用无障碍截屏。服务不读取窗口节点，不订阅无障碍事件。Android 8～10 仅支持登记手势。 |
| 双打统计 | 刷新排行或查看热门招式（包括录入换招推荐）时，应用按赛季或宝可梦编号向 `championsbattledata.com` 查询统计。招式筛选在手机上完成。 |
| DeepSeek 分析 | 仅在确认发送后，手机才会向 `api.deepseek.com` 发送我方配置、可选形态、候选招式和公开双打参考数据，不包含截图或登记的对手。分析可能调用联网搜索并产生费用。个人密钥由 Android Keystore 管理的密钥加密保存，可在应用内删除。撤销密钥需到服务商处操作。 |

队伍、收藏和设置保存在本机。升级后首次启动会清理应用内的旧缓存文件，之前手动保存到其他位置的文件不受影响。公开 Issues、QQ 群和第三方表单均不适合提交密钥或个人信息。安全问题请[私密报告](SECURITY.md)。

## Preview

In version 1.5.9, manual lookups and calculations work without screen capture or accessibility access. The overlay uses a foreground service. A capture session can be reused for scans. Images are processed in memory on the device. Team registration taps six rows using an accessibility service. PaddleOCR and ML Kit check moves and abilities on the device. On Android 11 and later, one Accessibility switch grants both gestures and screenshots. The service captures full-screen frames only when you enable recording mode in the app and request a scan or registration. It does not subscribe to accessibility events or read window nodes. On Android 8–10 the service only dispatches team registration gestures. Standard scans use Android screen sharing.

Doubles rankings and move suggestions query `championsbattledata.com` by season or Pokémon ID. The app filters suggestions locally. After confirmation, DeepSeek analysis sends your team, possible forms, moves and public doubles data to `api.deepseek.com`. Screenshots and registered opponents stay out of the request. Web search and provider charges may apply. Your key is encrypted on the device. Revoke it with the provider if exposed. The first launch after an update cleans up old cache files. Files you saved elsewhere remain untouched. [Report security issues privately](SECURITY.md).
