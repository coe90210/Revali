# Revali Gui Library — Documentation

A Roblox UI library with draggable panels, toggleable modules with settings, keybinds, notifications, tooltips, accent / gradient / rainbow theming, custom background and text colours, and manual config saving.

- [Requirements](#requirements)
- [Quick start](#quick-start)
- [How the UI works](#how-the-ui-works-for-users)
- [Library](#library)
- [Category](#category)
- [Module](#module)
- [Module options](#module-options)
- [Notifications](#notifications)
- [Tooltips](#tooltips)
- [Theming](#theming)
- [Interface module](#interface-module)
- [Flags](#flags)
- [Configs](#configs)
- [Update notification](#update-notification)
- [Revali Marker](#revali-marker)
- [Tips](#tips)
- [Full example](#full-example)

---

## Requirements

Most executors support the library out of the box. If one doesn't, these are the functions it relies on:

| Feature                  | Needs                                                       |
| ------------------------ | ----------------------------------------------------------- |
| Loading the library      | `game:HttpGet`, `loadstring`                                |
| Parenting the UI         | `gethui` (falls back to `CoreGui`)                          |
| Saving / loading configs | `writefile`, `readfile`, `isfile`, `isfolder`, `makefolder` |
| Listing configs          | `listfiles`                                                 |
| Deleting configs         | `delfile`                                                   |
| Update notification      | `game:HttpGet` plus the config file functions               |

If the file functions are missing, the UI still works. Saving, loading and the update check simply report that they can't run (or stay silent in the case of the update check).

The UI also uses the `UIShadow` class for its shadows, so the client needs to support it.

---

## Quick start

```lua
-- Load the library
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Library"))()

-- Create the UI. Every key in the table is optional.
local UI = Library.new({
	Name = "MyHub",
	ToggleKey = Enum.KeyCode.RightShift,
})

-- A category is one draggable panel
local Combat = UI:CreateCategory("Combat")

-- A module is one row inside a category
local KillAura = Combat:CreateModule({
	Name = "Killaura",                       -- text on the row (also the key in UI.Flags)
	Description = "Attacks nearby players.", -- tooltip on hover
	New = false,                             -- true shows the blue NEW pill
	Callback = function(enabled)             -- fires whenever the module is toggled
		print("Killaura:", enabled)
	end,
})

-- Options live inside the module's settings (right click the row to open them)
KillAura:CreateSlider({
	Name = "Range",
	Min = 1,
	Max = 20,
	Default = 14,
	Suffix = " studs",
	Callback = function(value)
		print("Range:", value)
	end,
})
```

The library returns a table with one constructor, `Library.new(config)`. Everything else is a method on the objects it returns.

---

## How the UI works (for users)

| Action                                            | Result                                                                                                     |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Press the toggle key (default `RightShift`)       | Shows / hides the whole UI                                                                                 |
| Left click a module                               | Turns it on / off (on a non-selectable module it opens / closes the settings instead)                      |
| Right click a module                              | Opens / closes its settings (instant)                                                                      |
| Click the bind pill on a module, then press a key | Binds that key to the module                                                                               |
| Press `Esc` or `Backspace` while binding          | Clears the bind                                                                                            |
| Drag a category title                             | Moves the panel. It eases along, snaps to nearby panels and can't overlap them or leave the screen         |
| Right click a category title                      | Collapses / expands the panel (animated)                                                                   |
| Mouse wheel over a tall panel                     | Scrolls the module list                                                                                    |
| Drag a slider                                     | The fill glides to the value and the knob grows while held                                                 |
| Click or right click a colour picker row          | Opens / closes the picker                                                                                  |
| Hover anything with a description                 | Instant tooltip                                                                                            |
| Resize the game window                            | The UI rescales to fit. Moved panels return to the same relative place when the window grows back          |

- A module marked **NEW** shows a blue `NEW` pill directly to the left of its bind pill.
- Dropdown headers show `>` while closed and `v` while open.
- Hotkeys are ignored while you are typing in a text box.
- Every button grows slightly and lightens while hovered.

---

## Library

### `Library.new(config) -> UI`

Creates the ScreenGui and returns the library object. All keys are optional.

| Key                   | Type           | Default                  | Description                                                                               |
| --------------------- | -------------- | ------------------------ | ----------------------------------------------------------------------------------------- |
| `Name`                | string         | `"StyleUI"`              | ScreenGui name, startup notification title and fallback save folder name.                 |
| `ToggleKey`           | `Enum.KeyCode` | `RightShift`             | Key that shows / hides the UI.                                                            |
| `StartVisible`        | boolean        | `true`                   | Set `false` to start hidden.                                                              |
| `StartupNotification` | boolean        | `true`                   | Set `false` to skip the "Press RightShift to toggle" notification.                        |
| `Scale`               | number         | `1.02`                   | Multiplies every size and text size.                                                      |
| `AutoScale`           | boolean        | `true`                   | Shrinks the whole UI so every category fits the screen. Set `false` to use a fixed scale. |
| `UIScale`             | number         | `1`                      | The fixed scale used when `AutoScale = false`.                                            |
| `MinScale`            | number         | `0.35`                   | Auto fit never shrinks below this.                                                        |
| `MaxScale`            | number         | `1`                      | Auto fit never grows above this.                                                          |
| `AllowOverlap`        | boolean        | `false`                  | Let panels be dragged over each other. Panels can never leave the screen.                 |
| `AccentColor`         | `Color3`       | `(52,150,45)`            | Main accent (enabled modules, toggles, slider fill, notification bar).                    |
| `AccentColor2`        | `Color3`       | `(36,150,140)`           | Second colour, used when `Gradient` is on.                                                |
| `Gradient`            | boolean        | `false`                  | Blend `AccentColor` into `AccentColor2`.                                                  |
| `Rainbow`             | boolean        | `false`                  | Start with the rainbow accent on.                                                         |
| `RainbowSpeed`        | number         | `0.15`                   | Hue cycles per second.                                                                    |
| `BackgroundColor`     | `Color3`       | `(24,24,24)`             | Background of every panel. Rows, controls and strokes are derived from it.                |
| `TextColor`           | `Color3`       | `(255,255,255)`          | Main text colour. Dimmed text is derived from it.                                         |
| `SaveFolder`          | string         | `Name`, or `"RevaliGui"` | Folder used for configs and the update cache.                                             |
| `BlurImage`           | string         | `""`                     | `rbxassetid://` image used as the backdrop. If empty, a dark transparent frame is used.   |
| `BlurTransparency`    | number         | `0.45`                   | Backdrop transparency while the UI is visible.                                            |

> `Scale` and the colours are stored in a shared theme table, so they apply to the whole library for the session.

### Library methods

| Method                                  | Description                                                                                     |
| --------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `UI:CreateCategory(name, description?)` | Creates a panel. See [Category](#category).                                                     |
| `UI:Toggle(state?)`                     | Shows / hides the UI. No argument flips it.                                                     |
| `UI:Unload()`                           | Disconnects every connection and destroys the ScreenGui.                                        |
| `UI:Notify(options)`                    | Shows a notification. See [Notifications](#notifications).                                      |
| `UI:SendAndUnload(options)`             | Shows a notification, hides the menu immediately, then unloads everything once it has finished. |
| `UI:AddTooltip(guiObject, text)`        | Attaches an instant tooltip to any GuiObject.                                                   |
| `UI:SetAccent(color, color2?)`          | Changes the accent at runtime. Pass `nil` to keep one of them: `UI:SetAccent(nil, c2)`.         |
| `UI:SetGradient(state)`                 | Turns the gradient on / off.                                                                    |
| `UI:SetRainbow(state, speed?)`          | Turns rainbow on / off, optionally setting the speed.                                           |
| `UI:SetBackground(color)`               | Changes the background colour of the whole UI live.                                             |
| `UI:SetTextColor(color)`                | Changes the text colour of the whole UI live.                                                   |
| `UI:SetScale(scale?)`                   | Forces a fixed UI scale. `UI:SetScale(nil)` goes back to auto fit.                              |
| `UI:SetOverlap(state)`                  | Allows / blocks panels overlapping while dragging.                                              |
| `UI:SaveConfig(name)`                   | Saves every setting. See [Configs](#configs).                                                   |
| `UI:LoadConfig(name)`                   | Loads a saved config.                                                                           |
| `UI:DeleteConfig(name)`                 | Deletes a saved config.                                                                         |
| `UI:ListConfigs()`                      | Returns a sorted array of saved config names.                                                   |
| `UI:GetConfigData()`                    | Returns the current UI state as a plain table.                                                  |
| `UI:ApplyConfigData(data)`              | Applies a table from `GetConfigData`.                                                           |

### Library fields

| Field                        | Description                                                  |
| ---------------------------- | ------------------------------------------------------------ |
| `UI.Flags`                   | Live values of every module and option. See [Flags](#flags). |
| `UI.Categories`              | Array of category objects.                                   |
| `UI.Visible`                 | Whether the UI is currently shown.                           |
| `UI.Gui`                     | The ScreenGui.                                               |
| `UI.Gradient` / `UI.Rainbow` | Current accent mode.                                         |
| `UI.RainbowSpeed`            | Writable. Hue cycles per second.                             |
| `UI.AllowOverlap`            | Whether panels may overlap (use `SetOverlap` to change it).  |
| `UI.CurrentScale`            | The UI scale currently applied.                              |
| `UI.Folder`                  | The save folder name.                                        |

### Send and Unload

Use this for early exits, such as an unsupported game or executor. The menu disappears and every hotkey stops working straight away, the notification plays out in full, and then the whole UI is destroyed. It works even if no category has been created yet.

```lua
UI:SendAndUnload({
	Title = "Revali",
	Text = "This script doesn't support this place.",
	Duration = 5,
	Type = "Error", -- optional: "Warning" or "Error"
})
```

It takes the same table as `UI:Notify`.

---

## Category

A draggable panel that holds modules.

### `UI:CreateCategory(name, description?) -> Category`

`description` is the tooltip shown on the title. The default is "Drag to move. Right click to collapse / expand."

### Category methods

| Method                                     | Description                                                                          |
| ------------------------------------------ | ------------------------------------------------------------------------------------ |
| `Category:CreateModule(options)`           | Adds a module row. See [Module](#module).                                            |
| `Category:SetCollapsed(state)`             | Collapses (`true`) or expands (`false`) the panel with an animation.                 |
| `Category:CreateConfigModule(options?)`    | Adds a ready-made Save / Load / Delete / Refresh module. See [Configs](#configs).    |
| `Category:CreateInterfaceModule(options?)` | Adds a ready-made module for colours, rainbow, gradient and scaling. See [Interface module](#interface-module). |

### Category fields

`Name`, `Collapsed`, `Moved`, `Modules` (array), `Panel`, `Slot`, `Scroll`.

Panels are 240 base pixels wide and at most 420 base pixels tall. Taller content scrolls.

### Panel positions

- A panel you have never dragged belongs to the layout and stays centred at the top.
- A panel you dragged remembers where it is as a **fraction of the screen**. If the window gets smaller, the panel is pushed back on screen for as long as needed, but the remembered position is never overwritten. When the window grows back, the panel returns to exactly where it was.
- Configs save and load this fraction, so a config made on one window size lands in the same relative place on another.

---

## Module

A module is a row in a category. Left click toggles it, right click opens its settings.

### `Category:CreateModule(options) -> Module`

| Key           | Type              | Default    | Description                                                                                                 |
| ------------- | ----------------- | ---------- | ----------------------------------------------------------------------------------------------------------- |
| `Name`        | string            | `"Module"` | Text on the row, and the key in `UI.Flags`. Keep names unique.                                              |
| `Description` | string            | none       | Tooltip on the row.                                                                                         |
| `Callback`    | function(enabled) | none       | Fires every time the module is toggled.                                                                     |
| `Bind`        | `Enum.KeyCode`    | none       | Initial keybind.                                                                                            |
| `Default`     | boolean           | `false`    | Start enabled. The callback fires once on the next frame.                                                   |
| `Expanded`    | boolean           | `false`    | Start with the settings open.                                                                               |
| `New`         | boolean           | `false`    | Show the blue `NEW` pill.                                                                                   |
| `Selectable`  | boolean           | `true`     | Set `false` for a module that is only a container for settings. See [Non-selectable modules](#non-selectable-modules). |

```lua
local Speed = Movement:CreateModule({
	Name = "Speed",
	Bind = Enum.KeyCode.X,
	New = true,
	Callback = function(on) print(on) end,
})
```

### Module methods

| Method                       | Description                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| `Module:Toggle(state?)`      | Enables / disables. No argument flips it. Fires `Callback`. Does nothing on a non-selectable module. |
| `Module:SetExpanded(state)`  | Opens / closes the settings instantly.                                               |
| `Module:SetBind(key)`        | Sets the keybind. `nil` clears it. Does nothing on a non-selectable module.          |
| `Module:SetNew(state)`       | Shows / hides the `NEW` pill.                                                        |
| `Module:Create<Option>(...)` | Adds a control. See [Module options](#module-options).                               |

### Module fields

| Field               | Description                                                              |
| ------------------- | ------------------------------------------------------------------------ |
| `Module.Name`       | Name of the module.                                                      |
| `Module.Selectable` | `false` for a non-selectable module.                                     |
| `Module.Enabled`    | Current state.                                                           |
| `Module.Expanded`   | Whether the settings are open.                                           |
| `Module.IsNew`      | Whether the `NEW` pill is shown.                                         |
| `Module.Bind`       | Current `Enum.KeyCode`, or `nil`.                                        |
| `Module.Options`    | Table of option objects, keyed by option name.                           |
| `Module.Flags`      | Live values for this module (the same table as `UI.Flags[Module.Name]`). |
| `Module.NoSave`     | Set to `true` to exclude the module from configs.                        |

### Non-selectable modules

Some modules are not features you switch on, they only hold settings (the config panel, the interface panel). Create them with `Selectable = false`:

```lua
local Appearance = Settings:CreateModule({
	Name = "Appearance",
	Selectable = false,
})
```

- Left click opens / closes the settings, exactly like right click.
- The row never turns green, has no bind pill and can't be bound.
- `Toggle` and `SetBind` do nothing, and the module is skipped by hotkeys.
- Its **options are still saved** in configs. Only `Enabled` and `Bind` are left out. Add `NoSave = true` to the module (or to a single option) to keep it out of configs completely.

### The NEW pill

- Blue background, white `NEW` text and fully rounded corners, matching the bind pill.
- Sits directly to the left of the bind pill and stays lined up when the bind text changes width.
- The module name shortens to leave room for it.
- Toggle it any time with `Module:SetNew(true)` / `Module:SetNew(false)`, for example to remove the tag after a few versions.
- The colour is `Theme.New` in the library source.
- It is not saved in configs. It comes from your script.

### Settings

Right clicking a module (or calling `SetExpanded`) shows and hides its settings instantly. The arrow on the row rotates to match, and the panel resizes to fit the content. Opening a dropdown or colour picker inside the settings resizes the panel the same way.

---

## Module options

Options are created on a module and shown inside its settings. Every option accepts `Description` for a tooltip and `NoSave = true` to stay out of configs. Each option is stored in `Module.Options[Name]` (except buttons and labels) and is returned from its create function.

Shared members:

| Member                       | Description                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------- |
| `option.Value`               | Current value.                                                               |
| `option:Set(value, silent?)` | Changes the value. Fires the callback unless `silent` is `true`.             |
| `option.Type`                | `"Toggle"`, `"Slider"`, `"Dropdown"`, `"Color"`, `"Keybind"` or `"TextBox"`. |

**Callbacks never fire when an option is created.** They fire when the value changes (a click, a drag, `option:Set(...)` or a loaded config). The starting value is available straight away as `option.Value` and in `UI.Flags`.

### Toggle

```lua
Module:CreateToggle({
	Name = "No Swing",
	Default = true,
	Description = "Skips the swing animation.",
	Callback = function(value) end,
})
```

### Slider

```lua
Module:CreateSlider({
	Name = "Cooldown",
	Min = 0,
	Max = 1,
	Default = 0.1,
	Decimal = 2,
	Suffix = "s",
	Callback = function(value) end,
})
```

| Key           | Default     | Description                                   |
| ------------- | ----------- | --------------------------------------------- |
| `Min` / `Max` | `0` / `100` | Range.                                        |
| `Default`     | `Min`       | Start value (clamped).                        |
| `Decimal`     | `0`         | Decimal places the value is rounded to.       |
| `Suffix`      | `""`        | Text after the value, for example `" studs"`. |

Drag anywhere on the row. The fill glides to the new value over 0.1 seconds and the knob grows while you hold it. `option:Set(value)` animates the fill too.

### Dropdown

```lua
Module:CreateDropdown({
	Name = "Mode",
	Options = { "Consistent", "Shuffle" },
	Default = "Shuffle",
	Callback = function(selected) end,
})
```

- The header reads `Mode: Shuffle`.
- The arrow is `>` while the list is closed and `v` while it is open. Picking an item closes the list.
- Options are listed in the order given. `Default` falls back to the first option.
- `option:Set(value)` ignores a value that isn't in the list, so an old config can't put the dropdown into an invalid state.

### Color picker

```lua
Module:CreateColorPicker({
	Name = "ESP Colour",
	Default = Color3.fromRGB(255, 0, 0),
	Callback = function(color) end,
})
```

Left or right click the header row to open a saturation / value square and a hue bar. `option:Set(Color3)` updates it from code.

### Keybind

```lua
Module:CreateKeybind({
	Name = "Boost Key",
	Default = Enum.KeyCode.B,
	Callback = function() end,
	OnChange = function(key) end,
})
```

| Key        | Description                                        |
| ---------- | -------------------------------------------------- |
| `Default`  | Starting `Enum.KeyCode` (or `nil`).                |
| `Callback` | Runs every time the key is pressed.                |
| `OnChange` | Runs when the key is rebound (`nil` when cleared). |

Click the row, press a key to bind it, and press `Esc` / `Backspace` to clear. `option:Set(key)` also fires `OnChange`.

### TextBox

```lua
Module:CreateTextBox({
	Name = "Target",
	Default = "",
	Placeholder = "player name",
	Callback = function(text, enterPressed) end,
})
```

`Callback` fires when the box loses focus. `option.Value` always holds the text currently in the box (it follows every keystroke), so saving a config never misses what you just typed. `option:Set(text)` changes the text without firing the callback.

### Button

```lua
Module:CreateButton({
	Name = "Reset",
	Callback = function() end,
})
```

Buttons are plain actions. They are not stored in `Module.Options`, so they are not saved in configs.

### Label

```lua
Module:CreateLabel("Right click a module to open its settings.")
```

Wrapped text with no interaction. Returns the TextLabel.

---

## Notifications

Shown at the bottom right, sliding in and out.

```lua
UI:Notify({
	Title = "Save failed",
	Text = "Enter a config name first.",
	Duration = 4,
	Type = "Error",
})
```

| Key        | Default          | Description                                                                     |
| ---------- | ---------------- | ------------------------------------------------------------------------------- |
| `Title`    | `"Notification"` | Bold heading, drawn larger (23 base px) than the description (14 base px).      |
| `Text`     | `""`             | Grey description. It wraps to two lines and is truncated after that.            |
| `Duration` | `4`              | Seconds on screen. A progress bar drains over this time.                        |
| `Type`     | none             | `"Warning"` (amber bar), `"Error"` (red bar), or nothing for the accent colour. |

Keep titles short, since they are truncated with an ellipsis. A notification uses the colours that are active when it appears, so one that is already on screen keeps its colours if you change the theme.

---

## Tooltips

Add `Description = "..."` to a module, a category (second argument of `CreateCategory`) or any option. The tooltip appears instantly, follows the cursor, flips side near screen edges and hides while dragging.

For your own GuiObjects:

```lua
UI:AddTooltip(someButton, "Text shown on hover")
```

---

## Theming

### Accent

```lua
UI:SetAccent(Color3.fromRGB(120, 80, 255))      -- main colour
UI:SetAccent(nil, Color3.fromRGB(0, 200, 255))  -- gradient end only
UI:SetGradient(true)                            -- blend the two
UI:SetRainbow(true, 0.2)                        -- cycle hues
UI:SetRainbow(false)                            -- back to the chosen accent
```

While rainbow is on, `SetAccent` stores the colours but they aren't shown until rainbow is turned off.

### Background and text colour

```lua
UI:SetBackground(Color3.fromRGB(18, 18, 30))
UI:SetTextColor(Color3.fromRGB(235, 235, 255))
```

Both update the whole UI live, including rows, settings, controls, hover colours, tooltips and strokes.

- Every surface colour (module rows, settings, controls, dropdown items, slider tracks, strokes) is derived from the background colour by pushing it slightly towards white. On a light background it pushes towards black instead, so contrast is kept.
- Dimmed text (descriptions, off toggles, arrows) is derived from the text colour and the background.
- You can also set both at creation with `BackgroundColor` and `TextColor` in `Library.new`.

### Scale

- `Library.new({ Scale = 1.2 })` scales every size and text. It has to be set at creation time.
- Auto fit shrinks the whole UI to fit the screen. Use `AutoScale`, `MinScale` and `MaxScale` to tune it, or `UI:SetScale(0.8)` to force a value.
- Resizing the game window refits the UI automatically. Panels you moved by hand keep their relative position (see [Panel positions](#panel-positions)).

### Colours in the source

The `Theme` table at the top of the library holds the default palette: `Panel`, `Module`, `Settings`, `Option`, `OptionHover`, `Track`, `Stroke`, `On`, `New`, `Warning`, `Error`, `Text`, `SubText`, fonts, `PanelWidth`, `PanelMaxHeight`, `Scale` and `HoverScale` (how much a hovered button grows).

---

## Interface module

`Category:CreateInterfaceModule(options?)` adds a ready-made, non-selectable module that lets the user change how the UI looks.

```lua
local Settings = UI:CreateCategory("Settings")
Settings:CreateInterfaceModule()
Settings:CreateConfigModule()
```

| Key    | Default       | Description         |
| ------ | ------------- | ------------------- |
| `Name` | `"Interface"` | Name of the module. |

| Option           | Type         | What it does                                                         |
| ---------------- | ------------ | -------------------------------------------------------------------- |
| Rainbow          | toggle       | Cycles the accent colour through the rainbow.                        |
| Rainbow Speed    | slider 1–100 | How fast the rainbow cycles (percent of one cycle per second).       |
| Gradient         | toggle       | Blends the accent colour into the gradient colour.                   |
| Accent Color     | colour       | Main accent colour.                                                  |
| Gradient Color   | colour       | Second colour used when Gradient is on.                              |
| Background Color | colour       | Background of every panel. Rows and controls follow it.              |
| Text Color       | colour       | Text colour. Dimmed text follows it.                                 |
| Allow Overlap    | toggle       | Lets panels be dragged over each other.                              |
| Auto Scale       | toggle       | Shrinks the UI so every category fits the screen.                    |
| UI Scale         | slider 35–100| Fixed UI size, only used while Auto Scale is off.                    |
| Reset Colors     | button       | Puts the accent, gradient, background and text colours back to what the UI started with. |

Each option starts at the value the UI currently has, so adding the module doesn't change anything until the user does. The options are normal options, so they are saved and loaded with configs like everything else.

---

## Flags

`UI.Flags` is the easiest way to read settings from the rest of your script.

```lua
UI.Flags["Killaura"].Enabled   -- module state
UI.Flags["Killaura"].Bind      -- Enum.KeyCode or nil
UI.Flags["Killaura"]["Range"]  -- value of the option named "Range"
```

Flags update immediately when the user changes anything, including when a config is loaded.

> Don't name an option `Enabled` or `Bind`, because the module uses those keys. Option names must be unique inside one module, and module names should be unique across the UI.

---

## Configs

Saving is always manual. Nothing is saved or loaded automatically.

Files are stored at `<SaveFolder>/configs/<name>.json`. Names may contain letters, numbers, spaces, `_` and `-`. Everything else is removed.

```lua
UI:SaveConfig("legit")
UI:LoadConfig("legit")
UI:DeleteConfig("legit")
print(table.concat(UI:ListConfigs(), ", "))
```

Each call shows a notification: a normal one on success and a red one on failure (for example "Save failed: Enter a config name first."). Each function also returns `ok, message`. Loading a file that is corrupted or missing reports an error instead of changing anything half way.

### What is saved

- For every category: its collapsed state and, if you moved it, its position as a fraction of the screen.
- For every selectable module: enabled state, expanded state and keybind.
- For every module: every option (toggles, sliders, dropdowns, colours, keybinds and text boxes).

Settings are matched by `Category/Module` plus the option name, so renaming a category, module or option in your script means older configs no longer match that setting.

### What is not saved

- Buttons and labels.
- Modules with `NoSave = true`, and options with `NoSave = true`. The built-in config module sets this on itself.
- The `NEW` pill.

Loading fires the same callbacks as a user change. A setting that is already at the saved value still has its callback called, so write callbacks that are safe to run twice.

### Ready-made config panel

```lua
Settings:CreateConfigModule()
Settings:CreateConfigModule({ Name = "Profiles", Default = "main" })
```

| Key       | Default     | Description                               |
| --------- | ----------- | ----------------------------------------- |
| `Name`    | `"Configs"` | Name of the module.                       |
| `Default` | `"default"` | Text the **Config Name** box starts with. |

The module is non-selectable (it can't be switched on or bound) and collapsed by default. Click it to open it. It has a name box, **Save**, **Load**, **Delete** and **Refresh List** buttons, and a line listing the saved configs.

---

## Update notification

The library can tell you when its own source has changed on GitHub, without any version numbers. It always runs, there is no option to turn it off, and it doesn't depend on `StartupNotification`.

- On startup it downloads the library source in the background and compares it with a copy saved at `<SaveFolder>/library_cache.lua`.
- If they differ, it shows a **"Revali Library has updated"** notification, then saves the new copy so it only appears once per change.
- The first run is silent because there is nothing to compare against.
- Any change to the file counts, even a small one. GitHub's raw links can be cached for a few minutes after a push.
- It needs the file functions listed in [Requirements](#requirements). Without them it does nothing.

---

## Revali Marker

Revali Marker is a separate script that lets Revali users recognise each other in a server. It is not part of the UI library, and it works with any UI.

```lua
local Marker = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Marker"))()
```

> **Warning:** the marker is public and can replicate. Because of how it is replicated, games can detect it too. Only use it in games you are sure won't check for it.

### Quick start

```lua
local Marker = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Marker"))()

Marker:SendLog() -- start sending the marker

-- check a player
if Marker:IsRevaliUser(somePlayer) then
	print(somePlayer.Name .. " uses Revali")
end
```

> The example only shows the SendLog, and how to check if a player is using Revali

### API

| Method                         | Description                                                             |
| ------------------------------ | ----------------------------------------------------------------------- |
| `Marker:SendLog()`             | Starts sending the marker. Safe to call more than once.                 |
| `Marker:StopLog()`             | Stops sending, disconnects the respawn listener and removes the tracks. |
| `Marker:IsRevaliUser(player?)` | Returns `true` if the player is playing both marker animations.         |
| `Marker:Unload()`              | Stops sending and removes everything, including the global reference.   |

#### `IsRevaliUser(player?)`

The argument can be any of:

| Value      | Meaning            |
| ---------- | ------------------ |
| a `Player` | That player.       |
| a number   | A UserId.          |
| a string   | The player's name. |
| `nil`      | The local player.  |

- It returns `false` when the player doesn't exist, has no character, or has no `Animator`.
- It works with either `Marker:IsRevaliUser(player)` or `Marker.IsRevaliUser(player)`.
- It only checks the animations that are playing right now, so a player who has just spawned may not register for a moment.

### Re-executing and cleanup

Unload it together with your UI:

```lua
local function cleanup()
	Marker:Unload()
	UI:Unload()
end
```

### Examples

List every Revali user in the server:

```lua
local Players = game:GetService("Players")

for _, plr in Players:GetPlayers() do
	if plr ~= Players.LocalPlayer and Marker:IsRevaliUser(plr) then
		print(plr.Name .. " uses Revali")
	end
end
```

---

## Tips

- **Unique names** Module names (across the whole UI) and option names (inside a module) are used as keys for flags and configs.
- **Callbacks aren't wrapped** An error inside a callback is not caught and errors that thread. Keep callbacks simple, or wrap your own code if it can fail.
- **Callbacks on startup** Options never call your callback when they are created. Read `option.Value` (or `UI.Flags`) for the starting value. A module with `Default = true` is the one exception: its callback fires once on the next frame.
- **Scale** Pass `Scale` to `Library.new`. Changing the theme scale afterwards doesn't resize existing elements.
- **Unloading** Call `UI:Unload()` before re-executing your script, so old connections and GUIs are removed.
- **Parenting** The UI parents itself to `gethui()` when available, otherwise to `CoreGui`.
- **Settings-only modules** Use `Selectable = false` for modules that only hold settings, so they don't show a toggle or bind pill.
- **Don't name options `Enabled` or `Bind`.** The module uses those keys in `UI.Flags`.

---

## Full example

```lua
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Library"))()
local Marker = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Marker"))()

local UI = Library.new({
	Name = "Revali",
	ToggleKey = Enum.KeyCode.RightShift,
	StartVisible = false,
	Gradient = true,
})

Marker:SendLog()

-- Combat
local Combat = UI:CreateCategory("Combat", "Fighting features.")

local Killaura = Combat:CreateModule({
	Name = "Killaura",
	Description = "Attacks nearby players.",
	New = true,
	Callback = function(enabled)
		UI:Notify({ Title = "Killaura", Text = enabled and "Enabled" or "Disabled", Duration = 2 })
	end,
})
Killaura:CreateSlider({ Name = "Range", Min = 1, Max = 20, Default = 14, Suffix = " studs" })
Killaura:CreateToggle({ Name = "Require Mouse Down", Description = "Only attacks while LMB is held." })

-- Autowin with a dropdown
local Autowin = Combat:CreateModule({ Name = "Autowin" })
Autowin:CreateDropdown({
	Name = "Autowin Mode",
	Options = { "Consistent", "Shuffle" },
	Default = "Shuffle",
})
Autowin:CreateSlider({ Name = "Shuffle time", Min = 0.05, Max = 1, Default = 0.15, Decimal = 2, Suffix = "s" })

-- Visuals
local Visuals = UI:CreateCategory("Visuals")
local Nametags = Visuals:CreateModule({ Name = "Nametags" })
Nametags:CreateColorPicker({ Name = "Colour", Default = Color3.fromRGB(255, 255, 255) })

-- Settings: ready-made interface and config panels
local Settings = UI:CreateCategory("Settings")
Settings:CreateInterfaceModule()
Settings:CreateConfigModule()

-- Reading values elsewhere
task.spawn(function()
	while task.wait(0.1) do
		if UI.Flags["Killaura"].Enabled then
			local range = UI.Flags["Killaura"]["Range"]
			-- do something with range
		end
	end
end)
```

Please note: These docs are generated by Claude AI, and may not be accurate to library functionality. If you find this a issue, go find another UI Library. With this declaimer being said, **Revali Gui** is NOT generated by AI, Thank you.
