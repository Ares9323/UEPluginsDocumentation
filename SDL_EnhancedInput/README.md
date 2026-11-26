![Logo](https://github.com/Ares9323/UEPluginsDocumentation/blob/master/SDL_EnhancedInput/Images/Logo.png)

# SDL Enhanced Input

Bridges SDL3 gamepad and joystick input into Unreal Engine's Enhanced Input system, unlocking full support for controllers that UE doesn't handle natively — including DualSense adaptive triggers, motion sensors, touchpad, racing wheels, flight sticks, arcade controllers, and Nintendo Wiimotes.

Available on [FAB](https://www.fab.com/)

**Platforms:** Windows and macOS. The SDL3 binaries for both ship with the plugin. The Wiimote features and the Logitech wheel RPM LEDs are Windows only, because they use Windows Bluetooth and HID APIs directly.

---

## Installation

1. Install the plugin from FAB
2. Open **Edit > Plugins**
3. Search for **SDL Enhanced Input**
4. Enable the checkbox
5. Restart the editor
6. Connect a controller — it's automatically detected and ready to use

## Settings

All settings are in **Edit > Project Settings > Plugins > SDL Enhanced Input**.

---

## Xbox Controllers & Duplicate Input

On **Windows**, Unreal's built-in **XInput Device** plugin (enabled by default in UE5) reads Xbox-compatible controllers, and so does this plugin. Both feed the same standard gamepad keys, so an Xbox pad can register **every press twice** (for example, double menu navigation). PlayStation, Switch, and other controllers are **not** affected, because the engine's XInput only handles Xbox-compatible devices.

When the plugin detects an Xbox controller while the XInput Device plugin is still enabled, it shows a **one-time dialog in the editor** with three choices. It never appears again once you pick one, and never appears for non-Xbox controllers:

| Choice | Effect | Restart? |
|--------|--------|----------|
| **Disable XInput plugin** *(recommended)* | Turns off the engine's XInput Device plugin so SDL handles the Xbox pad fully, including extras XInput can't expose (Guide button, paddles, motion, advanced rumble), plus more than 4 controllers. Edits the project's `.uproject`. | Yes |
| **Remove duplicates** | Keeps the engine XInput plugin; SDL emits only the extras (Guide, paddles, Misc, motion) for Xbox pads and lets XInput provide the standard buttons/axes. | No |
| **Ignore** | Accept the duplicate input and don't ask again. | No |

You can change this anytime in **Project Settings > Plugins > SDL Enhanced Input > Xbox / XInput**.

### Doing it manually

To resolve it yourself, disable Unreal's XInput plugin:

1. **Edit > Plugins**
2. Search for **XInput Device**
3. Uncheck it
4. Restart the editor

This is the recommended setup when you want SDL Enhanced Input to be the single source of controller input.

### Quick taps at low frame rates

PlayStation, Switch and most other controllers deliver every press, even one that starts and ends between two frames. Xbox pads on Windows are read through XInput or Windows.Gaming.Input by default, which only report the state once per frame, so at low frame rates a quick tap can be lost. To keep them:

1. **Project Settings > Plugins > SDL Enhanced Input > SDL Hints > Drivers > RawInput = Enabled** (WGI can stay enabled)
2. Restart the editor (driver hints are read once, at startup)
3. Check the Output Log: the controller's line at startup should show `path="\\?\HID#..."`. `path="XInput#0"` or `path="null"` means RawInput did not take the pad

RawInput is off by default because it changes the driver for every device, and on older wheels and flight sticks it can take the device away from DirectInput, where their force feedback comes from. Turn it on if you target Xbox pads and care about low frame rates.

Even with RawInput, the two analog triggers and the Guide button of Xbox pads are still read once per frame (Windows only exposes them through XInput), so very quick taps on them can be lost. Leave **RawInputCorrelateXInput** at Default: without it the two triggers share one axis and can no longer be pressed independently.

---

## CommonUI Button Prompts

The plugin integrates with **CommonUI** so on-screen button prompts show the right icons per controller (PlayStation, Xbox, Switch, keyboard). The runtime emits a distinct **Hardware Device Identifier** per controller type (`SDLGamepad_PS5`, `SDLGamepad_XboxOne`, `SDLGamepad_SwitchPro`, `SDLGamepad_Steam`, ...), which CommonUI matches against a controller-data asset's **Gamepad Hardware Id Mapping**.

Ready-made presets are included in `Content/ExampleContent/UI/CommonUI/ControllerData/` (`CIBCD_PS4/PS5/XBOX_One/XBOX_360/SwitchPro/MouseKeyboard`, plus icon-less scaffolds under `EmptyPresets/` for PS3/GameCube/Steam/Joy-Cons and the generic `SDL_Gamepad`/`SDL_Joystick`).

### Setup

1. Enable the **CommonUI** plugin (**Edit > Plugins**), then restart.
2. Register the presets under **Project Settings > Common Input Settings > Controller Data**, or in `Config/DefaultGame.ini`:
   ```ini
   [CommonInputPlatformSettings_Windows CommonInputPlatformSettings]
   +ControllerData=/SDL_EnhancedInput/ExampleContent/UI/CommonUI/ControllerData/CIBCD_MouseKeyboard.CIBCD_MouseKeyboard_C
   +ControllerData=/SDL_EnhancedInput/ExampleContent/UI/CommonUI/ControllerData/CIBCD_PS5.CIBCD_PS5_C
   +ControllerData=/SDL_EnhancedInput/ExampleContent/UI/CommonUI/ControllerData/CIBCD_XBOX_One.CIBCD_XBOX_One_C
   ; ...add one line per preset you use
   ```
3. **Enable Enhanced Input Support**: **Project Settings > Common Input Settings > Enable Enhanced Input Support** = `true`, then **restart the editor** (the setting is read once at startup). Until you do, the **Enhanced Input Action** field stays hidden on `CommonActionWidget`.
4. On each `CommonActionWidget`, assign the **Enhanced Input Action** directly in the details panel (no Blueprint nodes needed). The legacy `CommonInputActionDataBase` DataTable is not needed with Enhanced Input.

### Flight sticks & raw joysticks

Moving a joystick **axis** switches CommonUI's input type, so a stick user sees the UI react on movement, not only on button presses (raw analog alone does not trigger the switch; the plugin emits a hidden detection key on axis movement, the same way the engine does for gamepad thumbsticks).

To show icons for a raw stick, its controller-data preset must be keyed by the **standard `Gamepad_*` keys** your Input Actions resolve to (for example `Gamepad_FaceButton_Bottom`), **not** by `SDLJoystick_Button*`.

### How the icon is chosen (important)

CommonUI shows the icon of an action's **first gamepad key** for the **current controller**, not the physical key you pressed, and it distinguishes only Mouse / Gamepad / Touch (not the specific gamepad model). Practical rules:

- Key every preset (including a stick's) by the same standard `Gamepad_*` keys the actions use; that value is what each preset translates into its own icon.
- Keep the `Gamepad_*` mappings **before** the `SDLJoystick_*` ones in your IMC, so all controllers resolve on the standard key.
- Symptom of mis-keying: icons **disappear** on one controller and come back on another (the active preset has no brush for the resolved key).

### Nintendo face buttons (A confirms)

Unreal names face buttons by **position**: `Gamepad_FaceButton_Bottom` is the bottom button, which is A on Xbox but **B** on a Switch pad (Switch layout: A right, B bottom, X top, Y left). So by default A on a Switch pad behaves like B on Xbox.

Turn on **Swap Nintendo Face Buttons By Label** (**Gamepad Mappings**, requires an editor restart) to read Nintendo pads by **label** instead: A sends `Gamepad_FaceButton_Bottom` (confirm), B sends `Gamepad_FaceButton_Right` (back), X sends `Gamepad_FaceButton_Left`, Y sends `Gamepad_FaceButton_Top`. Only pads whose bottom button is labelled B are affected; Xbox, PlayStation and other pads are unchanged.

The Switch and Joy-Con presets keep their tables by position (`Gamepad_FaceButton_Bottom` still shows the B icon in the asset), and their parent class **SDL Common Input Controller Data** swaps the lookup at runtime, so the prompt for confirm shows A. If you made your own Switch preset, set its parent class to **SDL Common Input Controller Data** (**File > Reparent Blueprint** in the preset). Use that parent only for Nintendo presets.

<!-- Screenshot: CommonUI button prompts switching per controller -->

---

## Supported Devices

| Device | Features |
|--------|----------|
| **PS5 (DualSense)** | Adaptive triggers, touchpad, motion sensors, lightbar LED |
| **PS4 (DualShock 4)** | Touchpad, motion sensors, lightbar LED |
| **PS3** | Standard gamepad input |
| **Xbox 360 / One / Series** | Standard gamepad, trigger rumble (Xbox One+) |
| **Switch Pro Controller** | Standard gamepad, LED |
| **Joy-Cons (paired)** | Standard gamepad |
| **GameCube (adapter)** | Standard gamepad |
| **Steam Controller / Steam Deck** | Standard gamepad, reported as its own controller type (`SDLGamepad_Steam`) |
| **Racing Wheels** | Force feedback, RPM LEDs (Logitech G29/G920+) |
| **Flight Sticks / HOTAS** | All axes, buttons, hats, force feedback |
| **Arcade Sticks** | Buttons and stick via raw joystick |
| **Nintendo Wiimote** | BT scanning, buttons, accel/gyro, Nunchuck, IR tracking (Windows only, requires a sensor bar or any two IR emitters — even two candles work) |
| **Generic HID** | Up to 24 buttons, 8 axes, 4 hats |

**Tested devices:** DualShock 4, DualSense, Xbox 360, Xbox One, Nintendo Wiimote (with and without MotionPlus and Nunchuck), single Joy-Con, paired Joy-Cons, Switch Pro Controller, Logitech G29, Microsoft SideWinder (X05-63895)

---

## Features

### DualSense Adaptive Triggers

Control the resistance of L2/R2 triggers on PS5 DualSense controllers directly from Blueprint.

| Function | Description |
|----------|-------------|
| `SetDualSenseTriggers` | Set left/right trigger effects (Feedback, Weapon, Vibration) |
| `ClearDualSenseTriggers` | Reset triggers to default |
| `IsDualSense` | Check if a controller is a DualSense |

**Effect types:**

- **Feedback** — Continuous resistance from a start position with configurable strength
- **Weapon** — Two-stage resistance simulating a trigger pull with a click point
- **Vibration** — Vibrating resistance across a configurable zone

<!-- Screenshot: DualSense trigger effect in Blueprint -->

---

### Motion Sensors

Gyroscope (3-axis) and accelerometer (3-axis) exposed as Enhanced Input axes. Works on DualSense, DualShock 4, Switch Pro, and Wiimote.

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Motion In Editor | false | Allow motion input in PIE |
| Gyro Deadzone | 0.01 | Threshold below which gyro is zeroed |
| Accel Deadzone | 0.02 | Threshold below which accel is zeroed |

**Auto-calibration:** The plugin samples the first 50 gyro readings at startup to compute a drift offset. Use `SDL.MotionCalibrate` or `CalibrateMotionSensors()` for manual recalibration.

<!-- Screenshot: Motion sensor debug widget -->

---

### Touchpad Input

Two-finger multi-touch tracking on DualSense and DualShock 4.

| FKey | Description |
|------|-------------|
| `SDLTouchpad_Finger1X/Y` | First finger position (-1 to 1) |
| `SDLTouchpad_Finger2X/Y` | Second finger position (-1 to 1) |
| `SDLTouchpad_Finger1Touch` | First finger touching (bool) |
| `SDLTouchpad_Finger2Touch` | Second finger touching (bool) |
| `SDLTouchpad_Click` | Touchpad pressed (bool) |

<!-- Screenshot: Touchpad visualization widget -->

---

### Wiimote Support (Windows Only)

Full Nintendo Wiimote integration via direct Bluetooth HID connection.

| Function | Description |
|----------|-------------|
| `StartWiimoteScan` | Begin Bluetooth scanning for Wiimotes |
| `StopWiimoteScan` | Stop ongoing scan |
| `IsWiimoteScanning` | Check scan status |
| `GetWiimoteCount` | Number of connected Wiimotes |

**Supported inputs:**

- All buttons (A, B, 1, 2, +, -, Home, D-Pad)
- Accelerometer (3-axis)
- Gyroscope (3-axis, requires MotionPlus)
- Nunchuck analog stick + Z/C buttons
- IR sensor — 2-dot tracking for pointer-style input

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Wiimote | true | Toggle Wiimote support |
| Manual Scan Duration | 30.0 | Default scan duration in seconds |
| Nunchuck Deadzone | 0.05 | Nunchuck analog stick deadzone |
| IR Deadzone | 0.005 | IR sensor deadzone |

<!-- Screenshot: Wiimote with Nunchuck 3D model -->

---

### Advanced Haptics / Force Feedback

11 haptic effect types with handle-based lifecycle management. Works on any SDL device with haptic support (wheels, joysticks, gamepads).

| Function | Description |
|----------|-------------|
| `CreateHapticEffect` | Create an effect, returns a handle |
| `PlayHapticEffect` | Play by handle with iteration count |
| `UpdateHapticEffect` | Modify a running effect |
| `StopHapticEffect` | Stop a single effect |
| `StopAllHapticEffects` | Stop all effects on a device |
| `DestroyHapticEffect` | Free the effect handle |
| `GetHapticCapabilities` | Query supported effects and limits |
| `SetHapticAutocenter` | Set wheel autocenter strength (0-100) |
| `SetHapticGain` | Set global haptic gain (0-100) |

**Effect types:** Constant, Sine, Triangle, Sawtooth Up/Down, Spring, Damper, Friction, Inertia, Ramp, Custom

---

### Racing Wheel LEDs

Control Logitech RPM indicator LEDs on compatible wheels (G29, G920, etc.).

| Function | Description |
|----------|-------------|
| `SetWheelLEDPattern` | Set LEDs with a 5-bit bitmask (0-31) |
| `SetWheelLEDPercent` | Set LEDs as a tachometer fill (0.0-1.0) |
| `SetJoystickControllerId` | Choose which controller id (player) a wheel or joystick sends under; -1 goes back to automatic |
| `GetJoystickControllerId` | Controller id a wheel or joystick currently sends under |

---

### LED Control

Set the lightbar color on DualSense, DualShock 4, Switch Pro, and other controllers with RGB LEDs.

| Function | Description |
|----------|-------------|
| `SetGamepadLED` | Set RGB color (0-255 per channel) |

---

### Rumble

| Function | Description |
|----------|-------------|
| `Rumble` | Large motor + small motor with duration |
| `RumbleTriggers` | Left/right trigger rumble (Xbox One+) |

---

### Controller Info

Query device metadata at runtime.

| Function | Returns |
|----------|---------|
| `GetControllerInfo` | Full device info (name, type, VID/PID, battery, haptic support) |
| `GetControllerType` | Device type enum (PS5, Xbox, Wheel, FlightStick, etc.) |
| `GetBatteryPercent` | Battery level (0-100) |
| `GetConnectedControllerCount` | Number of connected devices |
| `GetAllConnectedDevices` | Array of all device info structs |

**Connection events:**

| Delegate | Description |
|----------|-------------|
| `OnControllerConnected` | Fires with slot index and device info |
| `OnControllerDisconnected` | Fires with slot index |

---

### Virtual Joystick

Simulate controller input without physical hardware using console commands. Useful for testing all 24 buttons, 8 axes and 4 hats.

The virtual device is a **raw joystick**, so its input arrives on the `SDLJoystick_Button*`, `SDLJoystick_Axis*` and `SDLJoystick_Hat*` keys, not on the standard gamepad keys. It occupies one of the four raw joystick slots until `SDL.SimDestroy`.

Indices are the same ones used by the key names, so `SDL.SimButton 0` drives `SDLJoystick_Button0`.

| Command | Description |
|---------|-------------|
| `SDL.SimButton <index> [0\|1]` | Press/release a button (0-23), toggle if no value |
| `SDL.SimAxis <index> <value>` | Set an axis value (0-7, range -1.0 to 1.0) |
| `SDL.SimHat <index> <direction>` | Set a hat position (0-3). Direction is `center`, `up`, `down`, `left`, `right`, `upleft`, `upright`, `downleft`, `downright`, or a raw bitmask |
| `SDL.SimTap <index> [count]` | Fire `count` press+release cycles on a button (default 3), all inside a single frame |
| `SDL.SimTapHat <index> <direction> [count]` | Same as above for a hat |
| `SDL.SimDestroy` | Remove the virtual joystick |

`SimTap` and `SimTapHat` exist to reproduce what a controller does at low frame rates, when several taps land between two input polls. Normal presses are delivered even if they start and end inside one frame, and these commands are the quickest way to verify it: each cycle must produce its own press and release, not a single one.

---

### Raw Joystick Deadzone

A dedicated deadzone for raw joysticks (flight sticks, arcade sticks, wheels), applied as a hard cutoff on the `SDLJoystick_Axis*` values. It does **not** affect gamepads (Xbox / PlayStation / Switch), which SDL already deadzones internally.

| Setting | Default | Description |
|---------|---------|-------------|
| Joystick Deadzone | 0.02 | Hard-cutoff deadzone for raw joystick axes (0.0-0.9) |

Can also be read and changed per-player at runtime from Blueprint:

| Function | Description |
|----------|-------------|
| `GetJoystickDeadzone` | Current raw-joystick deadzone |
| `SetJoystickDeadzone` | Override the raw-joystick deadzone at runtime |

---

### Multi Controller

Supports up to 8 gamepads and 4 raw joysticks simultaneously.

| Setting | Default | Description |
|---------|---------|-------------|
| Force All Gamepads To Player 0 | false | Route all gamepad input to a single player. Start value only: change it at runtime with `SetForceAllControllersToPlayer0` |
| Assign Joysticks To Separate Players | false | Give each raw joystick (wheel, flight stick) its own controller id instead of player 0 |

By default every raw joystick sends its input as player 0, so one player can drive with a wheel and use a gamepad at the same time. For local multiplayer, turn on **Assign Joysticks To Separate Players** (requires an editor restart): each wheel or flight stick takes the lowest controller id no gamepad is using (a PS5 pad on id 0 plus a wheel gives the wheel id 1), and frees it when unplugged. Gamepads connected at startup keep their ids. To choose the id yourself, call `SetJoystickControllerId` (works with the setting on or off).

**Force All Gamepads To Player 0** wins over **Assign Joysticks To Separate Players**: while it is on, every controller drives player 0. A game can switch it on and off while running with `SetForceAllControllersToPlayer0`, for example any pad drives player 0 in the menus, then one pad per player in local split screen. From the console: `SDL.ForceAllToPlayer0 1` or `0`. Held buttons are released on the old player, then every controller is reported to its new player; wheels and joysticks follow when Assign Joysticks To Separate Players is on. The project setting is never changed, so the next launch starts from it again.

**Slot ranges:**

| Range | Device Type |
|-------|-------------|
| 0 - 7 | Auto-detected gamepads/joysticks |
| 100+ | Wiimote devices (100 = Wiimote 1, 101 = Wiimote 2, ...) |
| 200+ | Explicit raw joystick access (200 = Joystick 0, 201 = Joystick 1, ...) |

---

## Custom FKeys

All custom FKeys are registered at startup and available in Input Mapping Contexts.

### Joystick

| FKey | Count | Description |
|------|-------|-------------|
| `SDLJoystick_Axis0` - `Axis7` | 8 | Raw joystick axes |
| `SDLJoystick_Button0` - `Button23` | 24 | Raw joystick buttons |
| `SDLJoystick_Hat0Up/Down/Left/Right` - `Hat3*` | 16 | D-pad / hat switches |

### Motion Sensors

| FKey | Description |
|------|-------------|
| `SDLMotion_AccelX/Y/Z` | Accelerometer axes |
| `SDLMotion_GyroX/Y/Z` | Gyroscope axes |

### Gamepad Extras

| FKey | Description |
|------|-------------|
| `SDLGamepad_Guide` | PS / Xbox / Home button |
| `SDLGamepad_Misc1` - `Misc6` | Extra buttons (Share, Mute, etc.) |
| `SDLGamepad_LeftPaddle1/2` | Left back paddles |
| `SDLGamepad_RightPaddle1/2` | Right back paddles |

### Touchpad

| FKey | Description |
|------|-------------|
| `SDLTouchpad_Finger1X/Y`, `Finger1Touch` | First finger |
| `SDLTouchpad_Finger2X/Y`, `Finger2Touch` | Second finger |
| `SDLTouchpad_Click` | Touchpad press |

### Wiimote IR

| FKey | Description |
|------|-------------|
| `SDLWiimote_IR_Dot1X/Y`, `Dot1Visible` | First IR dot |
| `SDLWiimote_IR_Dot2X/Y`, `Dot2Visible` | Second IR dot |
| `SDLWiimote_IR_Visible` | Any IR dot visible (composite) |

---

## Console Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `SDL.WiimoteScan [seconds]` | `SDL.WiimoteScan 30` | Start Bluetooth scan for Wiimotes |
| `SDL.WiimoteScanStop` | `SDL.WiimoteScanStop` | Stop ongoing scan |
| `SDL.MotionCalibrate` | `SDL.MotionCalibrate` | Recalibrate gyro/accel |
| `SDL.SetLED <R> <G> <B> [slot]` | `SDL.SetLED 255 0 0` | Set gamepad LED color |
| `SDL.SetTrigger <type> [params]` | `SDL.SetTrigger Feedback 2 5` | DualSense adaptive trigger |
| `SDL.Haptic <type> [str] [dur] [slot]` | `SDL.Haptic Sine 0.8 500` | Play haptic effect |
| `SDL.HapticInfo [slot]` | `SDL.HapticInfo 0` | Show haptic capabilities |
| `SDL.SetWheelLED <pattern> [slot]` | `SDL.SetWheelLED 15` | Logitech wheel RPM LEDs |
| `SDL.ForceAllToPlayer0 [0\|1]` | `SDL.ForceAllToPlayer0 1` | Every controller on player 0 (1) or each on its own player (0); no argument prints the state |
| `SDL.SimButton <idx> [0\|1]` | `SDL.SimButton 0` | Simulate virtual joystick button |
| `SDL.SimAxis <idx> <value>` | `SDL.SimAxis 0 0.5` | Simulate virtual joystick axis |
| `SDL.SimHat <idx> <direction>` | `SDL.SimHat 0 upleft` | Simulate virtual joystick hat |
| `SDL.SimTap <idx> [count]` | `SDL.SimTap 0 3` | Button taps inside a single frame |
| `SDL.SimTapHat <idx> <dir> [count]` | `SDL.SimTapHat 0 up 3` | Hat taps inside a single frame |
| `SDL.SimDestroy` | `SDL.SimDestroy` | Destroy virtual joystick |

---

## SDL Driver Hints

Advanced settings to control which SDL input drivers are active. Found in **Project Settings > Plugins > SDL Enhanced Input** under the driver sections.

All hints use a tristate value: **Default** (let SDL decide), **Enabled**, or **Disabled**.

<details>
<summary>Driver Hint List</summary>

**System drivers:** DirectInput, RawInput, WGI, HIDAPI, GameInput, JoystickThread

**Vendor HIDAPI:** PS3, PS4, PS5, Nintendo Switch, Joy-Con, GameCube, Xbox

**Vendor features:** PS player LEDs, PS5 rumble, Switch player LEDs, home button LED

**Specialty:** Luna, Stadia, Steam Controller/Deck, Shield, 8BitDo, Zuiki, Flydigi

**Wheel:** Logitech LG4FF force feedback

**General:** AllowBackgroundEvents, RawInputCorrelateXInput, EnhancedReports, ROGChakram

**Advanced:** Additional custom hints as key-value pairs

</details>

---

## Example Content

The plugin includes 400+ example assets to get you started:

### Input Actions & Mapping Contexts

| Asset | Description |
|-------|-------------|
| `IMC_SDL_Shared` | Cross-device Move / Look (works on gamepad and raw stick) |
| `IMC_SDL_Gamepad` | Standard gamepad (sticks, triggers, buttons, D-pad, shoulders) |
| `IMC_SDL_Joystick` | Raw joystick (8 axes, 24 buttons) |
| `IMC_SDL_GamepadAndJoystick` | Combined gamepad + raw joystick bindings in one context |
| `IMC_SDL_Motion` | Accelerometer + gyroscope (3 axes each) |
| `IMC_SDL_Touchpad` | Two-finger touch + click |
| `IMC_SDL_Wiimote` | Wiimote buttons + IR dots (reuses gamepad IAs) |

70+ Input Actions are pre-configured covering every input type.

### CommonUI Controller Data

| Asset | Description |
|-------|-------------|
| `CIBCD_PS4` / `PS5` / `XBOX_One` / `XBOX_360` / `SwitchPro` | Controller-data presets with button icons, wired to SDL's per-type identifiers |
| `CIBCD_MouseKeyboard` | Keyboard & mouse prompt set |
| `CIBCD_PS3` / `GameCube` / `Steam` / `JoyConLeft` / `JoyConRight` / `JoyConPair` | Icon-less scaffolds under `EmptyPresets/` (mapping pre-filled, drop in your own icons) |
| `CIBCD_SDL_Gamepad` / `CIBCD_SDL_Joystick` | Generic icon-less scaffolds for unbranded gamepads / raw sticks |

See [CommonUI Button Prompts](#commonui-button-prompts) for setup.

### Blueprints

| Asset | Description |
|-------|-------------|
| `BP_SDL_Character` | Player character wired to SDL input |
| `BP_C_DS5` | DualSense 3D model with per-button highlighting |
| `BP_C_G29` | Logitech G29 wheel model |
| `BP_C_WiiMote` | Wiimote + Nunchuck model |
| `BP_C_Cloche` | Flight stick model |
| `GM_SDL_Example` | Example game mode |
| `LV_SDL_Example` | Example level |

### Debug UI Widgets

| Widget | Description |
|--------|-------------|
| `WBP_SDL_UI` | Main debug panel with full controller status |
| `WBP_UI_InputTest` | CommonUI input-test panel (button prompts per controller) |
| `WBP_AxisVisualizer` | Axis bar display |
| `WBP_ButtonVisualizer` | Button state indicator |
| `WBP_HatVisualizer` | D-pad / hat visualizer |

<!-- Screenshot: Debug UI panel showing all inputs -->

<!-- Screenshot: 3D controller models in example level -->

---

## Blueprint API Reference

### DualSense

| Function | Description |
|----------|-------------|
| `SetDualSenseTriggers(Slot, Left, Right)` | Set adaptive trigger effects |
| `ClearDualSenseTriggers(Slot)` | Reset to default |
| `IsDualSense(Slot)` | Check controller type |

### Controller Info

| Function | Description |
|----------|-------------|
| `GetControllerInfo(Slot)` | Full device metadata |
| `GetControllerType(Slot)` | Device type enum |
| `GetBatteryPercent(Slot)` | Battery level |
| `GetConnectedControllerCount()` | Connected device count |
| `GetAllConnectedDevices()` | All device info structs |

### Wiimote

| Function | Description |
|----------|-------------|
| `StartWiimoteScan(Duration)` | Begin BT scan |
| `StopWiimoteScan()` | Stop scan |
| `IsWiimoteScanning()` | Check scan status |
| `GetWiimoteCount()` | Connected Wiimote count |

### Per-Device Polling

| Function | Description |
|----------|-------------|
| `GetControllerButtonState(Slot, Index)` | Button state (bool) |
| `GetControllerAxisValue(Slot, Index)` | Axis value (-1 to 1) |
| `GetControllerHatValue(Slot, Index)` | Hat bitmask |
| `GetControllerAccelerometerValue(Slot)` | Accel FVector |
| `GetControllerGyroscopeValue(Slot)` | Gyro FVector |
| `GetControllerTouchpadValue(Slot, Finger, bTouching)` | Touch FVector2D |
| `GetControllerIRValue(Slot, Dot, bVisible)` | IR FVector2D |

### Haptics

| Function | Description |
|----------|-------------|
| `CreateHapticEffect(Slot, Effect)` | Create effect → handle |
| `PlayHapticEffect(Slot, Handle, Iterations)` | Play effect |
| `UpdateHapticEffect(Slot, Handle, Effect)` | Update running effect |
| `StopHapticEffect(Slot, Handle)` | Stop effect |
| `DestroyHapticEffect(Slot, Handle)` | Free handle |
| `StopAllHapticEffects(Slot)` | Stop all |
| `SetHapticAutocenter(Slot, Value)` | Wheel autocenter (0-100) |
| `SetHapticGain(Slot, Value)` | Global gain (0-100) |
| `GetHapticCapabilities(Slot)` | Query device capabilities |

### Rumble & LEDs

| Function | Description |
|----------|-------------|
| `Rumble(Slot, Large, Small, Duration)` | Motor rumble |
| `RumbleTriggers(Slot, Left, Right, Duration)` | Xbox trigger rumble |
| `SetGamepadLED(Slot, R, G, B)` | Lightbar color |
| `SetWheelLEDPattern(Pattern, Slot)` | Wheel RPM LEDs (bitmask) |
| `SetWheelLEDPercent(Percent, Slot)` | Wheel RPM LEDs (fill) |
| `SetJoystickControllerId(JoystickSlot, ControllerId)` | Pin a wheel or joystick to a controller id (0-7), -1 for automatic |
| `GetJoystickControllerId(JoystickSlot)` | Controller id a wheel or joystick sends under, -1 if not connected |
| `SetForceAllControllersToPlayer0(bForce)` | Switch "all controllers on player 0" on or off at runtime (the project setting is the start value) |
| `GetForceAllControllersToPlayer0()` | Whether all controllers currently drive player 0 |

### Utility

| Function | Description |
|----------|-------------|
| `SetSDLHint(Name, Value)` | Set SDL hint at runtime |
| `GetJoystickDeadzone()` | Current raw-joystick deadzone |
| `SetJoystickDeadzone(Deadzone)` | Override raw-joystick deadzone at runtime |

---

## FAQ

**Does this replace UE's built-in input?**
No. The plugin registers alongside UE's native input devices. Standard gamepad buttons map to `FGamepadKeyNames`, so existing Input Actions work unchanged. The plugin adds new FKeys for features UE doesn't expose. (On Windows, this overlap means Xbox pads can produce duplicate input. See [Xbox Controllers & Duplicate Input](#xbox-controllers--duplicate-input).)

**Why does my Xbox controller register every input twice?**
On Windows, Unreal's built-in XInput Device plugin reads Xbox pads in parallel with this plugin. Pick a resolution from the one-time editor dialog, or see [Xbox Controllers & Duplicate Input](#xbox-controllers--duplicate-input). PlayStation, Switch, and other controllers are not affected.

**At low frame rates my Xbox controller misses quick button taps. Why?**
Xbox pads are read once per frame unless RawInput is enabled. See [Quick taps at low frame rates](#quick-taps-at-low-frame-rates).

**How do I show controller-specific button prompts (PlayStation / Xbox / Switch icons)?**
Enable **CommonUI**, register the included controller-data presets, and turn on **Enable Enhanced Input Support**. See [CommonUI Button Prompts](#commonui-button-prompts). If prompts disappear when switching controllers, the active preset is keyed by the wrong keys — see the icon-resolution notes in that section.

**Does this modify engine files?**
No. SDL3 is loaded as a dynamic library at runtime.

**Can I use this with local multiplayer?**
Yes. Up to 8 gamepads, each on its own player. Raw joysticks (wheels, flight sticks) send as player 0 by default; turn on **Assign Joysticks To Separate Players** in the Multi Controller settings, or call `SetJoystickControllerId`, to give each one its own player.

**Do I need to configure SDL driver hints?**
No. The defaults work for most controllers. The hints are for edge cases like forcing a specific driver for niche hardware.

**Which platforms are supported?**
Windows and macOS. The SDL3 binaries for both ship with the plugin, so no extra setup is needed.

**Does the Wiimote work on macOS?**
No. The Wiimote features rely on Windows Bluetooth and HID APIs, so they are Windows only. Everything else (gamepads, raw joysticks, motion, touchpad, haptics, LEDs) works on both platforms. The same applies to the Logitech wheel RPM LEDs, which also go through direct HID.

**Can I test without a physical controller?**
Yes. Use `SDL.SimButton`, `SDL.SimAxis` and `SDL.SimHat` to simulate a virtual joystick with 24 buttons, 8 axes and 4 hats. `SDL.SimTap` additionally fires several press+release cycles inside a single frame, which is what a real controller produces at low frame rates.

**What happens if I uninstall the plugin?**
Nothing breaks. The plugin doesn't modify engine files. Input Actions referencing custom FKeys will simply stop receiving input. The only project change it can make is optional and user-initiated: if you chose "Disable XInput plugin" from the Xbox duplicate-input prompt, that setting lives in your `.uproject` — re-enable **XInput Device** in **Edit > Plugins** if you want UE's native Xbox input back.
