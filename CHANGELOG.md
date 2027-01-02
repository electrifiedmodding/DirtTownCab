# Dirt Town Cab 1.17.12 · Windows beta

Built for **Stream Deck XL**. All other Stream Deck variants, Corsair keyboards and XENEON EDGE are experimental. Free for personal, noncommercial use only.

## 1.17.12 · Cut and fill on the height keypad

- Open **Mark Height** to see **Stake Offset** right away. Red **CUT** means the ground is above the mark. Blue **FILL** means it’s below. **On Grade** means they match at the displayed precision.
- Enter a height to see the projected **New Offset**. Tap **Clear** on the keypad to return to the live reading. The offline preview works the same way.
- During mouse edits, the plugin uses the mark and ground height from the same verified sample when available. If it can’t verify the surface, **No Ground** appears on the active stake and keypad in place of a blank key.
- Tested on a physical Stream Deck XL. The build passed 5,593 automated checks and 607 simulated panel views. All 32 keys rendered in a read-only XL profile check. Other Stream Deck models, Corsair keyboard layouts and XENEON EDGE remain experimental.

## 1.17.11 · Live stake height in multiplayer

- Fixed **Set** stopping after a single 2 cm step in multiplayer. The plugin checks each step against the selected stake, even when the local log hasn’t caught up. It stops if the stake changes, confirmation is lost or the game loses focus.
- **Mark Height**, **Current** and cut/fill follow mouse adjustments while height mode stays open. You only need one stake selected with **F**. Vehicle offsets and two-stake grade calculations are unchanged.
- The keypad and offline preview round heights to the nearest 0.020 m step. Enter `42.25` to preview **42.260 m**, or choose **Lower** for **42.240 m**. Check **New Mark** before pressing **Set**.
- Tests include a 23-step move from 42.260 m to 41.800 m, mouse changes, rounding, delayed updates, missed confirmations and replaced stakes.

## 1.17.10 · Vehicle Zoom shows what a tap will do

- The bottom-right **Vehicle Zoom** key on **On Foot** shows your current layout. Look for **Tap for 2 keys** to put **Zoom Out · View · Zoom In** on the bottom row, or **Tap for 1 key** to restore the default menu.
- On compact panels, open **More → System → Vehicle Zoom** while on foot. Both directions stay together under **More → System** in the vehicle.
- Updated the offline preview, Stream Deck help, illustrated XL guide and feedback form. The build passed 5,546 automated checks and a tour of 607 simulated panel views. All 32 keys rendered in a read-only XL profile check. Other Stream Deck models, Corsair keyboard layouts and XENEON EDGE remain experimental.

## 1.17.9 · Drill depth and zoom settings on foot

- Equip **Drill** to see live **Drill Depth** on the XL’s second key. It measures metres along the hole, including angled holes. The reading uses the game’s drilling progress and configured length. Green **FULL** appears at 100% progress, even if you keep holding the drill.
- **Last Hole** shows the last completed depth from your own drilling log for the current site while the drill is idle. A new hole starts at zero. Switching to Rock Anchor or another tool hides the gauge. Compact panels use the **Last Stake** position. Stake information stays available under **More → Details**.
- In multiplayer, readings of 1.06 m and 1.50 m matched the host. Tests cover invalid samples, the full indicator, tool and site changes, and excluding other players’ results.
- Added an on-foot switch for choosing one or two vehicle zoom keys. Its original **Zoom Keys** label changed to **Vehicle Zoom** in 1.17.10. The switch and the Stream Deck app share one setting per profile. Stake paging, keypads and tool selection still take priority.

## 1.17.8 · Optional two-button zoom

