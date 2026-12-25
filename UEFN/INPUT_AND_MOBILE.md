# Input, touch and controllers
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Start with the ready input actions in Epic's modules.
2. Get `GetPlayerInput[Player]`, add the mapping, then subscribe to the action's events.
3. Use `BeginDetectEvent` when you want one reaction per press.
4. Check `PreferredInputMethod` when you build a UI for touch and gamepad.
5. For buttons on the HUD use a Custom Button with a Triggering Input Action: one setup for all devices.
6. Avoid input as scene events in a release: it is experimental.
7. Avoid the old `/UnrealEngine.com/ControlInput` module.

## Input actions

### [INPUT-001] Input works through /Verse.org/Input
**Fact:** `GetPlayerInput[]` gives the `player_input` of one player. It left Experimental in 40.40. The older module `/UnrealEngine.com/ControlInput` is deprecated and has other event names.
**Source:** https://dev.epicgames.com/documentation/fortnite/player-input-in-verse-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/40-40-fortnite-ecosystem-updates-and-release-notes (40.40), Epic's Fortnite API files (44.10)
**API 44.10:** `GetPlayerInput`, `player_input` found in `/Verse.org/Input`
**Label:** official, not tested by us

### [INPUT-002] A mapping must be active before its actions send anything
**Fact:** An input action is one thing a player can do; a mapping is a group of them with default keys. Add the mapping with `AddInputMapping` first.
Not compiled yet:
```verse
WatchJump(Player:player):void =
    if (PlayerInput := GetPlayerInput[Player]):
        PlayerInput.AddInputMapping(TraversalMapping)
        Events := PlayerInput.GetInputEvents(Jump)
        Events.BeginDetectEvent.Subscribe(OnJump)
OnJump(Player:player, Pressed:logic):void =
    Print("Jump pressed")
```
**Source:** https://dev.epicgames.com/documentation/fortnite/player-input-in-verse-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `AddInputMapping` found in `/Verse.org/Input`
**Label:** official, not tested by us

### [INPUT-003] Ready character actions are in three mappings
**Fact:** `TraversalMapping` has `Jump`, `Crouch`, `Sprint` and `Move`. `RangedWeaponMapping` has `Reload`, `WeaponPrimary` and `WeaponSecondary`, and `InteractMapping` has `Interact`. All are in `/Fortnite.com/Input/Character`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `TraversalMapping`, `Jump`, `Crouch`, `Sprint`, `Move`, `RangedWeaponMapping`, `Reload`, `WeaponPrimary` found in `/Fortnite.com/Input/Character`
**Label:** official, not tested by us

### [INPUT-004] Ready menu actions are in the UI module
**Fact:** `/Verse.org/Input/UI` has `MenuNavigationMapping` with `Back` and tab and page actions, and mappings for inventory, crafting and map menus. `Back` is Escape on a keyboard and the back button on a controller.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/40-30-fortnite-ecosystem-updates-and-release-notes (40.30)
**API 44.10:** `MenuNavigationMapping`, `Back` found in `/Verse.org/Input/UI`
**Label:** official, not tested by us

### [INPUT-005] An input action has five events
**Fact:** `BeginDetectEvent` comes first. Then come `DetectionOngoingEvent`, and `TriggerActivationEvent` when the input counts. It ends with either `EndDetectEvent` or `CancelActivationEvent`, never both.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse, Epic's Fortnite API files (44.10)
**API 44.10:** `BeginDetectEvent`, `DetectionOngoingEvent`, `TriggerActivationEvent`, `EndDetectEvent`, `CancelActivationEvent` found in `/Verse.org/Input`
**Label:** official, not tested by us

### [INPUT-006] TriggerActivationEvent can fire twice per press
**Fact:** `Jump` fires it on press with true and on release with false.
**Do:** Use `BeginDetectEvent` for exactly one reaction, or read the value.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse
**API 44.10:** `Jump` found in `/Fortnite.com/Input/Character`; `BeginDetectEvent` found in `/Verse.org/Input`
**Label:** official, not tested by us

### [INPUT-007] Hold time comes with the event
**Fact:** `DetectionOngoingEvent`, `EndDetectEvent` and `CancelActivationEvent` carry the seconds since the press.
**Do:** Use this number for charging, instead of counting events.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse
**API 44.10:** `DetectionOngoingEvent`, `EndDetectEvent`, `CancelActivationEvent` found in `/Verse.org/Input`
**Label:** official, not tested by us

