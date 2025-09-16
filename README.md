# xsx UI Library
A modern Roblox UI library created by **bungie#0001**, designed for clean, animated user interfaces with tabs, buttons, toggles, labels, sections, notifications, and more.

---

## Setup

```lua
local ui = loadfile("ui.lua")() -- or require the module if you placed it in ReplicatedStorage
```

---

## Initialization

### library:Init([toggleKey: Enum.KeyCode])
Creates and shows the main UI window.

- toggleKey (optional): key used to show/hide the UI (default: RightAlt)
- Returns an internal TabLibrary object to add tabs/components.

Example
```lua
local tabs = ui:Init(Enum.KeyCode.Insert)
```

---

## Tab System

### tabs:NewTab(title: string)
Adds a new tab to the sidebar.

- Returns a Components object.

Example
```lua
local general = tabs:NewTab("General")
```

---

## Components

Each Components object lets you create UI elements inside that tab.

---

### Components:NewLabel(text, alignment)
Create a text label.

- alignment: "left" (default), "center", or "right"
- Returns: LabelFunctions

LabelFunctions
- :Text(newText)
- :Hide()
- :Show()
- :Align(newAlignment)
- :Remove()

---

### Components:NewButton(text, callback)
Create a clickable button.

- callback: function to run on click
- Returns: ButtonFunctions

ButtonFunctions
- :AddButton(text, callback) — add more buttons on the same row (up to 4)
- :Text(newText)
- :Hide()
- :Show()
- :Fire() — trigger callback manually
- :SetFunction(newCallback)
- :Remove()

---

### Components:NewSection(text)
Create a section divider with a horizontal line.

- Returns: SectionFunctions

SectionFunctions
- :Text(newText)
- :Hide()
- :Show()
- :Remove()

---

### Components:NewToggle(text, default, callback)
Create a toggle switch.

- default: boolean (default false)
- callback: function(bool)
- Returns: ToggleFunctions

ToggleFunctions
- :Set(value: boolean) — programmatically toggle
- :State() — returns current boolean state
- :Text(newText)
- :Hide()
- :Show()
- :Remove()

---

## Notifications

### library:InitNotifications()
Creates the notification system.  
Returns a Notification object.

### Notification:Notify(text, duration, type)
Show a notification.

- text: string
- duration: number (seconds)
- type: "notification" | "alert" | "error" | "success" | "information"
- Returns NotificationFunctions

NotificationFunctions
- :Text(newText) — change text mid-display

Example
```lua
local notif = ui:InitNotifications()
notif:Notify("Loading complete!", 3, "success")
```

---

## Watermark

### library:Watermark(text)
Adds a draggable watermark label to the corner of the screen.  
Returns a WatermarkFunctions object.

WatermarkFunctions
- :AddWatermark(text) — add additional watermark labels
- :Text(newText)
- :Hide()
- :Show()
- :Remove()

---

## Introduction

### library:Introduction()
Shows the animated intro splash screen with logos and fades.

---

## Utility Functions

| Function | Description |
|----------|-------------|
| library:GetUsername() | Returns LocalPlayer name |
| library:GetUserId() | Returns LocalPlayer UserId |
| library:GetPlaceId() | Returns current PlaceId |
| library:GetJobId() | Returns current JobId |
| library:Rejoin() | Teleports you back to the current server |
| library:Copy(text) | Copies text to clipboard (Synapse only) |
| library:UnlockFps(new) | Sets FPS cap (Synapse only) |
| library:RoundNumber(int, float) | Rounds number |
| library:CheckIfLoaded() | Returns if game:IsLoaded() |
| library:GetDay(type) | "word", "short", "month", "year" |
| library:GetTime(type) | "24h", "12h", "minute", "half", "second", "full", "ISO", "zone" |
| library:GetMonth(type) | "word", "short", "digit" |
| library:GetWeek(type) | "year_S", "year_M", "day" |
| library:GetYear(type) | "digits", "full" |

---

## Notes

- The UI is draggable.
- Press the toggle key (default: RightAlt) to hide/show it.
- Uses Roblox TweenService for smooth animations.
