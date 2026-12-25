# Version history, 40.20 to 44.10
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Newest version first. Each entry says what changed for a developer; the topic notes say how to build with it today.
2. Something marked "Experimental then" may be released by now. The entry says so when a later note released it.
3. Moving an old project up? Read the "Do" lines from its version upward; those are the changes that ask for work.
4. Versions 41.40, 43.20, 43.30 and 43.40 never came out. After 41.30 came 42.00, and after 43.10 came 44.00.
5. The last heading holds what Epic has announced. Do not build on it yet.

## 44.10

### [HIST-001] Verse can run on the player's device
**Fact:** The `<predicts>` effect lets marked member functions run at once on the player's device, while the server runs the same function and decides. Rules that must be fair go in a `dictate:` block.
**Do:** Use it for doors, sounds and movement that must react at once. Keep rewards, damage and eliminations on the server.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-002] NPC behavior moved into Scene Graph
**Fact:** NPCs are now driven through `npc_actions_component`. The older drivers for movement, focus and leash are deprecated, among them `focus_interface` and `fort_leashable`.
**Do:** Write new NPC behavior on the component. Plan to move old behavior scripts.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** `npc_actions_component`, `focus_interface`, `fort_leashable` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [HIST-003] A timeline class for Verse (Experimental)
**Fact:** `/Verse.org/Timeline` has a `timeline` class with point and span elements. It has no clock of its own: your code calls `Update`. There is no visual editor for it yet.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** `timeline`, `Update` found in `/Verse.org/Timeline`
**Label:** official, not tested by us

### [HIST-004] Markerless body capture (Experimental)
**Fact:** MetaHuman Animator in UEFN can make body animation, with or without the face, from one camera. The result works on Fortnite and MetaHuman characters, and the data stays on your computer.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-005] Island uploads may be 4 GB
**Fact:** The upload limit went from 2 GB to 4 GB. The Project Size tool can now also report the upload size of the last staged data.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-006] A failed load of saved data stops the join
**Fact:** Before, saved Verse data that could not be read counted as loaded and was overwritten by the next save. Now the player's join fails, so the old record survives.
**Do:** Test an update with old saves before you publish, because a read error now keeps the player out.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-007] Force Mind Trick is gone
**Fact:** Epic removed this ability in 44.00 and said so only in the 44.10 note. It does not work in live games any more, and code that names it does not work.
**Do:** Remove item spawners and Verse references that use it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-008] Smaller changes in 44.10
**Fact:** Noto Sans is a new font for widgets. Searching an array stops at the first match and is faster. The network overlay shows whether predicted code is on or was switched off for performance.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 44.00

### [HIST-009] Custom player characters can be published
**Fact:** You can replace a player's outfit with your own character, set through Verse or a character prefab, and tune how it moves. The same for NPCs is Experimental. The rules for engagement payouts change for islands that do this.
**Do:** Read Epic's payout post before you choose a custom player character.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-010] Released from Experimental: cameras, camera modifiers, health and damage
**Fact:** Scene Graph cameras, Epic's camera modifiers, modifier stacks, and the health and damage pipeline can be used in published islands. The two Dampen modifiers and the far clipping property were taken out, and Field of View is a new Experimental modifier.
**Do:** Remove references to the parts that were taken out.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-011] Health pools are set from code only
**Fact:** Pools of `health_component` can no longer be set in the Details panel, and values saved there are lost. Use `GetHealthPools`, `AddHealthPool` and `RemoveHealthPool`. Contributors on `health_adjustment_context` are now called `Participants`.
**Do:** Move pool settings into code when you update an older project.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `health_component`, `GetHealthPools`, `AddHealthPool`, `RemoveHealthPool`, `health_adjustment_context`, `Participants` found in `/UnrealEngine.com/HealthPipeline`
**Label:** official, not tested by us

