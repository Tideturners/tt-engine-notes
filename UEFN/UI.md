# UI: widgets, Verse fields, buttons and maps
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Design in UMG: small User Widgets, layered under one parent widget.
2. Pass data with Verse fields. This is Epic's current way; its page calls the pure Verse layouts legacy.
3. Preview the widget in the editor first, then in a session.
4. Add a widget to each player with `GetPlayerUI[]` and remove it when the player is done.
5. Give each clickable element a Custom Button with a Triggering Input Action.
6. Put the HUD inside a Safe Zone and test on a phone.
7. Avoid a project folder named UI. Name it UI_Widgets.
8. Avoid the old HUD functions on `player_ui`; use the HUD controller.

## Plan and layout

### [UI-001] UI is made for each player
**Fact:** A custom widget is added to one player and only that player sees it. For everyone, add one widget per player.
**Source:** https://dev.epicgames.com/documentation/fortnite/ingame-user-interfaces-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-002] Build small widgets and layer them
**Fact:** Make one User Widget per part, such as a counter or a health bar, and combine them under one parent. A change to one part then leaves the others alone.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-layout-in-umg-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-003] A canvas belongs at the end
**Fact:** Use the Canvas Panel once as the outer parent, with anchors to the screen. Inside, use Overlay, Stack Box, Grid and Size Box, which adapt to screen sizes.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-layout-in-umg-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-004] Overlay stacks, Stack Box lines up
**Fact:** An Overlay draws its children on top of each other in their order. A Stack Box puts them in a row or a column but does not space them well on its own.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-layout-in-umg-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/widget-types-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-005] Align first, pad last
**Fact:** Use alignment to place images and text, and padding only for small gaps. Epic uses an empty Image widget to force larger gaps.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-layout-in-umg-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-006] Wrap With and Replace With change a layout safely
**Fact:** Right-click a widget in the Hierarchy to put a new container around it or to swap its container. The children stay.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-layout-in-umg-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-007] Safe Zone keeps the UI on the screen
**Fact:** The Safe Zone widget is in UMG since 43.00. It keeps your UI inside the safe area on consoles and phones.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-008] Widgets can be previewed in the editor
**Fact:** Since 42.20 you can play widget animations and click through a widget without a session.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-009] Noto Sans is a ready font
**Fact:** UMG has it as a built-in font since 44.10. Choose it in the Font setting of a Text Block.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-010] Scroll Box builds all its children
**Fact:** The Scroll Box has no virtualization, so every item exists even when it is not visible.
**Do:** Keep long lists short or split them into pages.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-widget-editor-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Verse fields

### [UI-011] Verse fields connect a widget to code
**Fact:** Add a field in the Verse Fields panel of the User Widget, with a name, a type and whether it can change. The widget becomes a class in Verse, and code sets the field on it.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite, https://dev.epicgames.com/documentation/fortnite/verse-fields-examples-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-012] View Bindings use the field inside the widget
**Fact:** Open View Bindings in the widget editor and link a field to a property, such as the text or the visibility. The widget then follows the value without more code.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite, https://dev.epicgames.com/documentation/fortnite/verse-fields-examples-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-013] Events carry a click to Verse
**Fact:** A Verse field can be an event. Bind it to On Clicked of a button in View Bindings, and wait for it or subscribe to it in Verse.
**Source:** https://dev.epicgames.com/documentation/fortnite/tappable-custom-hud-widgets-in-fortnite, https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-014] An event can carry one value
**Fact:** Since 40.20 a field event can have one parameter of type float, int or logic. In Verse it arrives as a tuple with that type.
**Do:** Use it for sliders, amounts and choices.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-015] Events can be subscribed to directly
**Fact:** Since 43.00 every `event` has `Subscribe`, which returns a `cancelable`. Helper classes from older examples are no longer needed and can clash with it.
**Do:** Remove your own Subscribe helpers for events.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40), Epic's Fortnite API files (44.10)
**API 44.10:** `event`, `Subscribe`, `cancelable` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [UI-016] Repair split pins in View Bindings after 44.00
**Fact:** Bindings whose conversion function had a split struct pin stopped working in the game. Widgets that were saved in 44.00 before Epic's fix stay broken until you split the pin again, set its values and save.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-017] Agents can bind field events
**Fact:** The editor's MCP tools can build UMG widgets and bind Verse field events to them since 42.30.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30), https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Show and remove widgets

