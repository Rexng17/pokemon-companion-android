# TypeDex · 弱点图鉴

An unofficial Android companion for Pokémon Champions. Check all six opposing Pokémon at team preview, then compare damage and Speed in doubles without leaving the game.

**[Download the 1.5.9 preview APK](https://github.com/Rexng17/pokemon-companion-android/releases/download/v1.5.9/pokemon-companion-1.5.9-preview.apk)** · [Release notes](https://github.com/Rexng17/pokemon-companion-android/releases/tag/v1.5.9) · [SHA-256](https://github.com/Rexng17/pokemon-companion-android/releases/download/v1.5.9/pokemon-companion-1.5.9-preview.apk.sha256) · [简体中文](README.md)

Android 8.0+ · 68.5 MiB · The app appears as **Type Dex Preview**. Install over an existing preview signed with the same certificate to keep your teams and favorites.

**Upgrading on Android 11 or later**　Auto registration and recording mode now share one Accessibility switch. If you enabled only the old recording service, enable **Type Dex Preview** in Accessibility after updating. Standard scans can still use Android screen sharing without Accessibility.

## Features

| When | What you can check |
| --- | --- |
| Team preview | See 2× and 4× weaknesses in the same order as the six opponents on screen. Check lead and backline suggestions. Shiny portraits are supported. You can correct a match manually. |
| Doubles | Compare both targets, incoming damage and Speed. Check the defense page for switch-in damage and immunities, including late-game battles. |
| Damage calculator | Try Mega forms, stat points, natures, abilities, items, weather and terrain. |
| Teams | Register six Pokémon from the game box and save up to eight teams. The overlay and calculator share the active team. |
| Research | Browse the Pokédex and type matchups offline. Refresh doubles rankings, popular moves and stat spreads online. |

## First battle

1. Tap **Open overlay assistant** on the home screen and allow the app to display over other apps.
2. Return to the game in landscape. Wait until all six opponents on the right or the two active opponents at the top right are visible. Tap **Scan** and approve Android screen capture when prompted.
3. Check weaknesses at team preview. In doubles, select your active Pokémon to compare outgoing and incoming damage. After selecting four Pokémon, wait for the numbers to appear and scan again to confirm your roster. Rescan when battle starts, a Pokémon switches or its form changes.

Drag the title to move the overlay, pinch to resize it and tap **−** to collapse it. Open **⋯** for manual search, screenshot import and the close button.

### Use your own moves

In the game box, make sure the six team rows on the left are visible. Tap **⋯ → Auto register 6** and enable the requested accessibility service. Keep the screen steady as two offline readers check moves and abilities. Tap to preview, retry uncertain entries, then confirm to save. Hold to check without saving. You can also enter a team by hand.

- **Held items**　After registering six Pokémon, tap **⋯ → Scan items** on the Chinese team preview or team sharing details screen. Review the results and apply only the checked items.
- **Moves**　In **Calc → My team → Registered moves**, replace a move or tap an empty slot. Pick from up to four popular doubles moves your Pokémon can learn and has yet to register, or search in English or Chinese.

For a target at half health, tap its HP on the Attack page until it reads 50%. Check the knockout and combined attack indicators. Tap the Speed bar to adjust weather, terrain and screens. The next scan resets these conditions.

## Tips

- Recognition is tuned for the Chinese game interface in landscape. Move floating controls away from portraits before scanning. Android 11+ supports an optional recording compatibility mode.
- Check your four selected Pokémon and mark any that have fainted before comparing switch-ins. Damage estimates use full HP, so check remaining HP as well.
- Type weaknesses use base typing. Opponent moves and Speed are estimates based on popular builds. Items, abilities and field conditions can change the outcome.
- Screenshots are processed on your phone. Manual lookups and calculations require no overlay or accessibility access. Optional DeepSeek team analysis uses your own API key and sends your team and public battle data only after confirmation. Provider charges may apply.

[Feedback](https://github.com/Rexng17/pokemon-companion-android/issues/new/choose) · [Privacy](PRIVACY.md#preview) · [Security reports](SECURITY.md) · [Credits](CREDITS.md)

When reporting a problem, include your phone model, Android version and steps to reproduce it. Hide personal information in screenshots.