### [HIST-012] New spatial math module
**Fact:** `/Verse.org/SpatialMath` takes over from `/UnrealEngine.com/Temporary/SpatialMath`, and Epic's functions accept both. X, Y, Z become `Forward`, `Left`, `Up`, and the sign of `Left` is the reverse of the old Y.
**Do:** Start new files on the new module. Negate `Left` for positions and directions, not for scales.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `Forward`, `Left`, `Up` found in `/Verse.org/SpatialMath`
**Label:** official, not tested by us

### [HIST-013] The map can be controlled from Verse
**Fact:** `/Fortnite.com/UI/Map` adds map layers with a group, a view, an appearance and a priority. Layers do not mix: a player gets the enabled one with the highest priority. Layers are cleared at the end of a round.
**Do:** Add the layers again at the start of every round.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-014] Names UI and Map can clash
**Fact:** Scene Graph now has a module called UI. A project folder or module with that name becomes ambiguous (error 3588), and something of your own called Map can clash as well.
**Do:** Write the full path in front of your own UI module, or rename it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-015] Skeletal meshes as mesh components
**Fact:** Projects with Scene Graph can publish skeletal meshes on entities without the Experimental animation switch, but they then stand still in their base pose. New projects have the setting on. Once on, it cannot be switched off, and the asset name gets `_asset` at the end.
**Do:** In an old project, add `_asset` to the names in code after switching it on (error 3509 shows the places).
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-016] Moving a component to another entity is an error in the log
**Fact:** A component belongs to the entity it was made with. 43.00 and 43.10 warned about adding it to another one; 44.00 logs an error, and later versions will refuse it.
**Do:** Create a new component for the other entity.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-017] New in Experimental: input, navigation, NPC outfits
**Fact:** Scene Graph input sends player input to entities by priority. `FindPath` returns a walkable route but does not move anything. Neither can be published yet.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `FindPath` found in `/Verse.org/Navigation`
**Label:** official, not tested by us

### [HIST-018] Perception events carry handles
**Fact:** In the Experimental perception module, events now hold an `entity_handle` or `component_handle` instead of the object. `HalfAngle` of a sight detector may go up to pi, so a value above half of pi that was cut off before now widens the view.
**Do:** Get the entity from the handle inside a failure context, and check your sight angles.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `entity_handle`, `component_handle` found in `/Verse.org/SceneGraph`; `HalfAngle` found in `/Verse.org/Perception`
**Label:** official, not tested by us

### [HIST-019] first can fail, and other Verse language changes
**Fact:** A `first` with only a generator now counts as able to fail and gives error 3502 as a map key or as the value of a `set`. Bit shifts are new, and maps may be `@editable`.
**Do:** Store the result of `first` in a constant, then use it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-020] Verse debugger in an early state
**Fact:** VS Code can attach to a session, with breakpoints, steps, local variables and the call stack. It needs Use Verse VM switched on.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-021] AI tools in the editor
**Fact:** Unreal Canvas makes images, meshes and outfits from text or pictures. Unreal Assistant runs your own coding agent in a panel. Python reaches more of the editor, and scripts for agents now go through `execute_python`, which replaces the programmatic toolset.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-022] NPC conversations have a new language model
**Fact:** `gemma-4-26b-npc-v1` is the new model. The Gemini model it replaces stops on February 28, 2027.
**Do:** Test your prompts on the new model and update islands before that date.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-023] Shop and pass templates on Fab
**Fact:** Epic gives away a shop template and a pass template with the purchase and claim steps built in. They can be tried in test mode without spending V-Bucks.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-024] Some widgets need a repair
**Fact:** A view binding whose conversion function had a split struct pin stopped all bindings of that widget. A later 44.00 update fixed the cause, but widgets saved before it stay broken until repaired.
**Do:** Split the struct pin again in View Bindings, enter the values again, compile and save.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-025] Names for new entities follow Verse rules
**Fact:** New entities and prefabs need names made of letters, digits and underscores that do not start with a digit. Old names keep working for now.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-026] Lore words changed
**Fact:** Check-in Changes is now Commit, and Sync Latest is now Sync. Saving Verse files in VS Code also makes an automatic backup.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 43.10

