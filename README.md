# Dirt Town Cab for Stream Deck

**[Download the Windows beta · 1.17.12](<https://github.com/electrifiedmodding/DirtTownCab/releases/download/v1.17.12-beta.1/DirtTownCab-1.17.12-beta.1-Windows-x64.zip>)**  ·  [Release notes](https://github.com/electrifiedmodding/DirtTownCab/releases/tag/v1.17.12-beta.1)  ·  [Report a result](https://github.com/electrifiedmodding/DirtTownCab/issues/new?template=beta-feedback.yml)

**[Update an existing installation](https://github.com/electrifiedmodding/DirtTownCab/releases/download/v1.17.12-beta.1/com.dirttowncab.deck.streamDeckPlugin)**. Open the plugin file, accept the update and keep your current profile.

Survey a road on foot, set the excavator’s offset, then see how many loads it takes to build it. Dirt Town Cab changes pages as you change seats. Use your regular controls to drive and dig. Put live readings, accessories, attachments and grade settings on the deck.

I built this for the **32-key Stream Deck XL**. All other Stream Deck variants, Corsair keyboard layouts and XENEON EDGE support are **purely experimental**. If you try one, I’d love to hear how it went.

Free for **personal, noncommercial use only**. No game mods, separate telemetry program or server changes required. [Buy me a coffee](https://buymeacoffee.com/electrifieo) if you’d like to support development. It’s entirely optional.

## Get started

1. Download **[DirtTownCab-1.17.12-beta.1-Windows-x64.zip](https://github.com/electrifiedmodding/DirtTownCab/releases/download/v1.17.12-beta.1/DirtTownCab-1.17.12-beta.1-Windows-x64.zip)** and extract it. The installer is in the Windows ZIP. GitHub’s automatic source archives contain this page and the sample images.
2. Open **com.dirttowncab.deck.streamDeckPlugin**. Accept the installation and the matching bundled profile. If updating the community version, keep your existing profile.
3. Select the profile in Stream Deck. Load a site, get into a stock machine and unpause. Look for **LIVE** at the upper right. Keep Dirt Town in front and try **View** while parked.

Want to try it first? Open **Preview.html** in the extracted folder for an interactive XL simulation. It sends no game input. **Device layouts.html** shows the other layouts and includes a profile maker for touch displays.

## Reading the keys

A thin outline around all four sides marks a **read-only** key. Look for a short bar at the top of a control and a double bar on a hold control. The gold **Tap to Set** strip opens a number pad. While a selection menu is open, the upper rows keep their readings and show which keys are temporarily read-only.

**Grid** follows the live **ON**, **OFF** or **AUTO** setting even when you change it with a controller or keyboard. In **AUTO**, Dirt Town decides when to draw the grid. If live data is unavailable, the key shows the saved mode or a grid icon.

## Set one stake height and check cut or fill

| Live mark · 0.02 m cut | Proposed mark · 0.06 m fill |
| --- | --- |
| [![Blue #4 at 30.920 m with the red CUT reading next to Mark Height](showcase/Stake-Offset.png)](showcase/Stake-Offset.png) | [![Mark Height keypad showing a new mark of 31.000 m and a blue FILL reading](showcase/Mark-Height.png)](showcase/Mark-Height.png) |

1. Equip **Stakes**, look at a stake and press **F** in Dirt Town. The XL shows **Mark Height** and **Stake Offset** side by side. Move the mark with the mouse to watch both readings change, including in multiplayer.
2. Tap **Mark Height** and enter the height in metres. You only need one stake. In the example, the ground is at 30.940 m. Raising the mark from 30.920 m to 31.000 m changes **0.02 m CUT** to **0.06 m FILL**.
3. Check **New Mark** and **New Offset**. **Change** is how far the mark will move. Press **Set** to apply, or **Clear** on the keypad to see the current offset again.

Dirt Town moves the mark in 2 cm steps. Entering `42.25` previews **42.260 m**. Tap **Lower** for **42.240 m**. **No Ground** means the surface couldn’t be verified.

## Drill depth and vehicle zoom

| Drill equipped · full depth | Excavator · two zoom keys |
| --- | --- |
| [![Drill Depth showing 1.50 m and FULL beside Pages](showcase/Drill-Full.png)](showcase/Drill-Full.png) | [![Zoom Out, View and Zoom In on the excavator’s bottom row](showcase/Zoom-Pair.png)](showcase/Zoom-Pair.png) |

**Check the hole as you drill.** Open **Tool Belt → Drill**. The second key on the XL shows metres along the hole. Green **FULL** means you’ve reached the drill’s limit. After you stop, **Last Hole** shows your completed depth for this site. Equip another tool to restore the usual gauges.

**Choose your camera controls.** While on foot, tap **Vehicle Zoom** at bottom right. The picture shows the current layout and the gold strip tells you what tapping will do. Your profile remembers the choice.

![Vehicle Zoom menu with Tap for 2 keys and separate Out and In keys with Tap for 1 key](showcase/Vehicle-Zoom.png)

- **Tap for 2 keys** puts **Zoom Out · View · Zoom In** together in the vehicle. On the bike, truck and hauler, tap the trip distance key twice within four seconds to reset. On the track feeder, **Log** moves next to **Record Take**.
- **Tap for 1 key** restores the default **Zoom** menu beside **View**.
- **Compact profiles** offer the switch under **More → System → Vehicle Zoom** on foot. In the vehicle, open **More → System** to use the controls. Custom keys take priority on all profiles.

## Camera zoom and quick offset changes

| Camera controls | Offset controls before typing |
| --- | --- |
| [![Zoom Out and Zoom In below Return on the excavator](showcase/Zoom.png)](showcase/Zoom.png) | [![Offset minus and plus stacked above Set](showcase/Offset-Steps.png)](showcase/Offset-Steps.png) |

With the default layout, **Zoom** stays beside **View** on every stock vehicle, even when you switch input devices. On a compact panel, choose **More → System**. Keep Dirt Town focused and the pointer over the game window. Tap **Zoom Out** or **Zoom In** for one wheel step, or hold for up to eight seconds. Tap **Return** to leave the zoom menu. Separate zoom keys keep the vehicle page open. **View** still changes cameras in one tap.

**Offset** opens the keypad on the dozer, excavator and both loaders. With the entry empty, tap **−** or **+** above **Set** to change the offset immediately by one step. Wait for the game to confirm each step. **Return** keeps the change. Once you type a number, **Lower** and **Higher** preview the nearest available settings. Tap **Set** to apply your choice.

## In the cab · enter an offset

| 01 · Excavator | 02 · Offset keypad |
| --- | --- |
| [![XL excavator panel with Pages and a gold Offset key](showcase/01-Cab.png)](showcase/01-Cab.png) | [![Offset keypad showing 0.05 m entered, 0.06 m rounded and 21.52 m target](showcase/02-Offset.png)](showcase/02-Offset.png) |

Tap **Pages → Gauges** to browse readings. Tap **Return** at the top right to follow your active machine again. The gold **Tap to Set** strip marks readings you can edit.

1. In the preview, choose **Excavator**. Tap **Offset** in the top row, fifth key. Enter `0.05` for the new total offset in metres.
2. Check **Rounded** and **New Target**. On this machine the available steps are 2 cm apart. Entering +0.05 m selects +0.06 m. With a base grade of 21.46 m, the new target is **21.52 m**.
3. Tap the green **Set** beside the decimal, or choose **Lower → Set** for +0.04 m. **Cancel** backs out before applying a change.

In the game, park first and keep clear of the tool. Grade hold can move it when the target changes.

## On foot · measure a line and set its grade

| 03 · Two-stake survey | 04 · Set Grade keypad |
| --- | --- |
| [![Two blue stakes with 0.50 m rise, 10 m run, 2 percent ground grade and 5 percent marked grade](showcase/03-Survey.png)](showcase/03-Survey.png) | [![Set Grade keypad moving A to 31.000 m while holding B at 31.420 m](showcase/04-Set-Grade.png)](showcase/04-Set-Grade.png) |

1. Choose **On foot → Tool Belt → Stakes**. Pick **Survey A → Blue → #4**, then **Survey B → Blue → #3**. You can pick both from the deck without walking to them.
2. Compare the teal **Current Grade** of the ground (+2%) with the gold **Set Grade** between the marks (+5%). B is 0.50 m above A over 10 m of horizontal run. The XL also shows slope distance, estimated terrain distance and a north-up bearing.
3. To change A, check **Simulate pressing F** in the preview. In game, look at Blue #4 and press **F**. Tap **Set Grade**. Verify **Move A** and **Hold B**.
4. Enter `4.21` for 4.21%. With 2 cm height steps over 10 m, the nearest available result is **+4.20%**. Check **New A** at **31.000 m**. B stays at **31.420 m**.
5. Tap **Set** to apply or **Cancel** to leave both heights alone. The sign starts from the ground grade. Use **±** to change it. **Outside Current Limit** blocks the change.

On the survey page, **Reverse** swaps the direction. **Clear** removes your two selections and leaves both stakes in the ground.

## One site, two scoreboards

| 05 · Hauler | 06 · Dirt bike |
| --- | --- |
| [![Hauler showing 71.04 tonnes moved in four loads and five dump passes](showcase/05-Hauler.png)](showcase/05-Hauler.png) | [![Dirt bike showing last jump, best jump, airtime, rise and ride time](showcase/06-Dirt-Bike.png)](showcase/06-Dirt-Bike.png) |

**Hauler** tracks payload, tonnes hauled, loads, dump passes, average load and trip distance. Empty one bed in two passes and it counts as one load and two dumps. Keep the profile active through unloading. Tap **Reset Trip** twice within four seconds to clear the hauler totals.

**Dirt bike** tracks speed, airtime, rise and estimated jump distance. Land a jump to set a record. Getting off resets ride time. The trip and jump records stay until you reset them. On foot, tap **Views → Dirt Bike** at the top right to recall them.

## Make it yours

Keep the supplied automatic layout or edit individual **Cab Panel Key** assignments for one page or all pages. For a single shortcut, drag **Dirt Town Cab → Simple Button** onto a spare key, choose **Game function** or **Live instrument**, select a control or gauge and click **Apply**.

You can assign **Camera zoom** to another panel key or add **Zoom In** and **Zoom Out** as separate buttons. If the corner key has a custom assignment, including **Wheel** or **Blank key**, choose **Original layout → Apply** on that key to restore Zoom.

The smaller profiles use **More** and **Home** to navigate. The download also includes optional profiles and setup instructions in **Start Here.txt**. The sample screens above show the XL with simulated readings.

## Compatibility and feedback

- Windows 10 or 11 x64, .NET Framework 4.8 and Stream Deck 6.6 or later. Use a Stream Deck app version that supports your hardware.
- Live gauges target **Dirt Town 0.2.0, Steam build 27535554**. While the profile is visible, the plugin reads the compatible local game process with read-only access. Controls send supported keyboard bindings and camera zoom wheel steps to the focused game. Other builds may have limited readings.
- Stock vehicles are the main focus. Verified Workshop cabs offer **Zoom** and available readings. Vehicle switches stay disabled. Unverified seats show **Info Only**. Unsupported values can be blank.
- [Tell me which device you tried](https://github.com/electrifiedmodding/DirtTownCab/issues/new?template=beta-feedback.yml), what worked and what you’d change. Reports are public. Please leave out personal details, file paths, device exports and raw logs.

[All release notes](CHANGELOG.md) · [Personal use license](LICENSE) · [Optional support](https://buymeacoffee.com/electrifieo)

This is an independent community project. You may modify it for personal use and share copies for free under the included license. Sales and commercial use are prohibited.
