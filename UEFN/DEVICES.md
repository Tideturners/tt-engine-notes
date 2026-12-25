# Devices from Verse
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Put your rules in a `creative_device` of your own and point it at Epic's devices with `@editable` fields.
2. Subscribe to device events in `OnBegin`. Keep the `cancelable` when the subscription must end.
3. Look at the event's type first: some give an `agent`, some an optional one.
4. Find many objects with one tag type and `FindCreativeObjectsWithTag`.
5. Prefer an Epic device for a standard job and use Verse to connect devices.
6. Devices and Scene Graph entities do not talk to each other without your Verse code.
7. Avoid renaming a device class that is already placed: its copies become placeholders.

## Your own device

### [DVC-001] A Verse device is a class made from creative_device
**Fact:** `creative_device` is the base for devices you write. `OnBegin` runs when the game starts and may wait, `OnEnd` runs when the device is torn down and may not.
Not compiled yet:
```verse
door_rules_device := class(creative_device):
    @editable
    Trigger:trigger_device = trigger_device{}
    OnBegin<override>()<suspends>:void =
        Trigger.TriggeredEvent.Subscribe(OnTriggered)
    OnTriggered(MaybeAgent:?agent):void =
        if (Agent := MaybeAgent?):
            Trigger.Disable()
```
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/create-your-own-device-using-verse-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `creative_device`, `OnBegin`, `OnEnd` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-002] A new device appears in the level only after a build
**Fact:** Create the file in Verse Explorer with the Verse Device template and build the code. The device is then in the Content Browser, in the folder CreativeDevices, and you drag it into the level.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/create-your-own-device-using-verse-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-003] Editable fields connect devices to each other
**Fact:** A field marked `@editable` shows in the Details panel, where you choose the placed device.
**Do:** Check every reference in the Details panel after placing the device.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/create-your-own-device-using-verse-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-004] Epic's devices cannot be a base class
**Fact:** Epic's devices come from `creative_device_base` and are final. You use them by reference and cannot subclass them.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `creative_device_base` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-005] A renamed or deleted device class leaves placeholders
**Fact:** When the class of a placed device is missing, the editor puts a placeholder there and keeps its values. The level cannot be saved until you restore the class, replace it or delete the placeholder.
**Do:** Open Tools > Data Recovery. Replace and Delete work on all placeholders of that class and cannot be undone.
**Source:** https://dev.epicgames.com/documentation/fortnite/data-recovery-system-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-006] Some calls must run from a failure context
**Fact:** `TeleportTo[]` can fail and is called with square brackets inside an `if`. `MoveTo` waits until the move ends and returns a `move_to_result`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `TeleportTo`, `MoveTo`, `move_to_result` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

## Events

### [DVC-007] Device events can be subscribed to or awaited
**Fact:** A device event is `listenable`. `Subscribe` calls your function each time and returns a `cancelable`; `Await` waits once inside a function that may wait.
**Do:** Use `Await` for steps in an order, and `Subscribe` for things that can happen at any time.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `listenable`, `Subscribe`, `cancelable` found in `/Verse.org/Verse`; `Await` found in `/Verse.org/Concurrency`
**Label:** official, not tested by us