### [HIST-027] Camera modifiers became small parts
**Fact:** The orbit, fixed angle and fixed point modifiers of 42.00 were removed. You build the same cameras from small ones that run in the order you add them, such as `fort_boom_arm_camera_modifier` and `fort_offset_camera_modifier`. Epic released these in 44.00.
**Do:** Rebuild any camera that used the removed three. Do not count on the Dampen modifiers, which 44.00 took out.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** `fort_boom_arm_camera_modifier`, `fort_offset_camera_modifier` found in `/Fortnite.com/SceneGraphCameras`
**Label:** official, not tested by us

### [HIST-028] Modifier stacks lost their positions
**Fact:** `AddModifier` takes no position any more. Modifiers run in the order they were added.
**Do:** Add them in the order you want.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** `AddModifier` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [HIST-029] Perception for entities (Experimental)
**Fact:** Entities can sense sight, sound and touch through pairs of emitters and detectors. Touch does not notice players or NPCs yet.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-030] Loot pools in Verse (Experimental)
**Fact:** Weighted pools pick rewards, can be nested, and can include Fortnite's own chest and ammo tables. Since 44.00 the lists inside are private; code uses `AddLootPool` and `AddOption`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** `AddLootPool`, `AddOption` found in `/UnrealEngine.com/LootPools`
**Label:** official, not tested by us

### [HIST-031] Move and Interact input released
**Fact:** The `Move` and `Interact` input actions and `InteractMapping` left Experimental. A two-finger rotate gesture arrived as Experimental.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** `Move`, `Interact`, `InteractMapping` found in `/Fortnite.com/Input/Character`
**Label:** official, not tested by us

### [HIST-032] Day and night from Verse
**Fact:** The Day Sequence device can be switched, faded and set from Verse, with about 55 options for time, sun, fog and sky. Values set from code hold until the round ends.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-033] Brands are changed in their own window
**Fact:** Adding or switching a brand moved from Project Settings to Project > Change Brand. The window finds content that the new brand does not allow.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-034] Epic may change your island's genre
**Fact:** Islands hidden for a wrong genre are visible again with a corrected one. From now on Epic may change the genre when another fits better, and Discover uses it.
**Do:** Read the genre descriptions in Creator Portal before you choose.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-035] Other changes in 43.10
**Fact:** Lore cleans unused data out of its storage. Agents can search and install from Fab. A HUD Controller option lets a player's own touch layout win over yours.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 43.00

### [HIST-036] Quests can be published
**Fact:** The Progression module left Experimental. You can define quests, objectives and rewards, for one player or a group, and they show in Fortnite's quest screens.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-037] Large worlds from graphs
**Fact:** Procedural Content Generation is in UEFN. Graphs place assets for you, and a library of ready content comes with it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-038] Health and damage pipeline (Experimental then)
**Fact:** Own health pools, damage types and resistances, for characters and entities. Released in 44.00. Lingering damage such as fire hits an entity only once, and several weapons do not hurt entities.
**Do:** Test every weapon you plan to use against entities.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-039] Interaction code runs when the hold begins
**Fact:** On an interactable with a hold time, `OnStarted` used to run at the end of the hold. It now runs at the start, and `StartedEvent` fires once per hold.
**Do:** Put code for a finished hold on `SucceededEvent`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `OnStarted`, `StartedEvent`, `SucceededEvent` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [HIST-040] Prefabs are real subclasses in Verse
**Fact:** A prefab made from a template class now appears in Verse as a subclass of it, so casts and access to its fields work. The entity classes from Epic, such as the weapon templates, are no longer final.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-041] Events can be subscribed to
**Fact:** Verse's own `event` type now has `Subscribe`. Code that added its own version of this gets name conflicts.
**Do:** Delete your own extension functions for it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-042] Six saved maps instead of four
**Fact:** A project module may now hold six `weak_map` variables. The page about saving still says four.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-043] Renaming assets is safer for Verse
**Fact:** With Reflect UE Redirectors into Verse Manifest switched on, a renamed or moved asset leaves an alias and your code still compiles, with a warning.
**Do:** Switch it on in Project Settings, and still update each reference when warned.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-044] Missing classes no longer lose objects
**Fact:** When a Verse class is missing, its objects stay as placeholders with their values, and saving is blocked. Tools > Data Recovery replaces or deletes them.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-045] Memory is measured at every cook
**Fact:** The memory check runs with each session launch or push and is shown as 300 MB instead of 100,000 units. The limit is the same. The thermometer in the session is gone.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-046] More places to measure
**Fact:** Verse Insights shows Verse functions in the server's timing and needs Use Verse VM. The tools also work with a connected phone. Creator Portal shows crashes, hitches and server load of the live island.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-047] Camera angles in radians and camera layers
**Fact:** Scene Graph cameras use radians, and `FieldOfViewDegrees` became `FieldOfView`. Modifiers go in `PreCameraModifiers`, `PostCameraModifiers` or `PresentationCameraModifiers`.
**Do:** Convert old camera values.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `FieldOfView`, `PreCameraModifiers`, `PostCameraModifiers`, `PresentationCameraModifiers` found in `/Verse.org/SceneGraph`; removed, not in 44.10: `FieldOfViewDegrees`
**Label:** official, not tested by us

