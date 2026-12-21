# TypeDex · 弱点图鉴

**Keep your opponent’s type weaknesses beside the game.**

An unofficial Android companion for Pokémon Champions. Check weaknesses during team selection, then switch between attack, defense and weaknesses in the doubles overlay.

[**Download the 1.2.3 preview APK**](https://github.com/Rexng17/pokemon-companion-android/releases/download/v1.2.3/pokemon-companion-1.2.3-preview.apk) · [SHA-256](https://github.com/Rexng17/pokemon-companion-android/releases/download/v1.2.3/pokemon-companion-1.2.3-preview.apk.sha256) · [Release notes](https://github.com/Rexng17/pokemon-companion-android/releases/tag/v1.2.3) · [Feedback](https://github.com/Rexng17/pokemon-companion-android/issues/new/choose) · [简体中文](README.md)

[Permissions and privacy](PRIVACY.md#preview) · [Security reports](SECURITY.md)

**Android 8.0+ · 45.1 MiB**. The installed app appears as *Type Dex Preview* and uses `com.pocketdex.champions.preview`. Keep 0.7.2 or 0.10.0 installed alongside it. Each app has its own favorites and settings.

**The 1.2.3 preview disables diagnostic logging.** The settings and overlay menus no longer show the export option. Install directly over preview 1.2.2. The first launch clears old diagnostic caches and keeps your teams, favorites, settings and previously exported files.

Enable the corresponding accessibility service to scan all six team members from the box. Recognition runs on your phone without an API key. Optional DeepSeek analysis uses your own key and sends your team and public doubles data after confirmation. Your provider may charge for this request.

[Previous preview 1.2.2](releases/1.2.2.md) · [Older build 0.10.0](releases/0.10.0.md) · [Older build 0.7.2](releases/0.7.2.md)

## Get started with the preview

1. Download the APK above and check its SHA-256 before installing. The Pokédex and manual damage calculator work without capture permissions.
2. Enable the overlay from the home screen. Wait for the game screen to settle, then tap **Scan**. Scan again after a switch.
3. To register your team, show all six portraits in the left column of the box and select **Auto-register 6** from the overlay tools. Long-press to check without saving.

<details>
<summary>Older builds (0.7.2 and 0.10.0)</summary>

## Features and instructions for 0.7.2

| When you use it | What you see |
| --- | --- |
| Team selection or the status/ability screen | Six opponents in two columns, with 4× weaknesses first |
| A doubles battle | Two active opponents, their weaknesses, and popular moves with usage percentages |
| Looking up a Pokémon | Offline search by name, number or type; forms, resistances, immunities and favorites |
| A scan needs correcting | Tap a card to choose the correct Pokémon, or select one or two types manually |

Recognition and type lookups run on your phone. Captured frames are processed in memory without being saved or uploaded. Drag the title to move the overlay and pinch with two fingers to resize it. The interface supports English and Simplified Chinese.

**Current scan calibration is for three Chinese landscape game layouts. English UI support does not mean English game screenshots have been validated.** Manual lookups work in either UI language.

## Previous 0.10.0 debug build

[Download APK](downloads/TypeDex-0.10.0-auto-register-debug.apk) · [SHA-256 checksum](downloads/TypeDex-0.10.0-auto-register-debug.apk.sha256) · [Full release notes](releases/0.10.0.md)

On top of the 0.7.2 opponent scanning, reference and popular moves, this build adds **Auto-register 6**: on the box / held-item screen, one tap reads all six of your Pokémon's stat points, four moves, ability, form and nature arrows, then writes them into the damage calculator. A bundled ML Kit Chinese OCR model is included, so the APK grows to about 46 MB.

It also asks for an accessibility service that **only performs fixed-coordinate taps and never reads screen text**. Low-confidence fields are marked as "to confirm" instead of being filled silently. Recognition still runs on your phone; captured frames are not saved or uploaded.

Note: this is a development debug build. Its internal version name is now `0.10.0` (versionCode 22). It uses the same package ID as 0.7.2 but a different signature, so it cannot install over 0.7.2 directly. If Android reports a signature conflict, check the download source before uninstalling. Uninstalling clears local favorites and settings.

## Install

1. Open the APK download link on your Android phone, or follow **Download APK** in the release description.
2. Open the file. If Android asks, allow installation from the browser or file manager you are using, then follow the system prompts.
3. Open TypeDex to go straight to the reference home screen. Offline lookups are available immediately. Enable the overlay separately when you want to scan a game screen.

GitHub’s automatic `Source code (zip)` and `Source code (tar.gz)` downloads are compressed repository files. Choose the `.apk` file. If installation fails, keep the exact system message for your report.

## Try it in a battle

1. Open the overlay assistant in TypeDex and grant **Display over other apps** when prompted.
2. Return to the landscape game and open team selection, status/abilities, or a doubles battle.
3. **Wait until the screen is still, then tap Scan.** Follow Android’s screen-capture prompt. Each scan captures one frame and ends the capture session.
4. Review the cards: the six opponents on the right in team/status screens, or the two opponents at the top right during battle. Tap a card for details or corrections.
5. **Scan again after the battle begins, a switch, or a form change.** Results describe the last frame you scanned.

Drag the title to move the window. Pinch inside it to resize. Use **−** to collapse it and **⋯** for manual lookup, image import or closing. Landscape and portrait layouts remember their size and position separately. Change language from the main screen’s **☰ → 语言 / Language** menu.

## Before you try it

- Weaknesses use base types. Abilities, held items, weather, terrain and temporary type changes are not included; this is not a full damage calculator.
- Popular moves come from [Pokémon Champions Battle Data](https://championsbattledata.com/) doubles statistics. They are not a confirmed opponent moveset. A first lookup needs internet access; valid cached results remain available offline. Expand the data details to see the actual date and aggregation scope.
- Recognition may fail on unfamiliar layouts, obscured portraits or similar forms. Correct results manually when needed.
- Version 0.7.2 has no ads and includes no advertising SDK. It opens the reference home screen directly, including on the first launch.
- Version 0.7.2 is an early trial. Overlay permissions, gestures and capture prompts still need testing on more phones. See the [privacy notice](PRIVACY.md#english).

</details>

## Feedback

We especially want to know: **Could you install it? Did it recognize your usual opponents? Did the overlay get in the way?**

Use [Issues](https://github.com/Rexng17/pokemon-companion-android/issues/new/choose) and include your phone model, Android version, app version, screen type and steps. Screenshots are optional; remove trainer names, notifications and personal information first. Without a GitHub account, send feedback to the person who shared the app with you.

Updates will appear in [Releases](https://github.com/Rexng17/pokemon-companion-android/releases). Downloads and installation are manual. Compatible updates with the same package ID and signing certificate can install over the previous version. Report signature conflicts before uninstalling: uninstalling clears local favorites and settings.

## Credits

This independent fan tool is not affiliated with or endorsed by Pokémon, Nintendo, Creatures, GAME FREAK or The Pokémon Company. Related characters, artwork and trademarks belong to their respective rights holders.

Reference data comes from 52Poké Wiki and PokéAPI; move statistics come from Pokémon Champions Battle Data. See [CREDITS.md](CREDITS.md) for sources, licenses and adaptations. This repository distributes trial builds and documentation and collects feedback; it grants no additional rights to third-party content.
