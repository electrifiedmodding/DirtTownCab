# Dirt Town Cab 1.17.3 · Windows beta

Built for **Stream Deck XL**. All other Stream Deck variants, Corsair keyboards and XENEON EDGE are experimental. Free for personal, noncommercial use only.

## 1.17.3 · Read-only keys and Grid mode

- Added a thin outline to read-only gauges, records, stake counts, compass, grade guidance and other information across layouts. Controls retain the short top bar. Blank keys stay blank.
- Kept editable values distinct with their gold **Tap to Set** strip. Menu readouts, compact keypad navigation and standalone instruments follow the same rule.
- **Grid** shows **ON**, **OFF** or **AUTO** from Dirt Town’s local settings, including changes made outside Stream Deck. The key keeps its usual binding and conflict handling. The grid icon remains when a mode is unavailable.
- Updated the offline previews and guides. Fixed the truck page tooltip while its Wheel menu is open. Added tests for border visibility at multiple key sizes, selection menus, custom controls, Grid changes and missing settings. Existing profiles and settings carry over.
- Refreshed all six illustrated XL examples to show the new key styling and updated the GitHub feedback form’s version example.
- The new layout was confirmed on a physical Stream Deck XL. Automated tests passed 4,971 checks and covered 606 simulated panel views. Other Stream Deck models, Corsair keyboard layouts and XENEON EDGE remain experimental.

## 1.17.2 · Multiplayer on foot

- Fixed a mostly blank vehicle information page when walking as a multiplayer guest. The deck recognizes numbered player characters and restores the on-foot layout, tool belt and stake survey.
- Recheck the local player, seat and ownership after reading the walking tools. A change during the sample causes the plugin to discard that sample.
- Verified the on-foot page and tool changes in a read-only multiplayer preview. Added tests for guest navigation, stakes, mounted players and ownership changes. Existing profiles and settings carry over.

## 1.17.1 · Pages and beta distribution