### [HIST-048] Pinch to zoom released, with larger values
**Fact:** `PointerZoom` can be published. On touch devices its values are 50 times larger than before.
**Do:** Tune any code that scales or compares these values.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `PointerZoom` found in `/Verse.org/Input/UI`
**Label:** official, not tested by us

### [HIST-049] New in the Verse library
**Fact:** `clock`, `timer` and `playable` were added, with `SecondsSinceEpochClock` as a shared clock. Arrays got `Last[]`, and `tag_view` is deprecated. A final field may be used in the starting value of a later field.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `clock`, `timer`, `playable`, `SecondsSinceEpochClock` found in `/Verse.org/Verse`; `tag_view` found in `/Verse.org/Simulation/Tags`
**Label:** official, not tested by us

### [HIST-050] Material classes can inherit from each other
**Fact:** Material instances with a common base share a class, which saves memory. A qualified name or two functions with the same name can then stop compiling.
**Do:** Remove the qualifier or name the class that now holds the member.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-051] Import and world building
**Fact:** USD files can be imported, but not exported. Cloth and outfit assets can be made in UEFN. Gaussian splats are Experimental.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-052] MCP settings moved to the editor
**Fact:** The MCP server is set up in Editor Settings for all projects, with Start and Stop buttons. Agents can run Python, and there are new toolsets for profiling, cinematics, sound and procedural worlds.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 42.40

### [HIST-053] Abilities can be published
**Fact:** The ability system and the Fortnite template abilities left Experimental. They work with entities instead of agents, and the wedge query's `Angle` is in radians.
**Do:** Update ability code written before 42.40.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** `Angle` found in `/Fortnite.com/Abilities`
**Label:** official, not tested by us

### [HIST-054] Text chat channels in Verse
**Fact:** `/Verse.org/Chat` has `text_channel`: groups of up to 100 players, with control over who may write and how a line looks. Parental controls and player settings still apply.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** `text_channel` found in `/Verse.org/Chat`
**Label:** official, not tested by us

### [HIST-055] New pictures are required to publish
**Fact:** From October 22, 2026, portrait thumbnails, a landscape thumbnail and a logo are needed to publish or update. A gameplay video is a new option, not in that list.
**Do:** Plan this art before the first release.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-056] Age rating inside Creator Portal
**Fact:** The rating questionnaire is now a step of publishing in the portal. Repeat it when an update changes your answers.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-057] Source assets on Fab
**Fact:** Developers can license complete, editable UEFN systems on Fab and open them directly in the editor.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-058] Test on the new Verse machine
**Fact:** A switch in the Session menu runs a session on Verse VM. In 42.40, Verse Reload did not work there and Live Edit only in part.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-059] Icon only changes for touch buttons
**Fact:** The touch override widget has Apply Canvas Transform. Left off, only the icon changes and the player's own button layout stays.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 42.30