### [INPUT-008] Move gives forward and left
**Fact:** `Move` sends a `vector3`. `Forward` is positive for forward, `Left` is positive when the player moves right, and `Up` stays 0. Values lie between -1 and 1.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse, https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `Move` found in `/Fortnite.com/Input/Character`; `vector3`, `Forward`, `Left`, `Up` found in `/Verse.org/SpatialMath`
**Label:** official, not tested by us

### [INPUT-009] Do not remove the last hold on a Fortnite mapping
**Fact:** Fortnite itself uses mappings such as `TraversalMapping`. If you remove it with `RemoveInputMapping`, or cancel the only hold from `AddMapping`, the player can no longer move or jump.
**Do:** Use one style per mapping, and never remove a character mapping from a player who is still playing.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse
**API 44.10:** `TraversalMapping` found in `/Fortnite.com/Input/Character`; `RemoveInputMapping`, `AddMapping` found in `/Verse.org/Input`
**Label:** official, not tested by us

### [INPUT-010] Input events can react on the player's device
**Fact:** The five events are marked as predicted in 44.10, so predicted code can answer without waiting for the server.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [INPUT-011] Epic's Input Trigger device needs less code
**Fact:** `input_trigger_device` listens to one button and has `PressedEvent`, `ReleasedEvent` and `IsHeld[]`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `input_trigger_device`, `PressedEvent`, `ReleasedEvent`, `IsHeld` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

## Which device the player uses

### [INPUT-012] Ask for the preferred input, not the platform
**Fact:** `PreferredInputMethod` on `player_input` is keyboard and mouse, gamepad or touch. Use it for most UI choices.
**Source:** https://dev.epicgames.com/documentation/fortnite/player-input-device-info-in-fortnite
**API 44.10:** `PreferredInputMethod`, `player_input` found in `/Verse.org/Input`
**Label:** official, not tested by us

### [INPUT-013] AvailableInputDevices lists the hardware
**Fact:** It has `Gamepad`, `Keyboard`, `Mouse` and `Touch`, each true or false. Several can be true on one machine. Wrong keyboard reports on consoles and phones were fixed in 44.00.
**Do:** Use it only when a feature needs that hardware. Read it on join, and again when the player may have changed device, for example from keyboard to gamepad.
**Source:** https://dev.epicgames.com/documentation/fortnite/player-input-device-info-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `Gamepad`, `Keyboard`, `Mouse`, `Touch` found in `/Verse.org/Input`
**Label:** official, not tested by us

## Touch and pointer

### [INPUT-014] Virtual Pointer gives one pointer for finger, mouse and stick
**Fact:** Add `TouchMapping` and subscribe to `PointerSelect`. On a gamepad the left stick moves a pointer on the screen. It can be published since 42.00.
**Source:** https://dev.epicgames.com/documentation/fortnite/virtual-pointer-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** `TouchMapping`, `PointerSelect` found in `/Verse.org/Input/UI`
**Label:** official, not tested by us

### [INPUT-015] Pointer mode stops the player from moving
**Fact:** While `TouchMapping` is active, movement and camera are off. The pointer does not work while a Fortnite menu is open. `ReleaseFromStasis` on the character lets the player move again.
**Do:** Remove `TouchMapping` when the pointer is no longer needed.
**Source:** https://dev.epicgames.com/documentation/fortnite/virtual-pointer-in-fortnite
**API 44.10:** `TouchMapping` found in `/Verse.org/Input/UI`; `ReleaseFromStasis` found in `/Fortnite.com/Characters`
**Label:** official, not tested by us

### [INPUT-016] The name is TouchMapping
**Fact:** The 41.30 note writes TouchInputMapping. The API files and the current page have `TouchMapping`.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/41-30-fortnite-ecosystem-updates-and-release-notes (41.30), https://dev.epicgames.com/documentation/fortnite/virtual-pointer-in-fortnite
**API 44.10:** `TouchMapping` found in `/Verse.org/Input/UI`
**Label:** official, not tested by us

### [INPUT-017] Pinch zoom can be published since 43.00
**Fact:** `PointerZoom` reads a pinch, the scroll wheel and the right stick. Its page still says Experimental; the 43.00 note is newer and lifts it. Touch values are 50 times larger than before 43.00.
**Do:** Tune the strength for touch, wheel and stick separately.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/fortnite/virtual-pointer-in-fortnite
**API 44.10:** `PointerZoom` found in `/Verse.org/Input/UI`
**Label:** official, not tested by us

