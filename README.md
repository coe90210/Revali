# Revali Gui Library — Documentation

A Roblox UI library with draggable panels, toggleable modules with changeable settings, keybinds, notifications, tooltips, accents, gradient, rainbow theming and manual config saving.

- [Quick start](#quick-start)
- [How the UI works](#how-the-ui-works-for-users)
- [Library](#library)
- [Category](#category)
- [Module](#module)
- [Module options](#module-options)
- [Notifications](#notifications)
- [Tooltips](#tooltips)
- [Theming](#theming)
- [Flags](#flags)
- [Configs](#configs)
- [Tips and gotchas](#tips-and-gotchas)
- [Full example](#full-example)

## Revali Marker
This is a new addition to any library. Let's say you created a popular script for a game, and you are running into other users using your script; with marker, you are able to 'tag' the localplayer, which is replicated to all clients. With that being said, you are able to detect ANY user using Revali by the client.
BE CAUTIOUS! If Revali can detect animation, so can GAMES! Make sure you are using Marker library in a game that is not yet aware of the detection. 

## Executor Functionality
Most executors are natively support Revali's Gui Library; However, if for any reason a executor cannot run the library, needed functions are listed below:
- writefile, readfile, isfile, isfolder, makefolder, listfiles, delfile
  
---

## Quick start

```lua
-- Get the Libraries' Loadstring
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Library"))()

-- Create a new UI by calling Library.new({}) and providing a table for parameters
local UI = Library.new({
	Name = "MyHub",
	ToggleKey = Enum.KeyCode.RightShift,
})

-- By calling Library.new returns all the functionality to get started.
-- Start by first creating a category
local Combat = UI:CreateCategory("Combat") -- "Combat" is your category name, and the text that's gonna display

-- Now that you got your first category, Define a variable by calling CreateModule

local KillAura = Combat:CreateModule({
	Name = "Killaura",  -- Name of the module. Text that gets displayed
	Description = "Attacks nearby players.", -- Tooltip that appears when hovered
	New = false, -- (OPTIONAL) When set to true displays a NEW label that tells your users this feature is new
	Callback = function(enabled) -- Happens when pressed. Enabled is a boolean; true or false
		print("Killaura:", enabled)
	end,
})

-- This is a slider
KillAura:CreateSlider({
	Name = "Range", -- Text that gets displayed
	Min = 1, -- Minimum value
	Max = 20, -- Max value 
	Default = 14, -- Default Value
	Suffix = " studs", -- Suffix is like what this slider goes by. Completely optional
	Callback = function(value) -- Happens when Slider gets changed. Value is a number
		print("Range:", value)
	end,
})
```

The library returns a table with a single constructor, `Library.new(config)`. Everything else is a method on the objects it returns.

---

## How the UI works (for users)

| Action | Result |
|---|---|
| Press the toggle key (default `RightShift`) | Shows / hides the whole UI |
| Left click a module | Turns it on / off |
| Right click a module | Expands / collapses its settings (animated) |
| Click the bind pill on a module, then press a key | Binds that key to the module |
| Press `Esc` or `Backspace` while binding | Clears the bind |
| Drag a category title | Moves the panel (snaps to other panels when close) |
| Right click a category title | Collapses / expands the panel (animated) |
| Mouse wheel over a tall panel | Scrolls the module list |
| Hover anything with a description | Instant tooltip |

A module marked **NEW** shows a blue `NEW` pill directly to the left of its bind pill.

Dropdown headers show `>` while closed and `v` while open.

---

## Library

### `Library.new(config) -> UI`

Creates the ScreenGui and returns the library object. All config keys are optional.
Please note some values may be inaccurate. If this is the case, Let the developer know or do a request to get this changed. 

| Key | Type | Default | Description |
|---|---|---|---|
| `Name` | string | `"StyleUI"` | ScreenGui name. Also the startup notification title and the fallback save folder name. |
| `ToggleKey` | `Enum.KeyCode` | `RightShift` | Key that shows / hides the UI. |
| `StartVisible` | boolean | `true` | Set `false` to start hidden. |
| `Scale` | number | `1.02` | Multiplies every size and text size. |
| `AccentColor` | `Color3` | `(52,150,45)` | Main accent (enabled modules, toggles, slider fill, notification bar). |
| `AccentColor2` | `Color3` | `(36,150,140)` | Second colour, used when `Gradient` is on. |
| `Gradient` | boolean | `false` | Blend `AccentColor` into `AccentColor2`. |
| `Rainbow` | boolean | `false` | Start with the rainbow accent on. |
| `RainbowSpeed` | number | `0.15` | Hue cycles per second. |
| `SaveFolder` | string | `Name` or `"RevaliGui"` | Folder used for configs. |
| `BlurImage` | string | `""` | `rbxassetid://` image used as a backdrop. If empty a dark transparent frame is used. |
| `BlurTransparency` | number | `0.45` | Backdrop transparency while the UI is visible. |
| `StartupNotification` | boolean | `true` | Set `false` to skip the "Press RightShift to toggle" notification. |

> `Scale` and the accent colours are stored in a shared theme table, so they apply to the whole library for the session.

### Library methods

| Method | Description |
|---|---|
| `UI:CreateCategory(name, description?)` | Creates a panel. See [Category](#category). |
| `UI:Toggle(state?)` | Show / hide the UI. No argument flips it. |
| `UI:Unload()` | Disconnects every connection and destroys the ScreenGui. |
| `UI:Notify(options)` | Shows a notification. See [Notifications](#notifications). |
| `UI:AddTooltip(guiObject, text)` | Attach an instant tooltip to any GuiObject. |
| `UI:SetAccent(color, color2?)` | Change the accent at runtime. Pass `nil` to keep one of them (`UI:SetAccent(nil, c2)`). |
| `UI:SetGradient(state)` | Turn the gradient on / off. |
| `UI:SetRainbow(state, speed?)` | Turn rainbow on / off, optionally setting the speed. |
| `UI:SaveConfig(name)` | Saves every setting. See [Configs](#configs). |
| `UI:LoadConfig(name)` | Loads a saved config. |
| `UI:DeleteConfig(name)` | Deletes a saved config. |
| `UI:ListConfigs()` | Returns a sorted array of saved config names. |
| `UI:GetConfigData()` | Returns the current UI state as a plain table. |
| `UI:ApplyConfigData(data)` | Applies a table from `GetConfigData`. |

### Library fields

| Field | Description |
|---|---|
| `UI.Flags` | Live values of every module and option. See [Flags](#flags). |
| `UI.Categories` | Array of category objects. |
| `UI.Visible` | Whether the UI is currently shown. |
| `UI.Gui` | The ScreenGui. |
| `UI.Gradient` / `UI.Rainbow` | Current accent mode. |
| `UI.RainbowSpeed` | Writable. Hue cycles per second. |

---

## Category

A draggable panel that holds modules.

### `UI:CreateCategory(name, description?) -> Category`

`description` is the tooltip shown on the title. The default is "Drag to move. Right click to collapse / expand."

The title text is 26 base pixels (scaled by `Scale`).

### Category methods

| Method | Description |
|---|---|
| `Category:CreateModule(options)` | Adds a module row. See [Module](#module). |
| `Category:SetCollapsed(state)` | Collapse (`true`) or expand (`false`) the panel with an animation. |
| `Category:CreateConfigModule(options?)` | Adds a ready-made Save / Load / Delete / Refresh module. `options.Name` changes the module name (default `"Configs"`). |

### Category fields

`Name`, `Collapsed`, `Modules` (array), `Panel`, `Slot`, `Scroll`.

Panels have a maximum height of 420 base pixels. Taller content scrolls.

---

## Module

A module is a row in a category. Left click toggles it, right click opens its settings.

### `Category:CreateModule(options) -> Module`

| Key | Type | Default | Description |
|---|---|---|---|
| `Name` | string | `"Module"` | Text on the row. Also the key in `UI.Flags`. Keep names unique. |
| `Description` | string | none | Tooltip on the row. |
| `Callback` | function(enabled) | none | Fires every time the module is toggled. |
| `Bind` | `Enum.KeyCode` | none | Initial keybind. |
| `Default` | boolean | `false` | Start enabled. The callback fires once on the next frame. |
| `Expanded` | boolean | `false` | Start with the settings open (no animation on creation). |
| `New` | boolean | `false` | Show the blue `NEW` pill. |

```lua
local Speed = Movement:CreateModule({
	Name = "Speed",
	Bind = Enum.KeyCode.X,
	New = true,
	Callback = function(on) print(on) end,
})
```

### Module methods

| Method | Description |
|---|---|
| `Module:Toggle(state?)` | Enable / disable. No argument flips it. Fires `Callback`. |
| `Module:SetExpanded(state, instant?)` | Open / close the settings. Animated unless `instant` is `true`. |
| `Module:SetBind(key)` | Set the keybind. `nil` clears it. |
| `Module:SetNew(state)` | Show / hide the `NEW` pill. |
| `Module:Create<Option>(...)` | Add a control. See [Module options](#module-options). |

### Module fields

| Field | Description |
|---|---|
| `Module.Name` | Name of the module. |
| `Module.Enabled` | Current state. |
| `Module.Expanded` | Whether the settings are open. |
| `Module.IsNew` | Whether the `NEW` pill is shown. |
| `Module.Bind` | Current `Enum.KeyCode` or `nil`. |
| `Module.Options` | Table of option objects, keyed by option name. |
| `Module.Flags` | Live values for this module (same table as `UI.Flags[Module.Name]`). |
| `Module.NoSave` | Set to `true` to exclude the module from configs. |

### The NEW pill

- Blue background, white `NEW` text, fully rounded corners (the same `UICorner` as the bind pill).
- Sits directly to the left of the bind pill. It slides into place automatically, so it still lines up when the bind text changes width.
- The module name shortens to leave room for it.
- Toggle it any time with `Module:SetNew(true)` / `Module:SetNew(false)`, for example to remove the tag after a few versions.
- The colour is `Theme.New` in the library source.
- The pill is not saved in configs. It comes from your script.

### Animated settings

Right clicking a module (or calling `SetExpanded`) tweens the settings open and closed with a 0.22s Quint ease, the same timing as collapsing a category. The arrow on the row rotates with it. While the settings are open, the height follows the content, so opening a dropdown or colour picker inside it resizes smoothly with the panel.

---

## Module options

All options are created on a module and shown inside its settings. Every option accepts `Description` for a tooltip. Every option is stored in `Module.Options[Name]` and returned from its create function.

Option objects share:

| Member | Description |
|---|---|
| `option.Value` | Current value. |
| `option:Set(value, silent?)` | Change the value. Fires the callback unless `silent` is `true`. |
| `option.Type` | `"Toggle"`, `"Slider"`, `"Dropdown"`, `"Color"`, `"Keybind"` or `"TextBox"`. |

### Toggle

```lua
Module:CreateToggle({
	Name = "No Swing",
	Default = true,
	Description = "Skips the swing animation.",
	Callback = function(value) end,
})
```

`Callback` fires on the next frame if `Default` is `true`.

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

| Key | Default | Description |
|---|---|---|
| `Min` / `Max` | `0` / `100` | Range. |
| `Default` | `Min` | Start value (clamped). |
| `Decimal` | `0` | Decimal places the value is rounded to. |
| `Suffix` | `""` | Text after the value, for example `" studs"`. |

`Callback` always fires once on the next frame with the starting value.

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
- The arrow is `>` while the list is closed and `v` while it is open. Picking an item closes the list and resets the arrow.
- `Callback` always fires once on the next frame with the starting value.
- Options are listed in the order given.

### Color picker

```lua
Module:CreateColorPicker({
	Name = "ESP Colour",
	Default = Color3.fromRGB(255, 0, 0),
	Callback = function(color) end,
})
```

Click the swatch row to open a saturation / value square and a hue bar. `option:Set(Color3)` updates it from code.

### Keybind

```lua
Module:CreateKeybind({
	Name = "Boost Key",
	Default = Enum.KeyCode.B,
	Callback = function() end,
	OnChange = function(key) end,
})
```

| Key | Description |
|---|---|
| `Default` | Starting `Enum.KeyCode` (or `nil`). |
| `Callback` | Runs every time the key is pressed. |
| `OnChange` | Runs when the user rebinds (`nil` when cleared). |

Click the row, press a key to bind it, `Esc` / `Backspace` to clear. Hotkeys are ignored while typing in a TextBox.

### TextBox

```lua
Module:CreateTextBox({
	Name = "Target",
	Default = "",
	Placeholder = "player name",
	Callback = function(text, enterPressed) end,
})
```

`Callback` fires when the box loses focus. Read the latest text with `option.Value`.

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

| Key | Default | Description |
|---|---|---|
| `Title` | `"Notification"` | Bold heading. Drawn larger (23 base px) than the description (14 base px). |
| `Text` | `""` | Description, grey, wraps to two lines and truncates after that. |
| `Duration` | `4` | Seconds on screen. A progress bar drains over this time. |
| `Type` | none | `"Warning"` (amber bar), `"Error"` (red bar), or nothing for the accent colour. |

Both lines are truncated with an ellipsis when too long, so keep titles short.

## Send and Unload
Sends a notification, then unloads the entire library. Useful to clean up code for players trying to execute this script on unsupported executors.

```lua
UI:SendAndUnload({
	Title = "Revali",
	Text = "This script doesn't support this place.",
	Duration = 5,
	Type = "Error", -- optional: "Warning" or "Error"
})
```

:SendAndUnload takes your traditional notification parameters. 

---

## Tooltips

Add `Description = "..."` to a module, category (second argument of `CreateCategory`) or any option. The tooltip appears instantly, follows the cursor, flips side near screen edges and hides while dragging.

For your own GuiObjects:

```lua
UI:AddTooltip(someButton, "Text shown on hover")
```

---

## Theming

### Accent

```lua
UI:SetAccent(Color3.fromRGB(120, 80, 255))          -- main colour
UI:SetAccent(nil, Color3.fromRGB(0, 200, 255))      -- gradient end only
UI:SetGradient(true)                                 -- blend the two
UI:SetRainbow(true, 0.2)                             -- cycle hues
UI:SetRainbow(false)                                 -- back to the chosen accent
```

While rainbow is on, `SetAccent` stores the colours but they are not shown until rainbow is turned off.

### Scale

`Library.new({ Scale = 1.2 })` scales every size and text. It must be set at creation time.

### Colours in the source

The `Theme` table at the top of the library controls the palette: `Panel`, `Module`, `Settings`, `Option`, `OptionHover`, `Track`, `Stroke`, `On`, `New`, `Warning`, `Error`, `Text`, `SubText`, fonts and panel sizes.

---

## Flags

`UI.Flags` is the easiest way to read settings from the rest of your script.

```lua
UI.Flags["Killaura"].Enabled      -- module state
UI.Flags["Killaura"].Bind         -- Enum.KeyCode or nil
UI.Flags["Killaura"]["Range"]     -- value of the option named "Range"
```

Flags update immediately when the user changes anything, including when a config is loaded.

> Do not name an option `Enabled` or `Bind`, since those keys are used by the module itself. Option names must also be unique inside one module.

---

## Configs

Saving is always manual. Nothing is saved or loaded automatically.

Requires an executor with `writefile`, `readfile`, `isfile`, `isfolder` and `makefolder` (plus `listfiles` for listing and `delfile` for deleting).

Files are stored at `<SaveFolder>/configs/<name>.json`. Names may contain letters, numbers, spaces, `_` and `-`. Everything else is removed.

```lua
UI:SaveConfig("legit")
UI:LoadConfig("legit")
UI:DeleteConfig("legit")
print(table.concat(UI:ListConfigs(), ", "))
```

Each call also shows a notification: a normal one on success and a red one on failure (for example "Save failed — Enter a config name first.").

Each save / load function returns `ok, message`.

**What is saved**

- Panel position and collapsed state for every category.
- For every module: enabled state, expanded state, keybind and every option (toggles, sliders, dropdowns, colours, keybinds and text boxes).

**What is not saved**

- Buttons and labels.
- Modules with `NoSave = true`. The built-in config module sets this on itself.
- The `NEW` pill.

Loading fires the same callbacks as a user change.

To add the ready-made panel:

```lua
Interface:CreateConfigModule()
```

---

## Tips and gotchas

- **Unique names.** Module names (across the whole UI) and option names (inside a module) are used as keys for flags and configs.
- **Create options before opening.** Options can be added any time, but add them right after creating the module so the first open animates to the right height.
- **Callbacks are protected.** Errors inside callbacks are caught and printed as `[UI Library] callback error: ...` instead of breaking the UI.
- **Callbacks on startup.** Sliders, dropdowns and any toggle with `Default = true` call your callback once on the next frame with their starting value.
- **Scale.** Pass `Scale` to `Library.new`. Changing the theme scale afterwards does not resize existing elements.
- **Unloading.** Call `UI:Unload()` before re-executing your script so old connections and GUIs are removed.
- **Executor support.** The UI parents itself to `gethui()` if available, otherwise `CoreGui`, otherwise `PlayerGui`. `UIShadow` is optional: if the class is missing the shadows are skipped.

---

## Full example

```lua
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Library"))()

local UI = Library.new({
	Name = "Revali",
	ToggleKey = Enum.KeyCode.RightShift,
	StartVisible = false,
	Gradient = true,
})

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

-- Settings
local Settings = UI:CreateCategory("Settings")
local GUI = Settings:CreateModule({ Name = "GUI", Expanded = true })
GUI:CreateToggle({ Name = "Rainbow", Callback = function(v) UI:SetRainbow(v) end })
GUI:CreateColorPicker({ Name = "Accent", Default = Color3.fromRGB(52, 150, 45), Callback = function(c) UI:SetAccent(c) end })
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
