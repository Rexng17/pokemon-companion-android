# 资料来源与第三方说明 / Credits

TypeDex 1.7.5 · Android

## 图鉴与属性 / Reference data

- [神奇宝贝百科：宝可梦列表（Champions）](https://wiki.52poke.com/zh-hans/宝可梦列表（Champions）)：名录、形态及属性的来源，整理快照为 2026-12-05。文字表格由神奇宝贝百科贡献者提供，采用 [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)；本应用将其筛选、整理为离线查询资料与名称映射。相应改编资料沿用该许可，保留非商业和相同方式共享要求。原页面中的图片具有独立权利，不因文字许可而取得使用授权。
- [PokéAPI](https://github.com/PokeAPI/pokeapi/tree/master/data/v2/csv)：多语言名称、基础属性相性和招式中文名；处理为离线名称表及相性查询数据。版权属于 Paul Hallett 与 PokéAPI contributors，采用 BSD-3-Clause；[完整许可](notices/PokeAPI-LICENSE.txt)。

52Poké Wiki contributors provide the Champions roster, form and type text under CC BY-NC-SA 3.0. The 2026-12-05 snapshot was selected and transformed into offline lookup data and name mappings; those adaptations retain the same license. PokéAPI supplies multilingual names and type relations under BSD-3-Clause. These data licenses do not grant rights to Pokémon artwork or trademarks.

## 单打与双打统计 / Singles and doubles statistics

[Pokémon Champions Battle Data](https://championsbattledata.com/) 提供单打和双打排行、常用招式和加点参考。应用按赛制分别保存部分统计快照，可联网刷新。热门配置仅供估算，实际对手可能采用其他配招。

[API 文档](https://championsbattledata.com/api_guide) · [API 使用规则](https://championsbattledata.com/api-rules/)

Pokémon Champions Battle Data supplies rankings, move usage and common stat spreads for singles and doubles. Each format has its own offline snapshot. You can refresh the statistics online. An opponent’s actual build may differ.

## 伤害计算 / Damage calculation

伤害计算使用 [Smogon Damage Calculator](https://github.com/smogon/damage-calc) 和 [Pokémon Showdown](https://github.com/smogon/pokemon-showdown) 的相关实现与数据。APK 内附两份 MIT 许可文本。

The APK includes the MIT license notices for Smogon Damage Calculator and Pokémon Showdown.

## 图像与商标 / Images and trademarks

异色头像的离线匹配模板取样自[神奇宝贝百科](https://wiki.52poke.com/)的 Pokémon Champions 异色菜单图标。APK 仅包含用于识别的采样数据，未包含这批异色原图。

Offline recognition templates use sampled colors from the shiny Pokémon Champions menu icons on [52Poké Wiki](https://wiki.52poke.com/). The original shiny PNGs are excluded from the APK.

宝可梦头像来源为神奇宝贝百科；识别所用属性图标由 Pokémon Champions Battle Data 网站提供。相关角色、游戏图像与商标归 Pokémon / Nintendo / Creatures / GAME FREAK 等各自权利人所有。本工具为独立非官方作品，没有官方背书；本说明不构成这些素材的再许可或商业使用授权。

Pokémon portraits originate from 52Poké Wiki; type-icon references were obtained from Pokémon Champions Battle Data. Characters, game artwork and trademarks belong to their respective rights holders. This fan tool is unofficial and has no official endorsement. This notice does not grant redistribution or commercial rights to those assets.

## Android 组件 / Android components

- [PP-OCRv6 Small](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec_onnx/tree/b8f84f0b80c529de40b4fbb3544b84fa7233a513) 用于离线读取招式和特性。内置原始 ONNX 模型，字符表提取自同版配置文件。[Apache-2.0](notices/Apache-2.0.txt) · The ONNX model is unmodified. The character list is extracted from its configuration.
- [ONNX Runtime Android 1.23.2](https://github.com/microsoft/onnxruntime/tree/v1.23.2) · [MIT](notices/ONNXRuntime-LICENSE.txt) · [第三方声明 / Third-party notices](notices/ONNXRuntime-ThirdPartyNotices.txt)

- [AndroidX Core 1.2.0](https://developer.android.com/jetpack/androidx/releases/core)，Copyright The Android Open Source Project，Apache-2.0：[许可文本](notices/Apache-2.0.txt)。
- [Google ML Kit Text Recognition](https://developers.google.com/ml-kit/vision/text-recognition/v2/android) 用于设备端中文文字识别。Chinese text recognition runs on the device.
- Android 平台及 SDK 自带组件继续适用各自的第三方许可；上述列举不改变这些权利。

本下载仓库未将整个应用或第三方资料声明为 MIT 或其他统一开源许可。README、APK 与引用的数据、软件和图像应分别按各自权利理解。

This distribution repository does not assign a blanket open-source license to the app or its third-party content. Data, software and artwork retain their respective terms.

## 浮窗图标 / Overlay icons

浮窗使用 [Lucide](https://lucide.dev/) 图标和 Figma Simple Design System 组件。[图标许可 / Icon license](notices/Lucide-LICENSE.txt)
