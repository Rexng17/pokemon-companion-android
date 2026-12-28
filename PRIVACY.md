# TypeDex · 权限与隐私 / Permissions and privacy

## 1.7.5 预览版

画面适配在手机上保存不同屏幕尺寸对应的模式和选区坐标。手动校准不会保存游戏截图。

查询图鉴和手动计算伤害无需开启悬浮窗、屏幕共享或无障碍服务。可在 Android 设置中撤销已授予的权限。

| 功能 | 需要的授权和数据用途 |
| --- | --- |
| 浮窗识别 | 悬浮权限用于显示工具，前台服务和通知用于维持会话。普通模式经系统授权后按需取帧，同一次授权可复用。识别在本机完成，画面只在内存中处理。 |
| 自动登记 6 只 | 发起自动登记后，无障碍服务按顺序点击盒子左侧队伍行。助手通过当前截屏模式获取画面，在手机上用 PaddleOCR 和 ML Kit 核对招式与特性。 |
| 录屏兼容 | Android 11 及以上，开启应用同名的无障碍服务会同时授权手势和截屏。仅在应用内开启录屏兼容并发起识别或登记时，服务才按需截取全屏。切回普通模式会停止使用无障碍截屏。服务不读取窗口节点，不订阅无障碍事件。Android 8～10 仅支持登记手势。 |
| 单打与双打统计 | 刷新排行、查看热门招式或对手资料时，应用按赛制、赛季或宝可梦编号向 `championsbattledata.com` 查询统计。换招推荐在手机上筛选。 |
| DeepSeek 分析 | 仅在确认发送后，手机才会向 `api.deepseek.com` 发送我方配置、可选形态、候选招式和当前赛制的公开参考数据，不包含截图、诊断日志或登记的对手。分析可能调用联网搜索并产生费用。个人密钥由 Android Keystore 管理的密钥加密保存，可在应用内删除。撤销密钥需到服务商处操作。 |

队伍、收藏和设置保存在本机。公开 Issues、QQ 群和第三方表单均不适合提交密钥或个人信息。安全问题请[私密报告](SECURITY.md)。

### 诊断记录

预览版会在应用私有缓存中保留近期运行记录，便于排查识别失败、自动登记中断和闪退。日志不会自动上传。

- **记录内容**包括时间、机型、系统与应用版本、赛制、截屏方式、画面尺寸、定位坐标、识别数量、耗时和错误类别。
- **排除内容**包括截图、原始识别文字、昵称、队伍名、设备唯一标识、密钥和完整崩溃堆栈。
- **保存期限**取决于使用频率。缓存最多两段，每段 256 KB，写满后轮换。系统可能提前清理，用户也可在 Android 设置中清除应用缓存。
- **自愿导出**时，从主界面设置或浮窗「⋯ → 设置与诊断」点「导出诊断日志」，在系统文件选择器中选本机目录。导出的文本由你保管，清理应用缓存不会删除该文件。分享前请检查内容，只摘取必要的几行。

## Preview

Screen fit stores the selected mode and crop coordinates locally for each display size. Manual calibration does not save a screenshot. In version 1.7.5, manual lookups and calculations work without screen capture or accessibility access. The overlay uses a foreground service. A capture session can be reused for scans. Images are processed in memory on the device. Team registration taps six rows using an accessibility service. PaddleOCR and ML Kit check moves and abilities on the device. On Android 11 and later, one Accessibility switch grants both gestures and screenshots. The service captures full-screen frames only when you enable recording mode in the app and request a scan or registration. It does not subscribe to accessibility events or read window nodes. On Android 8–10 the service only dispatches team registration gestures. Standard scans use Android screen sharing.

Rankings, move suggestions and opponent details query `championsbattledata.com` by format, season or Pokémon ID. The app filters move suggestions locally. After confirmation, DeepSeek analysis sends your team, possible forms, moves and public data for your format to `api.deepseek.com`. Screenshots, diagnostic logs and registered opponents stay out of the request. Web search and provider charges may apply. Your key is encrypted on the device. Revoke it with the provider if exposed. [Report security issues privately](SECURITY.md).

### Diagnostic logs

The preview keeps recent diagnostics in its private app cache. It never uploads them automatically. Logs include timestamps, the phone model, Android and app versions, battle format, capture mode, image dimensions, coordinates, scan counts, timings and error categories. They exclude screenshots, raw recognized text, nicknames, team names, unique device identifiers, API keys and full crash traces.

The cache rotates between two files of up to 256 KB each. Android may clear the cache, or you can clear it in system settings. To export a log, use the home screen settings or the overlay’s **⋯ → Settings & logs** menu and choose a local folder. You control the exported text file. Clearing the cache leaves that copy in place. Review it before sharing and send only the relevant lines.
