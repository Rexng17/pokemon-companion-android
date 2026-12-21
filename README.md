# 弱点图鉴 · TypeDex

**边玩 Pokémon Champions，边看对手弱点。**

非官方 Android 助手。选队时查看六只对手的弱点，双打时在浮窗切换进攻、防守和弱点，参考伤害范围和出手顺序。

[**下载 1.2.2 预览版 APK**](https://github.com/Rexng17/pokemon-companion-android/releases/download/v1.2.2/pokemon-companion-1.2.2-preview.apk) · [SHA-256](https://github.com/Rexng17/pokemon-companion-android/releases/download/v1.2.2/pokemon-companion-1.2.2-preview.apk.sha256) · [更新说明](https://github.com/Rexng17/pokemon-companion-android/releases/tag/v1.2.2) · [反馈问题](https://github.com/Rexng17/pokemon-companion-android/issues/new/choose) · [English](README.en.md)

欢迎用【腾讯文档】宝冠军助手问题收集表将问题发给我 https://docs.qq.com/form/page/DSmt0dnR6T01sVW5I



**Android 8.0 及以上 · 约 45.1 MiB**。本版使用独立包名 `com.pocketdex.champions.preview`，可与 0.7.2、0.10.0 并排安装。无需卸载旧版，收藏和设置各自保留。

**1.2.2 修复浮窗无法贴顶的问题。** 全屏时向上拖动标题，松手后会保存位置。可见状态栏、挖孔和底部手势区仍会留出空间。已安装 1.2.1 预览版可直接覆盖更新。

自动登记 6 只需要开启对应的无障碍服务。识别在本机完成，基础功能无需密钥。可选的 DeepSeek 分析需自备密钥，确认后会发送我方配置和公开双打参考数据，费用由个人账户承担。

## 第一局怎么用

1. 在 App 的「悬浮助手」中开启浮窗，按提示允许「显示在其他应用上层」。
2. 返回横屏游戏，进入选队、查看状态/能力或双打对战画面。
3. **等画面停稳，再点浮窗上的「识别」**，按系统提示授权截取目标画面。每次只取一张画面，随后结束截屏。
4. 查看结果。选队/状态页读取右侧六只对手；对战页读取右上角两只对手。点卡片可以查看详情或更正。
5. **开战、换人或形态变化后，再点一次识别。** 浮窗展示的是上次点击的结果。

拖动标题可移动浮窗；两指在浮窗内捏合可缩小、张开可放大。「−」收起；「⋯」可手动查询、导入截图或关闭。横竖屏分别记住大小和位置。

## 试用前知道这些就够了

- **识别范围**：目前按三种中文横屏游戏页面适配；其他布局、画面遮挡、相似形态可能识别不准。英文界面已经可用，英文游戏截图的识别仍待验证。设置入口为首页右上角「☰ → 语言 / Language」。
- **弱点含义**：按宝可梦基础属性计算，不包含特性、道具、天气、场地或临时属性变化。它是相性速查，不是完整伤害计算器。
- **热门四招**：来自 [Pokémon Champions Battle Data](https://championsbattledata.com/) 的双打使用率，不能代表这个对手实际携带的四招。首次查询需要联网；已有有效缓存时可离线查看。详情中的「数据说明」保留日期与统计范围。
- **无广告**：0.7.2 不展示广告，也不包含广告 SDK；首次启动和之后打开都会直接进入图鉴首页。
- **版本状态**：0.7.2 为早期试用版。不同手机的悬浮权限、双指操作和截图授权仍需要更多实际反馈。请参阅[隐私说明](PRIVACY.md)。

## 用完告诉我这三件事

**能不能顺利安装？常见对手认得准不准？浮窗会不会挡住操作？**

欢迎在 [Issues](https://github.com/Rexng17/pokemon-companion-android/issues/new/choose) 提交问题或建议。请写上手机型号、Android 版本、App 版本、出现问题的页面，以及具体操作。截图是可选的，提交前请遮住昵称和通知等个人信息。没有 GitHub 账号也可以把这些信息发给分享此工具的人，由对方转交。

后续版本会继续放在 [Releases](https://github.com/Rexng17/pokemon-companion-android/releases)。目前需手动下载更新；同包名、同签名且版本号合适时可覆盖安装。遇到签名冲突先反馈，卸载会清除本地收藏和设置。

## 来源与声明

这是独立的非官方爱好者工具，与 Pokémon、Nintendo、Creatures、GAME FREAK 或 The Pokémon Company 没有关联或官方背书。相关角色、图像和商标归各自权利人所有。

图鉴整理自神奇宝贝百科和 PokéAPI，双打招式统计来自 Pokémon Champions Battle Data。具体来源、许可和修改说明见 [CREDITS.md](CREDITS.md)。本仓库用于发布试用安装包、使用说明和收集反馈；没有为第三方资料授予额外使用权。