### [UI-018] GetPlayerUI gives the UI of one player
**Fact:** `GetPlayerUI[]` can fail, so call it in a failure context. `AddWidget` shows a widget, `RemoveWidget` takes it away.
Not compiled yet:
```verse
ShowMenu(Player:player, Menu:widget):void =
    if (PlayerUI := GetPlayerUI[Player]):
        PlayerUI.SetFocus(Menu)
        PlayerUI.AddWidget(Menu, player_ui_slot{InputMode := ui_input_mode.All})
```
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `GetPlayerUI`, `AddWidget`, `RemoveWidget` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-019] A menu needs an input mode
**Fact:** `player_ui_slot` has `ZOrder` and `InputMode`. Epic's menu example sets the mode to All so that the player can click it. The API files list `ui_input_mode` but not its values.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `player_ui_slot`, `ZOrder`, `InputMode`, `ui_input_mode` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-020] SetFocus puts the gamepad on your menu
**Fact:** `SetFocus` on `player_ui` chooses the widget that gets the input. Epic's menu example calls it just before `AddWidget`. Since 44.00 it also finds the right widget among several of one class.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), Epic's Fortnite API files (44.10)
**API 44.10:** `SetFocus`, `player_ui`, `AddWidget` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-021] Keep the widget object
**Fact:** `RemoveWidget` needs the same widget that you added. Store one per player, for example in a map with the player as key, and clear it when the player leaves.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `RemoveWidget` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-022] Clean up when a player leaves
**Fact:** `PlayerRemovedEvent` of the playspace tells you. Cancel your subscriptions and drop the stored widget there.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `PlayerRemovedEvent` found in `/Fortnite.com/Playspaces`
**Label:** official, not tested by us

### [UI-023] Widgets can be hidden and switched off
**Fact:** `SetVisibility` takes a `widget_visibility`, and `SetEnabled` decides whether a widget reacts. Since 43.00 a disabled custom button no longer fires its input action.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `SetVisibility`, `widget_visibility`, `SetEnabled` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-024] Two dialog devices have their own widget types
**Fact:** The Pop-Up Dialog device takes only a Modal Dialog Variant. Epic's pages disagree about using that type in the HUD Message device.
**Do:** Use a plain User Widget for the HUD Message device.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-popups-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-devices-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-025] Popup buttons need a response binding
**Fact:** In the Modal Dialog Variant add the Creative Modal Dialog Viewmodel and bind Get Response Button 1 to the click of your button. The device then reports that button.
**Do:** In the button's settings switch on Selectable and Interactable when Selected.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-popups-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-026] Verse hears which popup button was pressed
**Fact:** `popup_dialog_device` has `RespondingButtonEvent`, which gives the agent and the number of the button. `DismissedEvent` and `TimeOutEvent` report the other ways it can end.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `popup_dialog_device`, `RespondingButtonEvent`, `DismissedEvent`, `TimeOutEvent` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [UI-027] HUD messages can be written from Verse
**Fact:** `Show` on a `hud_message_device` can take the agent, a message and an optional `DisplayTime`. `Hide` and `ClearAllMessages` take messages away.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `Show`, `hud_message_device`, `DisplayTime`, `Hide`, `ClearAllMessages` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

## Buttons