### [HIST-060] Items that are not weapons
**Fact:** `held_item_template` is an entity prefab for things players carry, such as a lantern or a tool.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** `held_item_template` found in `/Fortnite.com/Armory`
**Label:** official, not tested by us

### [HIST-061] Ability templates without code
**Fact:** You no longer make your own ability context, so an ability template needs no Verse. `fort_template_ability` is no longer a generic class, and targeting takes a list of affiliations with Neutral instead of Any.
**Do:** Change old code to `class(fort_template_ability)`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** `fort_template_ability` found in `/Fortnite.com/Abilities`
**Label:** official, not tested by us

### [HIST-062] Scene events are not delivered on the client
**Fact:** `OnReceive` calls on the client are ignored and logged.
**Do:** Do not build on client delivery of scene events.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** `OnReceive` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [HIST-063] Skeletal animation in Verse will be replaced
**Fact:** The Experimental version from 41.00 stays Experimental and gets no real fixes, because Epic is writing a new one.
**Do:** Do not start new work on `PlaySkeletalAnimation`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** `PlaySkeletalAnimation` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [HIST-064] Early warnings about content rules
**Fact:** Content Pre-Checks mark assets that may break the rules while you build. They block nothing; the review at publishing still decides.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-065] Verse paths shown across the editor
**Fact:** In new projects, the Content Browser, dialogs and errors show Verse paths instead of Unreal paths. Existing projects keep what they had.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-066] Compare with top islands
**Fact:** Creator Portal shows how click rate, bounce rate, session length and returning players compare with top islands of the genre.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-067] Rocket Racing islands closed
**Fact:** Islands made with the Rocket Racing template are offline and cannot be updated. The racing devices remain for normal islands.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-068] A conversations template
**Fact:** Epic added a sample project with AI characters that bargain with the player and return structured answers to Verse.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 42.20

### [HIST-069] Selling moved to a new module
**Fact:** The selling functions moved from `/Fortnite.com/Marketplace` to `/UnrealEngine.com/Marketplace`. The old path still works and gives warnings.
**Do:** Import the new path.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-070] Voice channels in Verse
**Fact:** The channel module lets you group players for voice chat and notice when someone starts or stops speaking. The matching text channels are described in the 42.40 note.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-071] Test widgets without a session
**Fact:** Widget Preview plays animations and reacts to clicks inside the editor.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-072] Child entities reach a player when relevant
**Fact:** Children of a prefab spawned in the game are added on a player's device only when they matter to that player. Before, all were added at once.
**Do:** Do not assume that every child exists on the client.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-073] Unarmed fighting
**Fact:** Punch and shove work in first and third person, without your own workaround.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-074] Higher limits on the Player Movement device
**Fact:** Sprint speed goes up to 11,000, the tactical sprint multiplier to 20 and acceleration to 10,000. Epic calls values above the old limits your own risk.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 42.10

### [HIST-075] Verse can see a player's party
**Fact:** `GetLocalParty` gives the party members in the session and tells you when someone joins or leaves.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-10-fortnite-ecosystem-updates-and-release-notes (42.10)
**API 44.10:** `GetLocalParty` found in `/UnrealEngine.com/Social`
**Label:** official, not tested by us