- The single **Zoom** menu remains the default. To change it in Stream Deck, select the bottom-right **Cab Panel Key** (key 32 on the XL, **More** on compact layouts). Choose **Zoom keys → Two buttons** or **One button**, then **Apply**.
- **View** stays between both zoom directions on stock XL vehicle pages. Tap to zoom one step or hold to repeat. Verified Workshop cabs keep their stake counts and offer both directions.
- With two zoom keys, the bike, truck and hauler put **Reset Trip** on the trip distance key. Tap twice within four seconds to confirm. The track feeder moves **Log** beside **Record Take**. Custom keys take priority. If the pair cannot fit, that page keeps its original layout.
- Added both layouts to the offline preview and tests for switching layouts, restoring defaults, input checks and trip reset confirmation.

## 1.17.7 · Live Grid and vehicle Zoom

- **Grid** follows Dirt Town’s live **ON**, **OFF** and **AUTO** setting. The key can refresh before the game saves the change, including changes made outside Stream Deck. The saved mode remains a fallback if the live reading is unavailable.
- **Zoom** stays beside **View** on every stock vehicle, including the excavator, with any input device. Find it under **More → System** on compact panels. Tap or hold **Zoom Out** or **Zoom In**, then tap **Return**. The offline preview now shows Zoom by default.
- Verified Workshop cabs also offer camera zoom. Machine switches stay disabled. The last stake color moves one key up to make room on the XL. Unverified seats keep the information screen.
- Existing profiles carry over. Custom keys, including **Wheel** and **Blank key**, still take precedence on stock screens. Choose **Original layout → Apply** to restore Zoom on a customized corner key.
- Confirmed **Zoom** and live **Grid** on a physical Stream Deck XL. The build passed 5,313 automated checks and a tour of 607 simulated panel views. Other Stream Deck models, Corsair keyboard layouts and XENEON EDGE remain experimental.
- Updated the six XL examples, added illustrated instructions for zoom and single offset steps, and updated the beta feedback form.

## 1.17.6 · Steady offset keys

- Fixed the keypad flashing gray when tapping **Offset −** or **Offset +**. The keys keep their colors and positions while Dirt Town confirms each step. **Current**, **Target** and **To Grade** continue to update with the game.
- The keypad still waits for confirmation before accepting another step. Machine limits and errors remain visible. Applying a typed value with **Set** keeps the progress display and **Stop** button.
- Added checks for unnecessary key redraws on XL and compact panels, including rapid taps and early game replies. Existing profiles carry over.

## 1.17.5 · Offset keypad

- Moved the two offset step controls into **Offset → Tap to Set** on the dozer, excavator and both loaders. The two former XL positions below Grade and Stakes are free for customization. Existing assignments still work.
- On an empty vehicle keypad, **−** and **+** immediately apply one machine step. The XL stacks **−**, **+** and **Set** in one column. **Return** keeps confirmed changes. The keypad waits for the game before accepting another step.
- Typing a number changes the pair to **Lower** and **Higher** for previewing adjacent values. **Set** applies the preview. **Reset** previews zero. Stake height and survey grade keep their own keypads.
- Updated compact layouts, the offline demo, setup instructions and tests for the new positions, step limits, binding changes and missing game responses.

## 1.17.4 · Vehicle camera zoom

- Introduced **Zoom** beside **View** for controllers and joysticks. Version 1.17.7 keeps it there for all input devices. Compact panels use **More → System**. Custom assignments, including Wheel and Blank key, take priority.
- Tap **Zoom Out** or **Zoom In** for one mouse-wheel step, or hold to repeat for up to eight seconds. **Return** restores the vehicle layout. Keep the game focused and the pointer over its window. The upper two XL rows keep showing instruments.
- Added **Camera zoom** as an optional panel shortcut and separate **Zoom In** and **Zoom Out** functions for panel keys and Simple Buttons. The optional Input gauge can show joystick activity. Updated the offline preview, setup guide and automated tests. Existing profiles carry over.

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

Live readings target Dirt Town 0.2.0 on Steam, build 27535554, on Windows x64. The plugin reads the compatible local game process while visible and sends bound keyboard input and camera zoom wheel steps to the focused game. See README.md for limitations.

Free for personal, noncommercial use. You can modify and share copies for free under the included [license](LICENSE). Sales and commercial use are prohibited. This is an independent community project.