### [UI-028] Custom Button is the one to style
**Fact:** Quiet, Regular and Loud buttons keep Fortnite's look, sound and states. A Custom Button from Palette > Common has no look of its own, so you design everything.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-029] Button animations are bound, not coded
**Fact:** In View Bindings connect OnHighlight to Queue Play Animation Forward and OnUnhighlight to Queue Play Animation Reverse. Give the animation in the In Animation field.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-030] One action serves touch, keys and gamepad
**Fact:** Set Triggering Input Action on a Custom Button. A tap, a key or a gamepad button then all fire its click event, also during play.
**Do:** Add the matching input mapping in Verse, or the action never fires.
**Source:** https://dev.epicgames.com/documentation/fortnite/tappable-custom-hud-widgets-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-031] Verse buttons have the same option
**Fact:** `button`, `button_loud`, `button_regular` and `button_quiet` have `TriggeringInputAction` and `OnClick`. The event gives a `widget_message` with the player and the widget.
Not compiled yet:
```verse
SetUpClose(CloseButton:button_quiet):void =
    set CloseButton.TriggeringInputAction = option{Back}
    CloseButton.OnClick().Subscribe(OnClose)
OnClose(Message:widget_message):void =
    if:
        PlayerUI := GetPlayerUI[Message.Player]
        Root := Message.Source.GetRootWidget[]
    then:
        PlayerUI.RemoveWidget(Root)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/tappable-custom-hud-widgets-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `button`, `TriggeringInputAction`, `OnClick`, `widget_message` found in `/UnrealEngine.com/Temporary/UI`; `button_loud`, `button_regular`, `button_quiet` found in `/Fortnite.com/UI`
**Label:** official, not tested by us

### [UI-032] A Back action closes menus
**Fact:** `Back` in `/Verse.org/Input/UI` is Escape on a keyboard and the Back button on a controller.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-30-fortnite-ecosystem-updates-and-release-notes (40.30), Epic's Fortnite API files (44.10)
**API 44.10:** `Back` found in `/Verse.org/Input/UI`
**Label:** official, not tested by us

### [UI-033] TouchActionWrapper is no longer used
**Fact:** Replace each one with a Custom Button and set the same input action on it. The editor reports an error until all are replaced.
**Source:** https://dev.epicgames.com/documentation/fortnite/tappable-custom-hud-widgets-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite (41.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Widgets made in Verse

### [UI-034] Pure Verse layouts still work
**Fact:** `canvas`, `overlay` and `stack_box` hold slots with other widgets. Epic's overview page calls these ways legacy, but the classes are not marked deprecated in the API files.
**Do:** Use them for small test screens, and UMG for the rest.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-ui-with-verse-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/widget-types-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `canvas`, `overlay`, `stack_box` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-035] text_block needs a message, not a string
**Fact:** `DefaultText` and `SetText` take a `message`. Make one with a `<localizes>` function so that the text can be translated.
Not compiled yet:
```verse
ScoreText<localizes>(Points:int):message = "Score: {Points}"
ShowScore(Block:text_block, Points:int):void =
    Block.SetText(ScoreText(Points))
```
**Source:** https://dev.epicgames.com/documentation/fortnite/widget-types-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `DefaultText`, `SetText` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-036] Text has size, color, shadow and wrapping
**Fact:** `text_block` can change these while the game runs, for example with `SetTextSize`, `SetTextColor` and `SetShadowOffset`. `AutoWrap` and `WrapWidth` control line breaks.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-devices-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `text_block`, `SetShadowOffset` found in `/Fortnite.com/UI`; `SetTextSize`, `SetTextColor`, `AutoWrap`, `WrapWidth` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-037] material_block shows a material you can change
**Fact:** `material_block` puts a material in a Verse layout. Set the parameters of the material to move a bar or change a color. For a plain picture use `texture_block`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-devices-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `material_block`, `texture_block` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-038] Three ready building blocks for tests
**Fact:** `color_block` draws a plain area, `slider_regular` is a slider with `OnValueChanged`, and `MakeCanvasSlot` places a widget at a point. The slider step counts only for gamepad and keyboard, not for the mouse.
**Source:** https://dev.epicgames.com/documentation/fortnite/widget-types-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `color_block`, `MakeCanvasSlot` found in `/UnrealEngine.com/Temporary/UI`; `slider_regular`, `OnValueChanged` found in `/Fortnite.com/UI`
**Label:** official, not tested by us

### [UI-039] vector2 now comes from the UI module
**Fact:** Since 44.00 `vector2` is in `/UnrealEngine.com/Temporary/UI`. A file that also imports the old SpatialMath module gets ambiguous calls, for example for `Distance`.
**Do:** Move to `/Verse.org/SpatialMath` and remove the old import.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), Epic's Fortnite API files (44.10)
**API 44.10:** `vector2`, `Distance` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

## Fortnite's own HUD

### [UI-040] The HUD controller hides parts of Fortnite's HUD
**Fact:** `GetHUDController` on the `fort_playspace` has `ShowElements`, `HideElements` and `ResetElementVisibility`, and a version of each for one player. The similar functions on `player_ui` are deprecated.
Not compiled yet:
```verse
HideMap(Playspace:fort_playspace, Player:player):void =
    Hud := Playspace.GetHUDController()
    Hud.HideElementsForPlayer(Player, array{creative_hud_identifier_minimap{}})
