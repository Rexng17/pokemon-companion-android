# TypeDex · 弱点图鉴

An unofficial Android companion for Pokémon Champions. Check the opposing team at preview, then compare damage, Speed and switch-in risks in singles or doubles without leaving the game.

**[Download the 1.7.5 preview APK](https://github.com/Rexng17/pokemon-companion-android/releases/download/v1.7.5/pokemon-companion-1.7.5-preview.apk)** · [Release notes](https://github.com/Rexng17/pokemon-companion-android/releases/tag/v1.7.5) · [SHA-256](https://github.com/Rexng17/pokemon-companion-android/releases/download/v1.7.5/pokemon-companion-1.7.5-preview.apk.sha256) · [简体中文](README.md)

Android 8.0+ · 69.6 MiB · Version 1.7.5 (60) · The app appears as **Type Dex Preview**. Install over an existing preview signed with the same certificate to keep your teams and favorites.

**Choose your format**　Switch between singles and doubles on the home screen, in the overlay’s **⋯** menu or in the calculator. Scan again after switching. Your registered teams stay saved.

## New in 1.7.5

- **Doubles at a glance.** Scan after selecting four Pokémon and again when the battle begins. Open **Quick** to see turn order, solo and combined knockout estimates, threats and switch-ins.
- **Switch details.** Tap either reserve to compare weaknesses, resistances and immunities against each foe’s four most popular moves. Actual moves may differ. Switching between reserves keeps the current battle results.
- **More and settings.** Scan team portraits and held items or import a screenshot from the same row. Open **⋯ → Settings & logs** for screen fit, recording mode and diagnostic export.
- **Foldables and tablets.** Keep **Standard** for regular landscape screens. Try **Auto fit** to ignore black bars or **Calibrate** to select the entire game area manually. Scan again after changing the fit.

## Features

| When | What you can check |
| --- | --- |
| Team preview | See 2× and 4× weaknesses in the same order as the six opponents on screen. Check lead and backline suggestions. Shiny portraits are supported. You can correct a match manually. |
| Singles | Choose three Pokémon and lead with one. Compare damage and Speed in a one-on-one matchup and check switch-in risks. |
| Doubles | Choose four Pokémon and lead with two. Compare both targets and estimate combined damage, including late-game situations. |
| Damage calculator | Try Mega forms, stat points, natures, abilities, items, weather and terrain. |
| Teams | Register six Pokémon from the game box and save up to eight teams. The overlay and calculator share the active team. |
| Research | Browse the Pokédex and type matchups offline. Each format has separate rankings, popular moves and stat spreads that you can refresh online. |

## First battle

1. Tap **Open overlay assistant** on the home screen and allow the app to display over other apps.
2. Return to the game in landscape. Once all six opponents on the right are visible, tap **Scan**. Approve Android screen sharing to see weaknesses and lineup suggestions. Standard scans work without Accessibility access.
3. After choosing three or four Pokémon, wait for the selection numbers to appear. Scan again and check the roster and order for this battle.
4. When the battle starts, a Pokémon switches or its form changes, wait for the portraits and nameplates to appear. Scan again to compare outgoing and incoming damage.

Drag the title to move the overlay, pinch to resize it and tap **−** to collapse it. Open **⋯** for manual search, screenshot import and the close button.

### Use your own moves

In the game box, make sure the six team rows on the left are visible. Tap **⋯ → Auto register 6** and enable the requested accessibility service. Keep the screen steady as two offline readers check moves and abilities. Tap to preview, retry uncertain entries, then confirm to save. Hold to check without saving. You can also enter a team by hand.

- **Held items**　After registering six Pokémon, tap **⋯ → Held items → Scan** on the Chinese team preview or team sharing details screen. Review the results and apply only the checked items.
- **Moves**　In **Calc → My team → Registered moves**, replace a move or tap an empty slot. Pick from up to four popular moves for the current format. Suggestions exclude moves already registered and moves the Pokémon cannot learn. You can also search in English or Chinese.

For a target at half health, tap its HP on the Attack page until it reads 50%. Check the knockout estimate or, in doubles, the combined damage estimate. Tap the Speed bar to adjust weather, terrain and screens. The next scan resets these conditions.

## Tips

- Recognition is tuned for the Chinese game interface in landscape. Black bars, obstructions and similar portraits can still cause missed or incorrect matches. Move floating controls away, rescan and correct matches manually if needed.
- On Android 11 and later, auto registration and recording mode share one Accessibility switch. If you used only the old recording service, enable **Type Dex Preview** in Accessibility. To scan during a recording, also turn on recording mode in **⋯ → Settings & logs**.
- Check your roster and mark any Pokémon that have fainted before comparing switch-ins. Singles estimates use full HP. Doubles coverage compares move types and multipliers.
- Scans can fail or misidentify portraits on nearly square foldable displays. Use the outer screen in landscape if needed.
- Type weaknesses use base typing. Opponent moves and Speed are estimates based on popular builds. Items, abilities and field conditions can change the outcome.
- Screenshots are processed on your phone. Manual lookups and calculations require no overlay or accessibility access. Optional DeepSeek team analysis uses your own API key and sends your team and public battle data only after confirmation. Provider charges may apply.

[Feedback](https://github.com/Rexng17/pokemon-companion-android/issues/new/choose) · [Privacy](PRIVACY.md#preview) · [Security reports](SECURITY.md) · [Credits](CREDITS.md)

## Troubleshooting a scan

The preview keeps recent diagnostics on your phone and never uploads them automatically. After reproducing a problem, you can export a text log from the home screen settings or the overlay’s **⋯ → Settings & logs** menu. Logs include your phone model, timestamps and scan status. They exclude screenshots and raw recognized text. See [Diagnostic logs](PRIVACY.md#diagnostic-logs).

When reporting a problem, include your phone model, Android version, battle format and steps to reproduce it. A full log is unnecessary. If you choose to share a few relevant lines, review them first. Redact personal information from screenshots.
