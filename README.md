# Revali Gui Library — Documentation

A Roblox UI library with draggable panels, toggleable modules with settings, keybinds, notifications, tooltips, accent / gradient / rainbow theming and manual config saving. It also ships with **Revali Marker**, a small separate script that lets Revali users recognise each other.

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
- [Flags](#flags)
- [Configs](#configs)
- [Update notification](#update-notification)
- [Revali Marker](#revali-marker)
- [Tips and gotchas](#tips-and-gotchas)
- [Full example](#full-example)

---

## Requirements

Most executors support the library out of the box. If one doesn't, these are the functions it relies on:

| Feature | Needs |
|---|---|
| Loading the library | `game:HttpGet`, `loadstring` |
| Parenting the UI | `gethui` (falls back to `CoreGui`) |
| Saving / loading configs | `writefile`, `readfile`, `isfile`, `isfolder`, `makefolder` |
| Listing configs | `listfiles` |
| Deleting configs | `delfile` |
| Update notification | `game:HttpGet` plus the config file functions |

If the file functions are missing, the UI still works. Saving, loading and the update check simply report that they can't run (or stay silent in the case of the update check).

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

| Action | Result |
|---|---|
| Press the toggle key (default `RightShift`) | Shows / hides the whole UI |
| Left click a module | Turns it on / off |
| Right click a module | Opens / closes its settings (instant) |
| Click the bind pill on a module, then press a key | Binds that key to the module |
| Press `Esc` or `Backspace` while binding | Clears the bind |
| Drag a category title | Moves the panel. It eases along, snaps to nearby panels and can't overlap them or leave the screen |
| Right click a category title | Collapses / expands the panel (animated) |
| Mouse wheel over a tall panel | Scrolls the module list |
| Drag a slider | The fill glides to the value and the knob grows while held |
| Hover anything with a description | Instant tooltip |

- A module marked **NEW** shows a blue `NEW` pill directly to the left of its bind pill.
- Dropdown headers show `>` while closed and `v` while open.
- Hotkeys are ignored while you are typing in a text box.

---

## Library

### `Library.new(config) -> UI`

Creates the ScreenGui and returns the library object. All keys are optional.

| Key | Type | Default | Description |
|---|---|---|---|
| `Name` | string | `"StyleUI"` | ScreenGui name, startup notification title and fallback save folder name. |
| `ToggleKey` | `Enum.KeyCode` | `RightShift` | Key that shows / hides the UI. |
| `StartVisible` | boolean | `true` | Set `false` to start hidden. |
| `StartupNotification` | boolean | `true` | Set `false` to skip the "Press RightShift to toggle" notification. |
| `Scale` | number | `1.02` | Multiplies every size and text size. |
| `AutoScale` | boolean | `true` | Shrinks the whole UI so every category fits the screen. Set `false` to use a fixed scale. |
| `UIScale` | number | `1` | The fixed scale used when `AutoScale = false`. |
| `MinScale` | number | `0.35` | Auto fit never shrinks below this. |
| `MaxScale` | number | `1` | Auto fit never grows above this. |
| `AllowOverlap` | boolean | `false` | Let panels be dragged over each other. Panels can never leave the screen. |
| `AccentColor` | `Color3` | `(52,150,45)` | Main accent (enabled modules, toggles, slider fill, notification bar). |
| `AccentColor2` | `Color3` | `(36,150,140)` | Second colour, used when `Gradient` is on. |
| `Gradient` | boolean | `false` | Blend `AccentColor` into `AccentColor2`. |
| `Rainbow` | boolean | `false` | Start with the rainbow accent on. |
| `RainbowSpeed` | number | `0.15` | Hue cycles per second. |
| `SaveFolder` | string | `Name`, or `"RevaliGui"` | Folder used for configs and the update cache. |
| `BlurImage` | string | `""` | `rbxassetid://` image used as the backdrop. If empty, a dark transparent frame is used. |
| `BlurTransparency` | number | `0.45` | Backdrop transparency while the UI is visible. |
| `CheckUpdates` | boolean | `true` | Notify when the library source on GitHub has changed. See [Update notification](#update-notification). |

> `Scale` and the accent colours are stored in a shared theme table, so they apply to the whole library for the session.

### Library methods

| Method | Description |
|---|---|
| `UI:CreateCategory(name, description?)` | Creates a panel. See [Category](#category). |
| `UI:Toggle(state?)` | Shows / hides the UI. No argument flips it. |
| `UI:Unload()` | Disconnects every connection and destroys the ScreenGui. |
| `UI:Notify(options)` | Shows a notification. See [Notifications](#notifications). |
| `UI:SendAndUnload(options)` | Shows a notification, hides the menu immediately, then unloads everything once it has finished. |
| `UI:AddTooltip(guiObject, text)` | Attaches an instant tooltip to any GuiObject. |
| `UI:SetAccent(color, color2?)` | Changes the accent at runtime. Pass `nil` to keep one of them: `UI:SetAccent(nil, c2)`. |
| `UI:SetGradient(state)` | Turns the gradient on / off. |
| `UI:SetRainbow(state, speed?)` | Turns rainbow on / off, optionally setting the speed. |
| `UI:SetScale(scale?)` | Forces a fixed UI scale. `UI:SetScale(nil)` goes back to auto fit. |
| `UI:SetOverlap(state)` | Allows / blocks panels overlapping while dragging. |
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

| Method | Description |
|---|---|
| `Category:CreateModule(options)` | Adds a module row. See [Module](#module). |
| `Category:SetCollapsed(state)` | Collapses (`true`) or expands (`false`) the panel with an animation. |
| `Category:CreateConfigModule(options?)` | Adds a ready-made Save / Load / Delete / Refresh module. See [Configs](#configs). |

### Category fields

`Name`, `Collapsed`, `Modules` (array), `Panel`, `Slot`, `Scroll`.

Panels are 240 base pixels wide and at most 420 base pixels tall. Taller content scrolls.

---

## Module

A module is a row in a category. Left click toggles it, right click opens its settings.

### `Category:CreateModule(options) -> Module`

| Key | Type | Default | Description |
|---|---|---|---|
| `Name` | string | `"Module"` | Text on the row, and the key in `UI.Flags`. Keep names unique. |
| `Description` | string | none | Tooltip on the row. |
| `Callback` | function(enabled) | none | Fires every time the module is toggled. |
| `Bind` | `Enum.KeyCode` | none | Initial keybind. |
| `Default` | boolean | `false` | Start enabled. The callback fires once on the next frame. |
| `Expanded` | boolean | `false` | Start with the settings open. |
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
| `Module:Toggle(state?)` | Enables / disables. No argument flips it. Fires `Callback`. |
| `Module:SetExpanded(state)` | Opens / closes the settings instantly. |
| `Module:SetBind(key)` | Sets the keybind. `nil` clears it. |
| `Module:SetNew(state)` | Shows / hides the `NEW` pill. |
| `Module:Create<Option>(...)` | Adds a control. See [Module options](#module-options). |

### Module fields

| Field | Description |
|---|---|
| `Module.Name` | Name of the module. |
| `Module.Enabled` | Current state. |
| `Module.Expanded` | Whether the settings are open. |
| `Module.IsNew` | Whether the `NEW` pill is shown. |
| `Module.Bind` | Current `Enum.KeyCode`, or `nil`. |
| `Module.Options` | Table of option objects, keyed by option name. |
| `Module.Flags` | Live values for this module (the same table as `UI.Flags[Module.Name]`). |
| `Module.NoSave` | Set to `true` to exclude the module from configs. |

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

Options are created on a module and shown inside its settings. Every option accepts `Description` for a tooltip, is stored in `Module.Options[Name]` (except buttons and labels) and is returned from its create function.

Shared members:

| Member | Description |
|---|---|
| `option.Value` | Current value. |
| `option:Set(value, silent?)` | Changes the value. Fires the callback unless `silent` is `true`. |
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

`Callback` fires once on the next frame if `Default` is `true`.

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

- Drag anywhere on the row. The fill glides to the new value over 0.1 seconds and the knob grows while you hold it.
- `option:Set(value)` animates the fill too.
- `Callback` always fires once on the next frame with the starting value.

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
- The list opens and closes instantly.
- Options are listed in the order given. `Default` falls back to the first option.
- `Callback` always fires once on the next frame with the starting value.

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

| Key | Description |
|---|---|
| `Default` | Starting `Enum.KeyCode` (or `nil`). |
| `Callback` | Runs every time the key is pressed. |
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

`Callback` fires when the box loses focus. Read the latest text with `option.Value`. `option:Set(text)` changes the text without firing the callback.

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
| `Title` | `"Notification"` | Bold heading, drawn larger (23 base px) than the description (14 base px). |
| `Text` | `""` | Grey description. It wraps to two lines and is truncated after that. |
| `Duration` | `4` | Seconds on screen. A progress bar drains over this time. |
| `Type` | none | `"Warning"` (amber bar), `"Error"` (red bar), or nothing for the accent colour. |

Keep titles short, since they are truncated with an ellipsis.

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

### Scale

- `Library.new({ Scale = 1.2 })` scales every size and text. It has to be set at creation time.
- Auto fit shrinks the whole UI to fit the screen. Use `AutoScale`, `MinScale` and `MaxScale` to tune it, or `UI:SetScale(0.8)` to force a value.

### Colours in the source

The `Theme` table at the top of the library controls the palette: `Panel`, `Module`, `Settings`, `Option`, `OptionHover`, `Track`, `Stroke`, `On`, `New`, `Warning`, `Error`, `Text`, `SubText`, fonts and panel sizes.

---

## Flags

`UI.Flags` is the easiest way to read settings from the rest of your script.

```lua
UI.Flags["Killaura"].Enabled   -- module state
UI.Flags["Killaura"].Bind      -- Enum.KeyCode or nil
UI.Flags["Killaura"]["Range"]  -- value of the option named "Range"
```

Flags update immediately when the user changes anything, including when a config is loaded.

> Don't name an option `Enabled` or `Bind`, because the module uses those keys. Option names must be unique inside one module.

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

Each call shows a notification: a normal one on success and a red one on failure (for example "Save failed: Enter a config name first."). Each function also returns `ok, message`.

### What is saved

- Panel position and collapsed state for every category.
- For every module: enabled state, expanded state, keybind and every option (toggles, sliders, dropdowns, colours, keybinds and text boxes).

### What is not saved

- Buttons and labels.
- Modules with `NoSave = true`. The built-in config module sets this on itself.
- The `NEW` pill.

Loading fires the same callbacks as a user change.

### Ready-made config panel

```lua
Settings:CreateConfigModule()
Settings:CreateConfigModule({ Name = "Profiles", Default = "main" })
```

| Key | Default | Description |
|---|---|---|
| `Name` | `"Configs"` | Name of the module. |
| `Default` | `"default"` | Text the **Config Name** box starts with. |

The module is collapsed by default. It has a name box, **Save**, **Load**, **Delete** and **Refresh List** buttons, and a line listing the saved configs.

---

## Update notification

The library can tell you when its own source has changed on GitHub, without any version numbers.

- On startup it downloads the library source in the background and compares it with a copy saved at `<SaveFolder>/library_cache.lua`.
- If they differ, it shows a **"Revali Library has updated"** notification, then saves the new copy so it only appears once per change.
- The first run is silent because there is nothing to compare against.
- Any change to the file counts, even a small one. GitHub's raw links can be cached for a few minutes after a push.
- It needs the file functions listed in [Requirements](#requirements). Without them it does nothing.
- Turn it off with `Library.new({ CheckUpdates = false })`.

---

## Revali Marker

Revali Marker is a separate script that lets Revali users recognise each other in a server. It is not part of the UI library, and it works with any UI.

```lua
local Marker = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Marker"))()
```

> **Warning:** the marker is a public, visible signal. Because of how it is replicated, a game can detect it too. Only use it in games you are sure won't check for it.

### How it works

- **Sending:** your character plays two Roblox-owned animations on its `Animator`. They run looped at the lowest priority (`Core`) with a weight of `0.001`, so they never override a real animation and are practically invisible.
- **Replication:** animation tracks played on your own character replicate to the server and to other clients, so everyone can see which tracks are playing on you.
- **Detecting:** a player counts as a Revali user only when **both** marker animations are playing on their character at the same time.
- **Respawns:** the marker is re-sent automatically whenever your character spawns.
- **Keep-alive:** every 2 seconds it checks that both tracks are still playing and replays them if a game stopped them.

### Quick start

```lua
local Marker = loadstring(game:HttpGet("https://raw.githubusercontent.com/coe90210/Revali/refs/heads/main/Marker"))()

Marker:SendLog() -- start sending the marker

-- check a player
if Marker:IsRevaliUser(somePlayer) then
	print(somePlayer.Name .. " uses Revali")
end
```

> The header comment in the script says `SendLog` is called automatically, but the script as published only defines it. Call `Marker:SendLog()` yourself. It's safe to call again, since it does nothing while the marker is already sending.

### API

| Method | Description |
|---|---|
| `Marker:SendLog()` | Starts sending the marker. Safe to call more than once. |
| `Marker:StopLog()` | Stops sending, disconnects the respawn listener and removes the tracks. |
| `Marker:IsRevaliUser(player?)` | Returns `true` if the player is playing both marker animations. |
| `Marker:Unload()` | Stops sending and removes everything, including the global reference. |

#### `IsRevaliUser(player?)`

The argument can be any of:

| Value | Meaning |
|---|---|
| a `Player` | That player. |
| a number | A UserId. |
| a string | The player's name. |
| `nil` | The local player. |

- It returns `false` when the player doesn't exist, has no character, or has no `Animator`.
- It works with either `Marker:IsRevaliUser(player)` or `Marker.IsRevaliUser(player)`.
- It only checks the animations that are playing right now, so a player who has just spawned may not register for a moment.

### Settings

These fields exist on the Marker table:

| Field | Value | Description |
|---|---|---|
| `MarkerIds` | `{ 507770453, 507770677 }` | The animations that make up the marker. All of them must be playing. |
| `Priority` | `Enum.AnimationPriority.Core` | Lowest priority, so it never overrides a real animation. |
| `Weight` | `0.001` | Practically invisible. |

> Don't change these. Detection only works between versions that use the same ids.

### Re-executing and cleanup

The Marker stores itself in `getgenv().RevaliMarker` (or `_G` where `getgenv` isn't available). Executing the script again unloads the previous copy first, so you never end up with two markers running.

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
for _, plr in ipairs(game:GetService("Players"):GetPlayers()) do
	if plr ~= game:GetService("Players").LocalPlayer and Marker:IsRevaliUser(plr) then
		print(plr.Name .. " uses Revali")
	end
end
```

Notify when a Revali user is in the server:

```lua
local Players = game:GetService("Players")

local function check(plr)
	task.wait(3) -- give their character time to load
	if Marker:IsRevaliUser(plr) then
		UI:Notify({ Title = "Revali", Text = plr.Name .. " is using Revali", Duration = 4 })
	end
end

for _, plr in ipairs(Players:GetPlayers()) do
	if plr ~= Players.LocalPlayer then
		task.spawn(check, plr)
	end
end
Players.PlayerAdded:Connect(check)
```

---

## Tips and gotchas

- **Unique names.** Module names (across the whole UI) and option names (inside a module) are used as keys for flags and configs.
- **Callbacks aren't wrapped.** An error inside a callback is not caught and errors that thread. Keep callbacks simple, or wrap your own code if it can fail.
- **Callbacks on startup.** Sliders, dropdowns and any toggle with `Default = true` call your callback once on the next frame with their starting value.
- **Scale.** Pass `Scale` to `Library.new`. Changing the theme scale afterwards doesn't resize existing elements.
- **Unloading.** Call `UI:Unload()` before re-executing your script, so old connections and GUIs are removed.
- **Parenting.** The UI parents itself to `gethui()` when available, otherwise to `CoreGui`.
- **Shadows.** `UIShadow` is optional. If the class is missing on a client, the shadows are skipped.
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