```
**Source:** https://dev.epicgames.com/documentation/fortnite/removing-and-controlling-the-fortnite-default-hud-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `GetHUDController`, `ShowElements`, `HideElements`, `ResetElementVisibility` found in `/Fortnite.com/UI`; `fort_playspace` found in `/Fortnite.com/Playspaces`; `player_ui` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [UI-041] Reset has another name for one player
**Fact:** The versions for one player are `ShowElementsForPlayer`, `HideElementsForPlayer` and `ResetElementsForPlayer`. The last one leaves out the word visibility.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `ShowElementsForPlayer`, `HideElementsForPlayer`, `ResetElementsForPlayer` found in `/Fortnite.com/UI`
**Label:** official, not tested by us

### [UI-042] Two HUD names exist with a typo
**Fact:** The module holds both `creative_hud_identifier_minimap` and `creative_hud_identifier_mimimap`, and both `creative_hud_identifier_shields` and `creative_hud_identifier_shileds`. Use the correctly written ones.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `creative_hud_identifier_minimap`, `creative_hud_identifier_mimimap`, `creative_hud_identifier_shields`, `creative_hud_identifier_shileds` found in `/Fortnite.com/UI`
**Label:** official, not tested by us

### [UI-043] The HUD Controller device needs no code
**Fact:** It hides parts of the HUD, shows your own User Widget in their place, and changes the touch buttons.
**Source:** https://dev.epicgames.com/documentation/fortnite/making-a-custom-hud-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-044] Health, shield and stats come through viewmodels
**Fact:** Devices give their values to a widget through a viewmodel. You bind text or a material parameter to it in View Bindings, with a conversion function when the types differ.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-the-viewmodel-in-umg-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-devices-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-045] Seven kinds of device show your widgets
**Fact:** HUD Message, Pop-Up Dialog, HUD Controller, Stat Creator, Skilled Interaction, Timer and Conversation devices can show custom UI. The User Interfaces template has examples of all of them.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-devices-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Maps

### [UI-046] Verse controls the minimap with layers
**Fact:** Since 44.00 a `map_layer` shows a map to an agent group. Add it to the simulation entity with `AddMapLayer`; its `View`, `Appearance` and `Priority` can change while the game runs.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), Epic's Fortnite API files (44.10)
**API 44.10:** `map_layer`, `AddMapLayer`, `View`, `Appearance`, `Priority` found in `/Fortnite.com/UI/Map`
**Label:** official, not tested by us

### [UI-047] A map can be live, a picture or a material
**Fact:** `map_capture_source` draws the world live, `map_texture_source` shows a texture and `map_material_source` shows a material. `Center` and `Width` say which area it covers.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), Epic's Fortnite API files (44.10)
**API 44.10:** `map_capture_source`, `map_texture_source`, `map_material_source`, `Center`, `Width` found in `/Fortnite.com/UI/Map`
**Label:** official, not tested by us

### [UI-048] Each player sees one map only
**Fact:** Layers do not mix. The enabled layer with the highest priority wins, and at equal priority the newest one. Map Controller devices are ranked in the same list.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/fortnite/making-a-custom-mini-map-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-049] One player can get another map look
**Fact:** Set `Appearance` in your class made from `has_map_member_info`. It replaces the look of the layer for that member only.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), Epic's Fortnite API files (44.10)
**API 44.10:** `Appearance`, `has_map_member_info` found in `/Fortnite.com/UI/Map`
**Label:** official, not tested by us

### [UI-050] The Map Controller device needs no code
**Fact:** It captures the area under its volume and can set shape, zoom and rotation. From Verse, `map_controller_device` has `Activate`, `Deactivate` and `SetCaptureBoxSize`.
**Source:** https://dev.epicgames.com/documentation/fortnite/making-a-custom-mini-map-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `map_controller_device`, `Activate`, `Deactivate`, `SetCaptureBoxSize` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [UI-051] A drawn map starts from a captured picture
**Fact:** Capture Map Image saves a picture you can paint over, and Custom Map Texture puts it back. Epic's page sets NoMipmaps for this picture, while its memory page says that textures without mipmaps fail validation.
**Do:** Finish the island first, and run the Publishing Report with the map in place.
**Source:** https://dev.epicgames.com/documentation/fortnite/making-a-custom-mini-map-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## UI materials and animation

### [UI-052] Materials use less memory than pictures
**Fact:** For shapes, bars and backgrounds use an instance of Epic's UI materials instead of an imported texture.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-custom-ui-with-material-instances-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-053] Epic has six ready meters
**Fact:** Linear, Linear Delta, Pip, Radial, Radial Gauge and Texture Meter are in Fortnite > UI > Materials. Make a material instance and drive its Progress parameter.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-materials-collection-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-054] Progress goes from 0 to 1, or uses a range
**Fact:** With ProgressIsNormalized at 1 give a value from 0 to 1. At 0 the meter uses ProgressRangeMin and ProgressRangeMax, so you can pass raw health.
**Source:** https://dev.epicgames.com/documentation/fortnite/ui-materials-collection-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-055] A new shape instance can be invisible
**Fact:** Set Fill Transparency to 1 in Epic's rectangle material, or nothing is drawn. Epic's page also sets Phys Material to Wood to avoid a clear border.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-custom-ui-with-material-instances-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-056] Widget animations are made in Sequencer
**Fact:** Add an animation in the Animations panel and set keys for opacity, position, scale, or the parameters of a brush material.
**Source:** https://dev.epicgames.com/documentation/fortnite/aninmating-ui-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-057] A condition can start an animation
**Fact:** In View Bindings add a condition, for example value above 0, and link it to Queue Play Animation. Conditions take only float and int.
**Source:** https://dev.epicgames.com/documentation/fortnite/aninmating-ui-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## UI in the world

### [UI-058] A User Widget can stand in the level
**Fact:** Drag it into the viewport and it becomes an entity. In Verse its class has the widget name plus _entity. Change its Verse fields on that class, not on the widget class.
**Source:** https://dev.epicgames.com/documentation/fortnite/inworld-user-widgets-using-scene-graph-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite (41.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-059] Widgets in the world cannot be clicked
**Fact:** They only show things. Put a button device or an interactable part next to them when players should act.
**Source:** https://dev.epicgames.com/documentation/fortnite/inworld-user-widgets-using-scene-graph-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [UI-060] World widgets can look lost
**Fact:** They can be under the ground, turned away or very small, because their size follows the content. Epic suggests a scale of about 10 to begin with.
**Source:** https://dev.epicgames.com/documentation/fortnite/inworld-user-widgets-using-scene-graph-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Names that clash

### [UI-061] A project folder named UI clashes with Epic's module
**Fact:** Since 44.00 there is a UI module in `/Verse.org/SceneGraph`. A project folder, module or definition named UI becomes ambiguous (error 3588), and the same goes for Map together with `/Fortnite.com/UI`.
**Do:** Name the folder UI_Widgets. In an old project write the full path before UI.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us