- Renamed the top-left **Banks** selector to **Pages** across the cab, bike and on-foot layouts. Use **Pages → Gauges** to browse readings and the top-right **Return** to follow the current seat again.
- Updated the settings panel, offline previews and guides to use **Pages** and **All pages**. Existing profile positions, button actions, saved settings and trip counters carry over.
- Added a public downloads and feedback page, optional [Buy Me a Coffee](https://buymeacoffee.com/electrifieo) link and illustrated walkthroughs for setting an offset and a survey grade.
- Separated public release files from private development. Added version checks, cumulative release notes and tests for the selector label. The Windows ZIP ships the installer, profiles, user guides and offline tools.

## 1.17.0 · More devices and independent buttons

- Added a 12-key Corsair Galleon 100 SD layout, a three-switch Stream Deck Pedal profile and an optional six-key Corsair G-key profile. The six existing layouts retain their original assignments.
- Added **Simple Button** for one independent control or instrument anywhere on a keypad. It follows the active seat even if another deck is browsing. Game menus block control shortcuts.
- Added an offline profile maker for nine grid sizes, including an 8 × 2 XENEON EDGE dashboard, an 8 × 1 control strip and Stream Deck Mobile layouts. It uses the model from a blank export and leaves out device IDs and existing actions.
- Expanded the device gallery, compact navigation, keypad layouts and beta feedback form. New device support has been tested in software.

## 1.16.0 · Customize a single key

- Added a searchable picker with 38 game functions and 96 instruments. New choices include survey, winch, jump and trip readings. Named controls follow supported remaps, conflicts, switch states and vehicle interlocks.
- Added **Blank key** and a two-step **Restore key**. Edit one page or all pages. Fixed keyboard shortcuts and Wheel shortcuts remain optional.
- Protected navigation and temporary menus from overrides. Compact customization affects the home panel only. Existing profiles default to the automatic layout.

## 1.15.7 · Vehicle offset rounding

- Rounded unsupported vehicle offsets up in magnitude to the next available step. With 2 cm steps, entering 0.05 m previews 0.06 m. The target, gap and step count update before **Set**. Negative values keep their sign.

## 1.15.6 · Clearer keypad shortcuts

- Added a gold keypad symbol and **Tap to Set** strip on Offset, Mark Height and Set Grade. The current setpoint and unit remain visible. Read-only values lose the prompt.

## 1.15.5 · Large stake groups and attachment labels

- Added **Next Page**, **Prev Page** and page numbers for groups with more than 12 stakes. The XL moves the arrows left when its bottom-right panel key is missing. The offline preview includes a 30-stake group.
- Renamed the excavator and loader shortcut **Swap Attachment** throughout the cab and wheel. It still shows the current binding.

## 1.15.4 · Uphill and downhill defaults

- The percentage keypad takes its initial sign from Current Grade between A and B. Use **±** to override it or **Clear** to restore it. Changing terrain leaves a typed value or manual sign alone.

## 1.15.3 · Grade entry in percent

- Set Grade opens percentage entry from the survey or Mark Height. Review **Entered**, **Result %**, **New A** or **New B**, and cut or fill. The step preview distinguishes Exact from Nearest.
- Only the endpoint selected with F moves. An out-of-range request shows **Outside Current Limit** and sends no input. The vehicle offset limit stays separate.

## 1.15.2 · Survey controls and number pad

- Added **Clear** beside **Reverse** on the bottom row. Clear removes the survey picks and leaves the actual stakes in place.
- Renamed Over Ground to **Terrain Dist** and identified it as an estimate. The XL keypads put a green **Set** button beside the decimal when the change is ready.

## 1.15.1 · Stake colors and on-foot workflow

- Using F on a stake updates the active color, group count, mode and Next Group flag together. Escape keeps the selected color, even when two colors have the same stake count.
- The 1.15 series brought the tool choices under **Tool Belt**, kept **Next Group** on the left, combined Road and Pad on **Stick Mode**, added **Exit Stake**, and removed the separate Mark Up and Mark Down keys.
- The survey now groups Rise, Run, Slope Dist and Current Grade. Pick two endpoints on the deck, read their mark heights, check a north-up compass arrow and adjust the marked grade with a keypad.

## 1.14.0 · First public beta

- Introduced the public Windows package for XL, Mini, 15-key models, Neo, + and + XL with automatic seat switching, compact navigation, gauges, accessory shortcuts, trip and jump records, and two-point surveys.
- Workshop machines show information only. No mod loader or separate telemetry service is required.

## Getting started

Extract **Dirt Town Cab.zip** and open **com.dirttowncab.deck.streamDeckPlugin**. Choose the profile for your device in Stream Deck. Existing XL users can keep their current community profile. See **Start Here.txt** for details. Open **Device layouts.html** to compare models before installing.

- **Smaller decks** have a bottom-right More key. Choose a panel, use Next for longer lists and tap Home to return. Live menus take priority and show their own way back where supported.
- **Tool Belt** opens the eight tool choices from one button. Select a tool or tap Return. **Next Group** stays on the left and shows the active flag. In height mode, **Exit Stake** sends Escape and one **Stick Mode** key switches Pad and Road. The direct Mark Up and Mark Down keys are gone.
- **Point to point** groups Rise, Run, Slope Dist, Current Grade, Set Grade and Terrain Dist. The bearing shows a large compass direction beside a fixed north-up dial. A Mark and B Mark show the set elevations.
- **Set Grade** opens a percentage keypad. Use F in the game on the endpoint to move. Check the rounded grade and new mark before pressing Set. The other mark stays fixed. The keypad also previews cut or fill at both endpoints when terrain readings are available.
- **Workshop machines** only show readings. Use the game's own controls to operate them.

## Help test the new profiles

The new device profiles have been tested in software. Physical-device feedback is welcome. While parked, check the following on your model.

1. Confirm that your matching profile appears. Check the speed, range and seat indication.
2. On a smaller deck, open More, then System. Try View with the game focused. Return with Home.
3. Open a grade or attachment menu. Check the order and cancel without changing anything.
4. Switch between empty hands, Stakes and Drill. The left action key should keep its position.
5. Pick two stakes and reverse the survey. Rise and grade should change sign. Run and slope distance should stay the same.
6. In **Preview.html**, choose On foot → Tool Belt → Stakes. Select Blue #4 as A and Blue #3 as B. Simulate F, tap Set Grade and type 4.21. Check for New A 31.000 m and Result +4.20%.

[Send feedback on GitHub](https://github.com/electrifiedmodding/DirtTownCab/issues/new?template=beta-feedback.yml). Successful tests help too. Please report the model, Stream Deck app version, game build, activity, expected result and actual result. Leave out raw logs, personal paths, device exports and account details.

## Compatibility and permission

Live readings target Dirt Town 0.2.0 on Steam, build 27535554, on Windows x64. The plugin reads the compatible local game process while visible and sends bound keyboard input to the focused game. See README.md for limitations.

Free for personal, noncommercial use. You can modify and share copies for free under the included [license](LICENSE). Sales and commercial use are prohibited. This is an independent community project.