### [INPUT-018] Turning with two fingers is experimental
**Fact:** `PointerRotate` is in the API files, but still experimental: the 43.10 note says so, and no later note lifts it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10), Epic's Fortnite API files (44.10)
**API 44.10:** `PointerRotate` found in `/Verse.org/Input/UI`
**Label:** official, not tested by us

### [INPUT-019] A tap can be turned into a line into the world
**Fact:** `DeprojectViewportToWorld` gives origin and direction for a point on the screen, and `ProjectWorldToViewport[]` does the reverse. Sweep along the line to find what was tapped.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00), Epic's Fortnite API files (44.10)
**API 44.10:** `DeprojectViewportToWorld`, `ProjectWorldToViewport` found in `/Verse.org/Input`
**Label:** official, not tested by us

## HUD and touch buttons

### [INPUT-020] One Custom Button serves touch, keys and gamepad
**Fact:** Set Triggering Input Action on a Custom Button in the widget. A tap or the bound key then fires the same click. Its earlier container, TouchActionWrapper, is deprecated.
**Do:** Add the mapping of that action in Verse, or the key does nothing.
**Source:** https://dev.epicgames.com/documentation/fortnite/tappable-custom-hud-widgets-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite (41.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [INPUT-021] Buttons made in Verse can do the same
**Fact:** Verse buttons have `TriggeringInputAction` and `OnClick`.
**Source:** https://dev.epicgames.com/documentation/fortnite/tappable-custom-hud-widgets-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `TriggeringInputAction`, `OnClick` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [INPUT-022] Hotbar slots have their own mapping
**Fact:** `HotbarMapping` in `/Verse.org/Input/Gameplay` brings ready key combinations for hotbar slots. The slot actions themselves are chosen in the widget editor; they are not in the API files.
**Source:** https://dev.epicgames.com/documentation/fortnite/tappable-custom-hud-widgets-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `HotbarMapping` found in `/Verse.org/Input/Gameplay`
**Label:** official, not tested by us

### [INPUT-023] Default touch buttons can be moved, restyled or hidden
**Fact:** Make a User Widget with Touch Control Layout Override widgets and give it to a HUD Controller device. This can be published.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00), https://dev.epicgames.com/documentation/en-us/fortnite/41-30-fortnite-ecosystem-updates-and-release-notes (41.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [INPUT-024] An icon can change while the player's layout stays
**Fact:** With Apply Canvas Transform off on the override widget, only your icon is used. Position and size then stay as the player set them.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [INPUT-025] Keep the HUD inside the safe area
**Fact:** The Safe Zone widget keeps your UI inside the visible part of the screen on phones and consoles. It is available since 43.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [INPUT-026] A touch button disappears when its action is off
**Fact:** If you turn off a default action in Verse, its touch button is hidden.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [INPUT-027] A default action can get a new meaning
**Fact:** Subscribe to `Jump` in a game without jumping and run your own code. The touch button for it is already on the screen.
**Source:** https://dev.epicgames.com/documentation/fortnite/tappable-custom-hud-widgets-in-fortnite
**API 44.10:** `Jump` found in `/Fortnite.com/Input/Character`
**Label:** official, not tested by us

### [INPUT-028] A listener on the fire button can hide the build button
**Fact:** On phones, listening to `WeaponPrimary` may hide the build button. The 44.00 notes list it.
**Do:** Test building on a phone if your island allows it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `WeaponPrimary` found in `/Fortnite.com/Input/Character`
**Label:** official, not tested by us

## Input as scene events (experimental)

### [INPUT-029] Entities can receive input (experimental)
**Fact:** `Subscribe` on `player_input` sends a player's input to an entity, whose components get it in `OnReceive` as `logic_input_event` or `vector_input_event`. Islands with it cannot be published.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse
**API 44.10:** `Subscribe`, `player_input`, `logic_input_event`, `vector_input_event` found in `/Verse.org/Input`; `OnReceive` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [INPUT-030] Priorities decide who gets input first (experimental)
**Fact:** `/Verse.org/Input/InputPriorities` has `Modal`, `Menu`, `HUD` and `Game`, from first to last. Returning true in `OnReceive` stops lower ones.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse
**API 44.10:** `Modal`, `Menu`, `HUD`, `Game` found in `/Verse.org/Input/InputPriorities`; `OnReceive` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [INPUT-031] Consuming input does not stop Fortnite (experimental)
**Fact:** The character still jumps or fires when your code consumes the event. The events come from the server, so they arrive a little late.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse, https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us