### [DVC-008] Some events carry an optional agent
**Fact:** `TriggeredEvent` on `trigger_device` and the events of `timer_device` send `?agent`, because no player may be involved. `ItemGrantedEvent` on `item_granter_device` and `AgentEntersEvent` on `volume_device` send an `agent`.
**Do:** Open the optional value with `if (Agent := MaybeAgent?)`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `TriggeredEvent`, `trigger_device`, `timer_device`, `ItemGrantedEvent`, `item_granter_device`, `AgentEntersEvent`, `volume_device` found in `/Fortnite.com/Devices`; `agent` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [DVC-009] An agent is not always a player
**Fact:** Guards and NPCs are agents too. The cast `player[Agent]` succeeds only for a real player.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `player` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [DVC-010] Spawner events name who did it and to whom
**Fact:** Elimination and damage events of guard and NPC spawners send a `device_ai_interaction_result`. Both `Source` and `Target` in it are optional.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `device_ai_interaction_result`, `Source`, `Target` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-011] Many functions exist with and without an agent
**Fact:** `timer_device` has `Start` for one agent, `Start` without an agent and `StartForAll`. Which of them has an effect depends on whether the device keeps its state per player; `IsStatePerAgent[]` tells you.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `timer_device`, `Start`, `StartForAll`, `IsStatePerAgent` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-012] Players can join after OnBegin
**Fact:** `GetPlayspace` on a device gives the `fort_playspace`. `GetPlayers` lists the players of this moment, and `PlayerAddedEvent` and `PlayerRemovedEvent` report later changes.
**Do:** Handle the present players and subscribe for later ones with the same function.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `GetPlayspace` found in `/Fortnite.com/Devices`; `fort_playspace`, `GetPlayers`, `PlayerAddedEvent`, `PlayerRemovedEvent` found in `/Fortnite.com/Playspaces`
**Label:** official, not tested by us

## Tags

### [DVC-013] A tag is an empty class of your own
**Fact:** Subclass `tag` from `/Verse.org/Simulation/Tags`, build, and add the tag to objects in the editor.
Not compiled yet:
```verse
using { /Verse.org/Simulation/Tags }
night_light_tag := class(tag){}
```
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `tag` found in `/Verse.org/Simulation/Tags`
**Label:** official, not tested by us

### [DVC-014] FindCreativeObjectsWithTag takes the tag type
**Fact:** Pass the class itself, not an object of it. The versions with a tag object, `GetCreativeObjectsWithTag` and `GetCreativeObjectsWithTags` are deprecated.
Not compiled yet:
```verse
for:
    Object : FindCreativeObjectsWithTag(night_light_tag)
    Light := customizable_light_device[Object]
do:
    Light.TurnOff()
```
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `GetCreativeObjectsWithTag`, `GetCreativeObjectsWithTags` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-015] A tag search gives general objects that you must cast
**Fact:** The result is a list of `creative_object_interface`. Cast each one to the device or prop class you need; other objects with the same tag fail the cast.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `creative_object_interface` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-016] A tag search works from devices, NPC scripts and entities
**Fact:** `FindCreativeObjectsWithTag` can be called on `creative_device`, `creative_device_base`, `npc_behavior` and `entity`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `FindCreativeObjectsWithTag`, `creative_device`, `creative_device_base` found in `/Fortnite.com/Devices`; `npc_behavior` found in `/Fortnite.com/AI`; `entity` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [DVC-017] Tags can be changed while the game runs
**Fact:** Creative objects have the `has_tags` interface since 43.00. It gives `AddTag`, `RemoveTag[]`, `ContainsTag[]` and `ContainsAnyTag[]`; `GetTags` and `tag_view` are deprecated.
**Do:** Keep the `tag_key` that `AddTag` returns, because `RemoveTag` needs it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), Epic's Fortnite API files (44.10)
**API 44.10:** `has_tags`, `AddTag`, `RemoveTag`, `ContainsTag`, `ContainsAnyTag`, `tag_view`, `tag_key` found in `/Verse.org/Simulation/Tags`; `GetTags` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

## Props

### [DVC-018] SpawnProp returns the prop and a result
**Fact:** `SpawnProp` returns a pair: an optional `creative_prop` and a `spawn_prop_result` that says why it failed. The first part is empty on failure.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `SpawnProp`, `creative_prop`, `spawn_prop_result` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-019] Check a prop before using it later
**Fact:** A `creative_prop` can be gone while your code still holds it. `IsDisposed[]` succeeds when it no longer exists.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `creative_prop`, `IsDisposed` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-020] Props can be changed and pushed from Verse
**Fact:** `creative_prop` has `SetMesh`, `SetMaterial`, `Show`, `Hide` and `CanBeDamaged`. `SetDynamic` turns physics movement on, and `ApplyLinearImpulse` and `ApplyForce` push the prop.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `creative_prop`, `SetMesh`, `SetMaterial`, `Show`, `Hide`, `CanBeDamaged`, `SetDynamic`, `ApplyLinearImpulse` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-021] Teleporters accept props since 43.00
**Fact:** `teleporter_device` can teleport a `creative_prop`, and reports it with `TeleportPropEvent` and `EnterPropEvent`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), Epic's Fortnite API files (44.10)
**API 44.10:** `teleporter_device`, `creative_prop`, `TeleportPropEvent`, `EnterPropEvent` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