### [HIST-076] Types in concrete_subtype must be concrete
**Fact:** The editor now checks that every type in an `@editable` field of type `concrete_subtype` is concrete. Published islands keep running.
**Do:** Mark those types `<concrete>` before you publish again.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-10-fortnite-ecosystem-updates-and-release-notes (42.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-077] Moved assets always leave a redirector
**Fact:** Assets that Verse uses, and all assets that are not private, get a redirector when moved or renamed.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-10-fortnite-ecosystem-updates-and-release-notes (42.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-078] Camera transitions (Experimental then)
**Fact:** Blend and cut transitions between Scene Graph cameras started to work. Cameras were released in 44.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-10-fortnite-ecosystem-updates-and-release-notes (42.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-079] Preview for real phones
**Fact:** Mobile Preview offers a list of iOS and Android devices with their corners, camera cutouts and safe areas.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-10-fortnite-ecosystem-updates-and-release-notes (42.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-080] Limits of the Prop Mover are written down
**Fact:** A Prop Mover stops the one before it, so the last one started wins. It either moves or turns the prop.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-10-fortnite-ecosystem-updates-and-release-notes (42.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 42.00

### [HIST-081] AI agents can work in the editor
**Fact:** UEFN has an MCP server inside. Agents such as Claude Code, Codex or Cursor can write Verse, place devices, make entities and widgets, and run play sessions.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-082] Tap and drag released
**Fact:** The virtual pointer and the functions that turn a screen point into a world point can be published. Pinch followed in 43.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-083] Ability system (Experimental then)
**Fact:** Reusable abilities, by template on a timeline or fully in Verse. Released in 42.40.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-084] Timing Insights
**Fact:** Shows what each frame spends its time on in a live session. It measures time, not memory.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-085] Stricter mesh checks
**Fact:** Complex meshes need more than one level of detail, and a Minimum LOD for low and medium quality. Imported meshes get the value 2 for both.
**Do:** Use the automatic fix that the editor offers.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-086] GetOccupants is the right call for vehicles
**Fact:** `GetPassengers` was deprecated again after 41.00 had introduced it. The API files say the same.
**Do:** Call `GetOccupants`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** `GetPassengers`, `GetOccupants` found in `/Fortnite.com/Vehicles`
**Label:** official, not tested by us

### [HIST-087] Tags may be subclassed across modules
**Fact:** A concrete class may now inherit from an abstract one in another module, so `my_tag := class<concrete>(tag)` works and can be `@editable`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** `tag` found in `/Verse.org/Simulation/Tags`
**Label:** official, not tested by us

### [HIST-088] Scoped interfaces got stricter
**Fact:** Internal members of an interface with scoped access are no longer visible in the module it is scoped to.
**Do:** Make those members public or protected.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 41.30

### [HIST-089] AI conversations can be published
**Fact:** Characters driven by a language model left Experimental. Some Fortnite characters have a fixed voice and personality.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-30-fortnite-ecosystem-updates-and-release-notes (41.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-090] Tappable HUD widgets and own touch layouts are ready
**Fact:** The 41.00 note had called both Experimental by mistake. Both can be published, and more actions such as vehicle controls can be placed.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-30-fortnite-ecosystem-updates-and-release-notes (41.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-091] Pinch to zoom (Experimental then)
**Fact:** `PointerZoom` reads pinch, mouse wheel and right stick through one subscription. Released in 43.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-30-fortnite-ecosystem-updates-and-release-notes (41.30)
**API 44.10:** `PointerZoom` found in `/Verse.org/Input/UI`
**Label:** official, not tested by us