## Useful devices

### [DVC-022] Volumes tell who is inside
**Fact:** `volume_device` and `mutator_zone_device` have `GetAgentsInVolume` and `IsInVolume[]`. The volume also reports props with `PropEnterEvent`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `volume_device`, `mutator_zone_device`, `GetAgentsInVolume`, `IsInVolume`, `PropEnterEvent` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-023] An input trigger reports how long a button was held
**Fact:** `ReleasedEvent` on `input_trigger_device` sends the agent and the held seconds. `PressedEvent` sends the agent, and `IsHeld[]` tests the state.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `ReleasedEvent`, `input_trigger_device`, `PressedEvent`, `IsHeld` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-024] Time of day can be set from Verse
**Fact:** `day_sequence_device` can be driven from Verse since 43.10. The change lasts until the round ends. `skydome_device` is the old device and is deprecated.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10), Epic's Fortnite API files (44.10)
**API 44.10:** `day_sequence_device`, `skydome_device` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-025] Vehicles tell who is inside and how much fuel is left
**Fact:** `fort_vehicle` has `GetOccupants`, `GetFuelRemaining` and `SetFuelRemaining`. `GetPassengers` is deprecated.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `fort_vehicle`, `GetOccupants`, `GetFuelRemaining`, `SetFuelRemaining`, `GetPassengers` found in `/Fortnite.com/Vehicles`
**Label:** official, not tested by us

### [DVC-026] A sequence can tell its length
**Fact:** `GetSequenceLength` on `cinematic_sequence_device` gives the length since 43.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), Epic's Fortnite API files (44.10)
**API 44.10:** `GetSequenceLength`, `cinematic_sequence_device` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [DVC-027] Own UI goes into Epic's UI devices as a User Widget
**Fact:** HUD Message, Pop-Up Dialog, HUD Controller, Stat Creator, Skilled Interaction and Timer can show a widget you made. A Pop-Up Dialog needs the Modal Dialog Variant as the base.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-devices-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-028] Counting your own events takes one device
**Fact:** Place an `analytics_device` for the event and call `Submit` with the agent each time it happens.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `analytics_device`, `Submit` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

## Limits

### [DVC-029] Component code starts before devices do
**Fact:** Components start earlier than devices and run in edit mode too. A device looked up in `OnBeginSimulation` or `OnSimulate` of a component is not ready.
**Do:** In the component, take `GetFortRoundManager[]` and use `SubscribeRoundStarted`, then look for devices.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** `OnBeginSimulation`, `OnSimulate` found in `/Verse.org/SceneGraph`; `GetFortRoundManager`, `SubscribeRoundStarted` found in `/Fortnite.com/Game`
**Label:** official, not tested by us

### [DVC-030] A Save Point device does not save Scene Graph items
**Fact:** Custom items, such as weapons made from templates, are left out of a Save Point. Save them with Verse persistence.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-031] Only one Prop Mover works at a time
**Fact:** The Prop Mover activated last wins, and it can either turn or move, not both at once.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-10-fortnite-ecosystem-updates-and-release-notes (42.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-032] Physics is switched on in Island Settings (Beta)
**Fact:** UEFN Physics is set on the Island Settings device since 42.00, not in Project Settings.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-033] New triggers are silent and invisible by default
**Fact:** Newly placed Trigger devices have sound and effects off, and new Mutator Zones have their effect off.
**Do:** Switch them on when players need the signal.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-034] Values above the old limits are at your own risk
**Fact:** Since 42.20 the Player Movement device accepts numbers above its former maximum. Epic does not promise that such values work well.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [DVC-035] Property overrides that are not allowed block publishing
**Fact:** Since 41.00 a project with illegal property overrides on devices cannot be published.
**Do:** Change only what the Details panel offers.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us