### [HIST-092] Ask for all input devices of a player
**Fact:** The input device query now returns every device the player has, not only the one in use.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-30-fortnite-ecosystem-updates-and-release-notes (41.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-093] More warnings about hidden properties
**Fact:** The check for "Illegal property override" now also covers actors and their components. Epic says these warnings will become errors.
**Do:** Clear them when they appear.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-30-fortnite-ecosystem-updates-and-release-notes (41.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 41.20

### [HIST-094] Widgets in the world
**Fact:** A User Widget can be dragged into the level or a prefab. It becomes an entity, with the widget's name plus `_entity`, and keeps its fields and animations.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite (41.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-095] TouchActionWrapper is retired
**Fact:** The Custom Button widget does its job on all devices.
**Do:** Replace it in old widgets.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite (41.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-096] Sidekicks and creature islands
**Fact:** Control Rigs for three Sidekick body types arrived. From July 23, 2026, islands with Sidekicks can be published.
**Do:** Choose the Creatures tag for such an island.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite (41.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 41.10

### [HIST-097] Camera components (Experimental then)
**Fact:** Perspective, orthographic and physical cameras, and a director that switches them, came as entity components. Released in 44.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-098] Who controls which character
**Fact:** `possessable_component` tells which player controls an entity and reports changes. Epic places it; you can only read it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** `possessable_component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [HIST-099] Quests (Experimental then)
**Fact:** The first version of quests in Verse, shown in Fortnite's own quest screens. Released in 43.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-100] HUD buttons work on every device
**Fact:** A Custom Button or a Verse button in the HUD reacts to a tap and to its input action, also outside UI mode.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-101] Characters ride on moving meshes
**Fact:** Characters stay on a moving mesh component, such as a platform, and can walk on it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-102] Version control is called Lore
**Fact:** Unreal Revision Control got the name Lore. Projects and history stayed the same. The separate Lore desktop app did not work with UEFN projects at that time.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-103] Falling has more options
**Fact:** The Player Movement device got settings for fall damage, a cap that never kills, and the final part of a skydive.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 41.00

### [HIST-104] Weapon templates
**Fact:** Pistol, submachine gun, assault rifle and shotgun exist as entity prefabs. You change looks, sound, damage, rate of fire, spread and recoil.
**Do:** Save such items with Verse persistence. The Save Point device cannot save them.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-105] Hidden property warnings became errors
**Fact:** A new or updated island with "Illegal property override" errors cannot be published. Versions already live stay up.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-106] Pushing changes got faster
**Fact:** Push Changes cooks only what changed. An Edit List shows what is live and what still needs a push.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-107] Publishing Report
**Fact:** A panel in the editor checks the project against the requirements before you publish.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-108] First mobile tools
**Fact:** Tap and drag, own touch layouts, tappable widgets and a query for the player's input device. All of these have been released since.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-109] Memory Snapshot
**Fact:** Monitor Performance in the launch menu warns when memory is high, and Memory Snapshot shows what the assets cost. A mesh with more than 30,000 vertices at its highest detail gets a warning.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-110] Vehicles in Verse
**Fact:** Code can seat an agent in a vehicle or take them out, and list seats and drivers. For the riders use `GetOccupants`; see 42.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** `GetOccupants` found in `/Fortnite.com/Vehicles`
**Label:** official, not tested by us

### [HIST-111] Physics moved to Island Settings
**Fact:** The switch left Project Settings and sits under World in Island Settings. Physics is still Beta.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-112] One wrong import path closed
**Fact:** `/UnrealEngine.com/SceneGraph` had compiled by mistake and no longer does.
**Do:** Import `/Verse.org/SceneGraph`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-113] Sidekicks as NPCs
**Fact:** Sidekicks can be placed, scripted and animated, and a player can bring their own. Only some weapons hurt them.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-114] Skeletal animation on entities (Experimental)
**Fact:** The first functions to play skeletal animation from Verse. Epic will replace them; see 42.30.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 40.40

### [HIST-115] Player input released
**Fact:** The Verse input functions left Experimental: you choose which inputs are active for a player and react to them.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-40-fortnite-ecosystem-updates-and-release-notes (40.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-116] Live Edit while the game runs
**Fact:** Some changes made in UEFN show at once in a running game. Changes made in the game while it runs are not kept.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-40-fortnite-ecosystem-updates-and-release-notes (40.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-117] Better debug commands
**Fact:** A free camera, typed numbers, and clearer error messages that also go to the Output Log.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-40-fortnite-ecosystem-updates-and-release-notes (40.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-118] Landscape material switches
**Fact:** Epic's biome landscape material got switches for glow and extra controls per layer, after a rendering error on Xbox.
**Do:** Keep such a material below 2,000 instructions.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-40-fortnite-ecosystem-updates-and-release-notes (40.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 40.30

### [HIST-119] A Back action for menus
**Fact:** One input action for closing menus, on Escape and on the controller's Back button.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-30-fortnite-ecosystem-updates-and-release-notes (40.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-120] Wider limits on many devices
**Fact:** Timers, storms, triggers, buttons, item granters and others accept larger or negative values.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-30-fortnite-ecosystem-updates-and-release-notes (40.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-121] Experience points in stages
**Fact:** Islands move step by step from playtime points to accolade points, instead of waiting for a full calibration.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-30-fortnite-ecosystem-updates-and-release-notes (40.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-122] Test on your phone
**Fact:** The Unreal Engine Remote app streams a preview session to iOS and Android with real touch.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-30-fortnite-ecosystem-updates-and-release-notes (40.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-123] Custom items use the normal HUD
**Fact:** With Custom Items and Inventory on, the usual Fortnite HUD is used and HUD devices work.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-30-fortnite-ecosystem-updates-and-release-notes (40.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

## 40.20

### [HIST-124] Custom items and inventory can be published
**Fact:** The feature went to Beta. Item classes are in `/Fortnite.com/Items` and `/Fortnite.com/Weapons`, with product, version and rarity in their names. Several item settings in Island Settings did not work well with it yet.
**Do:** Test pickup, durability and drop settings when you use it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-125] Widget events carry a value
**Fact:** An event of a Verse field can send one float, int or logic to your code. It arrives in Verse as a tuple.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-126] Quieter defaults
**Fact:** New Trigger devices have sound and effects off, and new Mutator Zones have effects off. A new Accolade device rewards only the player who set it off. Placed devices did not change.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [HIST-127] AI conversations (Experimental then)
**Fact:** The first version of characters driven by a language model. Released in 41.30.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Planned by Epic, not in Fortnite yet

### [HIST-128] Planned for 44.20: players climb onto entities
**Fact:** Entities will allow mantling by default, on existing islands too. `fort_mantleable_component` will switch it off for one entity.
**Do:** Check your invisible walls and high ledges when 44.20 comes.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** NOT FOUND: `fort_mantleable_component`
**Label:** official, planned by Epic, not out yet

### [HIST-129] Planned for 44.30: signatures with generic types are checked
**Fact:** A public function that shows a generic type made from a less accessible one will be an error. Projects uploaded earlier are not checked until their next upload.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md, https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** not an API name
**Label:** official, planned by Epic, not out yet

### [HIST-130] Planned for 45.00: the old spatial math is deprecated
**Fact:** The old module will still compile, with a warning at each use. Saved `vector3` fields can then change to the new type, and the data converts by itself.
**Do:** Do not change saved fields before 45.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `vector3` found in `/UnrealEngine.com/Temporary/SpatialMath`
**Label:** official, planned by Epic, not out yet

### [HIST-131] Planned for 45.00: casts and type parameters get stricter
**Fact:** Any class that is not generic can be cast to, without `<castable>`. A plain `subtype` value will no longer do where a castable or concrete one is required, and abstract classes or missing defaults become errors there.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md, https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md
**API 44.10:** not an API name
**Label:** official, planned by Epic, not out yet

### [HIST-132] Planned for 45.00: saved classes may inherit
**Fact:** A persistable class will no longer have to be final and may extend another persistable class.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, planned by Epic, not out yet

### [HIST-133] Planned for 45.00: characters and numbers convert
**Fact:** `ToCodeUnit`, `ToCodePoint`, `ToChar`, `ToChar32`, `ToAsciiChar32` and `ToChars` arrive.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** NOT FOUND: `ToCodeUnit`, `ToCodePoint`, `ToChar`, `ToChar32`, `ToAsciiChar32`, `ToChars`
**Label:** official, planned by Epic, not out yet

### [HIST-134] Planned for 45.00: a type cannot be defined inside an alias
**Fact:** Writing `a := b := class{}` will be a compile error.
**Do:** Define the type on its own line, then the alias.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md
**API 44.10:** not an API name
**Label:** official, planned by Epic, not out yet

### [HIST-135] Planned without a date
**Fact:** Moving a component to another entity will fail. Entity names that break Verse rules will be migrated. Navigation is to get entity movement, shortcuts and other body sizes, and perception a layer for memory.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** not an API name
**Label:** official, planned by Epic, not out yet

### [HIST-136] Roadmap for early 2027
**Fact:** Epic moved these from the end of 2026 to the first quarter of 2027: vehicle template, matchmaking by rating, redirectors, late join, single body simulation and developer analytics. Epic says roadmap items can change.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, planned by Epic, not out yet

### [HIST-137] A new skeletal animation module
**Fact:** Epic is writing a replacement for the Experimental one. No version is named.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, planned by Epic, not out yet
