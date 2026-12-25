# Animation, Sequencer, effects and materials
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Decide first what moves: a prop (prop animation), a character (character animation), a scene (Sequencer) or a UI element (see `UI.md`).
2. Import FBX meshes and animations into one folder per character.
3. Check every animation in a session. Many do not play in the editor.
4. Use the Animated Mesh device for a simple loop, and a Cinematic Sequence device for timed scenes.
5. Use Custom NPCs with an Animation Preset for walking characters.
6. Avoid skeletal animation in Scene Graph for a release: it is experimental and will be replaced.
7. Avoid many Cinematic Sequence devices: each one costs memory and time to load.

## Skeletal meshes and imports

### [ANIM-001] You must bring your own skeletal meshes and animations
**Fact:** UEFN has none ready to use, according to Epic's page. Import them as FBX; a skeletal mesh import also brings its skeleton and animations.
**Do:** Make a Characters folder with one subfolder per character before you import.
**Source:** https://dev.epicgames.com/documentation/fortnite/import-and-play-mesh-animations-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-002] USD and glTF files can be imported too
**Fact:** USD files (.usd, .usda, .usdc, .usdz) go through the same import window as FBX and give meshes, materials, textures and skeletal animations. Audio, cloth, grooms, MaterialX and some other USD contents are not imported, and there is no USD export.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/fortnite/import-and-play-mesh-animations-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-003] A static mesh can become a skeletal mesh
**Fact:** Right-click the static mesh and choose Convert to Skeletal Mesh. You choose where the root bone goes, then add bones and bind the skin in the Skeletal Mesh Editor.
**Do:** Put the root bone at the center of mass. For a two-legged character that is between the feet.
**Source:** https://dev.epicgames.com/documentation/fortnite/convert-a-static-mesh-into-a-skeletal-mesh-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-004] Check skin weights after binding
**Fact:** Bind Skin shows which parts of the mesh each bone moves. Edit Weight has a brush that adds or removes influence.
**Source:** https://dev.epicgames.com/documentation/fortnite/convert-a-static-mesh-into-a-skeletal-mesh-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-005] Outfits for the player can be published
**Fact:** Since 44.00 Verse can give the player an outfit of your own. Its skeletal mesh must be skinned to the Fortnite skeleton. The same for NPCs from the new guard template is still experimental.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-006] Skeletal meshes can be parts of entities without animation
**Fact:** With the setting Use Skeletal Meshes as Mesh Components, a skeletal mesh becomes a `mesh_component` class and can be published. It shows its reference pose and does not move. The setting cannot be switched off again.
**Do:** In Verse add _asset to the name where you mean the asset itself.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `mesh_component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ANIM-007] Cloth can be made inside UEFN
**Fact:** Chaos outfit and cloth assets can be created and edited in UEFN with the Dataflow editor, also for MetaHuman characters.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Playing animations

### [ANIM-008] An animation dragged into the level loops forever
**Fact:** Drop an Animation Sequence into the viewport and it plays in a loop unless its Details say otherwise. It does not play in the editor, only in a session.
**Source:** https://dev.epicgames.com/documentation/fortnite/import-and-play-mesh-animations-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-009] The Animated Mesh device needs a mesh and an animation
**Fact:** Set Skeletal Mesh and Animation in the User Options. Loop is on and Play Rate is 1.0 by default. The memory it takes depends on the animations it refers to.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-animated-mesh-device-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-010] Verse can play, pause and reverse the Animated Mesh device
**Fact:** `animated_mesh_device` has `Play`, `Pause` and `PlayReverse`. It has no functions to change the mesh, the animation or the speed.
**Do:** Place one device per animation when you need to switch.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/fortnite/using-animated-mesh-device-in-unreal-editor-for-fortnite
**API 44.10:** `animated_mesh_device`, `Play`, `Pause`, `PlayReverse` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [ANIM-011] Characters play animations through a controller
**Fact:** `GetPlayAnimationController[]` on a `fort_character` gives a `play_animation_controller`. `Play` starts an animation and returns a `play_animation_instance`; `PlayAndAwait` waits until it is over and returns the result.
Not compiled yet:
```verse
PlayWave(Player:player, Wave:animation_sequence)<suspends>:void =
    if:
        Character := Player.GetFortCharacter[]
        Controller := Character.GetPlayAnimationController[]
    then:
        Controller.PlayAndAwait(Wave, ?PlayRate := 1.0, ?BlendInTime := 0.2)
```
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `GetPlayAnimationController`, `play_animation_controller`, `Play`, `play_animation_instance`, `PlayAndAwait` found in `/Fortnite.com/Animation/PlayAnimation`; `fort_character` found in `/Fortnite.com/Characters`
**Label:** official, not tested by us

### [ANIM-012] A playing animation reports its end
**Fact:** `play_animation_instance` has `CompletedEvent`, `InterruptedEvent`, `BlendedInEvent` and `BlendingOutEvent`, plus `Stop` and `IsPlaying[]`. An interrupted animation does not count as completed, so handle both.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `play_animation_instance`, `CompletedEvent`, `InterruptedEvent`, `BlendedInEvent`, `BlendingOutEvent`, `Stop`, `IsPlaying` found in `/Fortnite.com/Animation/PlayAnimation`
**Label:** official, not tested by us

### [ANIM-013] The call takes speed, repeats, start point and blending
**Fact:** `Play` and `PlayAndAwait` accept `PlayRate`, `PlayCount`, `StartPositionSeconds`, `BlendInTime`, `BlendOutTime` and a `play_animation_layer`. All are optional.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `Play`, `PlayAndAwait`, `PlayRate`, `PlayCount`, `StartPositionSeconds`, `BlendInTime`, `BlendOutTime`, `play_animation_layer` found in `/Fortnite.com/Animation/PlayAnimation`
**Label:** official, not tested by us

### [ANIM-014] Props are animated with keyframes
**Fact:** `GetAnimationController[]` on a `creative_prop` gives an `animation_controller`. Give it an array of `keyframe_delta` with `SetAnimation`, then call `Play`. Each keyframe is a change from the one before and has its own `Time`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `GetAnimationController`, `animation_controller`, `keyframe_delta`, `SetAnimation`, `Play`, `Time` found in `/Fortnite.com/Devices/CreativeAnimation`; `creative_prop` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [ANIM-015] Prop keyframes can take one whole transform
**Fact:** Since 44.00 `keyframe_delta` has the field `DeltaTransform`. The separate fields `DeltaLocation`, `DeltaRotation` and `DeltaScale` are still there.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), Epic's Fortnite API files (44.10)
**API 44.10:** `keyframe_delta`, `DeltaTransform`, `DeltaLocation`, `DeltaRotation`, `DeltaScale` found in `/Fortnite.com/Devices/CreativeAnimation`
**Label:** official, not tested by us

### [ANIM-016] Five ready curves shape prop movement
**Fact:** `Linear`, `Ease`, `EaseIn`, `EaseOut` and `EaseInOut` are ready `cubic_bezier_parameters` values. Put one into `Interpolation` of a keyframe.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `Linear`, `Ease`, `EaseIn`, `EaseOut`, `EaseInOut` found in `/Fortnite.com/Devices/CreativeAnimation/InterpolationTypes`; `cubic_bezier_parameters`, `Interpolation` found in `/Fortnite.com/Devices/CreativeAnimation`
**Label:** official, not tested by us

### [ANIM-017] Wait for prop movement by event
**Fact:** `animation_controller` has `MovementCompleteEvent`, `KeyframeReachedEvent` and `StateChangedEvent`, and `AwaitNextKeyframe` waits for the next keyframe.
**Do:** Do not guess the length with a sleep.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `animation_controller`, `MovementCompleteEvent`, `KeyframeReachedEvent`, `StateChangedEvent`, `AwaitNextKeyframe` found in `/Fortnite.com/Devices/CreativeAnimation`
**Label:** official, not tested by us

## Characters that walk

### [ANIM-018] Animation Presets move custom NPCs
**Fact:** A preset is a ready set of movement behavior. It works only for NPCs that come from an NPC Spawner device, and normally for the Custom character type.
**Do:** In the NPC Character Definition set Character Look to Custom Character and Character Movement to Animation Preset.
**Source:** https://dev.epicgames.com/documentation/fortnite/animation-presets-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-019] Basic Locomotion needs only an idle animation
**Fact:** This preset takes idle plus moving forward, backward, left and right, each with a play rate. Only idle is required, which is enough for a character that stands still.
**Source:** https://dev.epicgames.com/documentation/fortnite/animation-presets-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-020] Biped Locomotion separates walking and running
**Fact:** This preset is for two-legged characters. Walking and running have animations of their own, and walking also has a start and a stop. It takes more animations than the Basic preset.
**Source:** https://dev.epicgames.com/documentation/fortnite/animation-presets-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-021] The character blueprint must have a skeletal mesh component
**Fact:** Make an Actor blueprint, add a Skeletal Mesh component and choose your mesh. Without that component the preset has nothing to move.
**Source:** https://dev.epicgames.com/documentation/fortnite/animation-presets-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-022] Sync markers make steps blend well
**Fact:** Set a marker in the animation at each moment a foot touches the ground. The blend between walk and run then lines up the steps.
**Source:** https://dev.epicgames.com/documentation/fortnite/animation-presets-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-023] Animations move to another character by retargeting
**Fact:** An animation belongs to one skeleton. An IK Rig describes the limbs of each character, and an IK Retargeter translates from the source rig to the target rig.
**Do:** Start both characters in the same pose and at about the same size.
**Source:** https://dev.epicgames.com/documentation/fortnite/transfer-character-animations-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-024] The practice mannequin is only in the Animation Starter template
**Fact:** Epic's retargeting page uses the mesh FN_Mannequin, which exists only in that feature example. Start from the template to follow the page.
**Source:** https://dev.epicgames.com/documentation/fortnite/transfer-character-animations-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-025] Export the retargeted animation before you use it
**Fact:** The retargeter only shows a preview until you choose Export Selected Animations. The exported file works in the Animated Mesh device and in Sequencer.
**Source:** https://dev.epicgames.com/documentation/fortnite/transfer-character-animations-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-026] Body capture from one camera is experimental
**Fact:** Markerless Motion Capture (44.10) makes body animation, or face and body together, from video of one person with one camera. All data is worked out on your own machine. The result fits Fortnite and MetaHuman characters.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Sequencer and scenes

### [ANIM-027] A Level Sequence does nothing by itself
**Fact:** Sequencer is the editor and a Level Sequence is the asset. In a game, a Cinematic Sequence device plays that asset.
**Source:** https://dev.epicgames.com/documentation/fortnite/sequencer-and-control-rig-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/using-cinematic-sequence-device-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-028] Auto Key records your changes
**Fact:** With Auto Key on, every change of a property or position at the playhead becomes a keyframe. Without it you set a key with Enter or with the small plus sign.
**Source:** https://dev.epicgames.com/documentation/fortnite/sequencer-and-control-rig-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-029] Overlapping clips blend by themselves
**Fact:** Let the start of the next animation overlap the end of the one before in the track. Sequencer then blends the two.
**Source:** https://dev.epicgames.com/documentation/fortnite/sequencer-and-control-rig-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-030] One camera cut track holds all cameras
**Fact:** Create Camera adds a Camera Cuts track and a camera actor. To change camera, split the section at the playhead and choose another camera for the new part.
**Source:** https://dev.epicgames.com/documentation/fortnite/sequencer-and-control-rig-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-031] FK Control Rig changes an animation inside Sequencer
**Fact:** Add an FK Control Rig track and set it to Additive to adjust an animation that is already there. It suits skeletons with few bones best.
**Source:** https://dev.epicgames.com/documentation/fortnite/sequencer-and-control-rig-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-032] The Cinematic Sequence device is heavy
**Fact:** Epic warns about its use of memory and computing, and loading one can take a few seconds. The cost follows the assets in the sequence.
**Do:** Keep copies few and playtest each sequence.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-cinematic-sequence-device-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-033] Choose who sees a sequence
**Fact:** Visibility can be Everyone, Instigator Only or Instigator's Team. When you limit it, start the sequence with the version of `Play` that takes an agent.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-cinematic-sequence-device-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `Play` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [ANIM-034] Distant objects can miss a sequence
**Fact:** The option Level Sequence Actor Always Relevant is on by default. If you switch it off, players get the sequence only when they are near.
**Do:** Leave it on when far-away objects should move for everyone.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-cinematic-sequence-device-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-035] The end state is a choice
**Fact:** Finish Completion State Override decides whether moved objects keep their last state or go back. The default is None, which Epic's page does not explain.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-cinematic-sequence-device-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-036] Verse can steer a sequence in detail
**Fact:** `cinematic_sequence_device` has `Play`, `PlayReverse`, `Pause`, `Stop`, `GoToEndAndStop`, `SetPlayRate` and `SetPlaybackTime`. `StoppedEvent` tells when it stops, and `GetSequenceLength` (since 43.00) gives the length.
Not compiled yet:
```verse
PlayIntro(Intro:cinematic_sequence_device)<suspends>:void =
    Intro.SetPlaybackTime(0.0)
    Intro.Play()
    Intro.StoppedEvent.Await()
```
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `cinematic_sequence_device`, `Play`, `PlayReverse`, `Pause`, `Stop`, `GoToEndAndStop`, `SetPlayRate`, `SetPlaybackTime` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [ANIM-037] A sequence can fire device functions at exact times
**Fact:** A Gameplay Events track calls a function of a device at a keyframe. It works only with Epic's devices, not with devices you write in Verse.
**Do:** Use it for rhythm and timed scenes instead of chains of triggers.
**Source:** https://dev.epicgames.com/documentation/fortnite/gameplay-events-in-sequencer-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-038] A sequence can load and show data layers
**Fact:** A Data Layer track can load, show and unload a data layer at runtime. Set the state before the start to Loaded with some preroll frames, so the change is smooth.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-039] Subtitles belong in Sequencer sections
**Fact:** Since 44.00 Sequencer has Subtitle Sections, which start and stop with their section.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-040] Take Recorder works except for two functions
**Fact:** It can be used in UEFN with MetaHumans. Spawnables and Play in Editor do not work.
**Source:** https://dev.epicgames.com/documentation/fortnite/animation-and-cinematics-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-041] Agents can build sequences
**Fact:** The editor's MCP server has tools for cameras, character animation and sequence editing since 43.00, and for the IK Retargeter.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Effects

### [ANIM-042] Custom effects are Niagara systems
**Fact:** UEFN uses Niagara. Your own systems can take the place of the effects that come with Epic's devices.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/effects-and-particle-systems-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-043] Epic's ready effects are locked
**Fact:** The effects in the VFX folder can be placed but not opened or changed.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/effects-and-particle-systems-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-044] Unreal tutorials for Niagara do not match fully
**Fact:** Not every node and emitter setting of Unreal Engine exists in UEFN. Epic's page lists the gaps for each tutorial, for example no Actor Component Interface.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/effects-and-particle-systems-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-045] The VFX Spawner device switches effects on and off
**Fact:** `vfx_spawner_device` has `Enable`, `Disable` and `Restart`, with `EffectEnabledEvent` and `EffectDisabledEvent`. It has no version for one player.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `vfx_spawner_device`, `Enable`, `Disable`, `Restart`, `EffectEnabledEvent`, `EffectDisabledEvent` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [ANIM-046] The VFX Creator device has calls for one agent and for all
**Fact:** `vfx_creator_device` has `Begin`, `End` and `Toggle` that can take an agent, and `BeginForAll`, `EndForAll` and `ToggleForAll`. `SpawnAt` also takes an agent.
**Do:** Test who sees the effect; the API files do not say.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `vfx_creator_device`, `Begin`, `End`, `Toggle`, `BeginForAll`, `EndForAll`, `ToggleForAll`, `SpawnAt` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [ANIM-047] Effects on entities use the particle component (Beta)
**Fact:** `particle_system_component` puts an effect on an entity. Since 43.00 enabling it no longer starts it when `AutoPlay` is off.
**Do:** Call `Play` yourself in that case.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), Epic's Fortnite API files (44.10)
**API 44.10:** `particle_system_component`, `AutoPlay`, `Play` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ANIM-048] Effects can start on the player's device at once
**Fact:** Since 44.10 a member function marked `<predicts>` runs right away on the device of the player, so sounds and particles do not wait for the server. The server runs it too and corrects differences.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-049] Gaussian splats are experimental
**Fact:** Real places captured as splats can be imported as PLY or SPZ files since 43.00 and work on all platforms. Islands with experimental features cannot be published.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Materials

### [ANIM-050] Material parameters can be changed from Verse
**Fact:** A material instance in your project becomes a class in Verse, and its parameters can be set in code. Use it for props, meshes and UI images.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-devices-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/custom-buttons-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-051] A prop gets a new material with one call
**Fact:** `SetMaterial` on a `creative_prop` takes the material and an optional index for the slot.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `SetMaterial`, `creative_prop` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [ANIM-052] Material classes inherit since 43.00
**Fact:** Instances of one base material now share a parent class in Verse. This saves memory and lets one helper function work for all of them. Extension methods with the same name on parent and child now clash.
**Do:** Remove or rename the double methods, children first.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-053] Stay under 2000 instructions in a landscape material
**Fact:** Epic gives this as the limit for the biome landscape material with its advanced options. High counts below it still cost performance.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-40-fortnite-ecosystem-updates-and-release-notes (40.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-054] Check materials on weak devices
**Fact:** Material Quality Switch and Material Shading Path Switch let one material use a simpler version on weaker devices.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ANIM-055] A color written from Verse keeps its alpha
**Fact:** For content uploaded from 44.00 on, writing a Verse color to a material no longer sets alpha to 1.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Timelines and Scene Graph animation

### [ANIM-056] The Timeline API is experimental
**Fact:** `/Verse.org/Timeline` (44.10) runs your own code at points and over spans of time. Subclass `timeline_element_point` or `timeline_element_span`, add them with `AddElement[]`, and move time forward or back with `Update`; the timeline has no loop of its own, and `End` on the timeline ends the spans that are still active. A point overrides `Update`, and its editable `CanUpdateForwards` and `CanUpdateBackwards` say in which direction it reacts. A span overrides `Begin`, `Update` and `End`. A callback can interrupt an update early. Your own subclasses can be edited in the Details panel; there is no visual timeline editor yet.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10), Epic's Fortnite API files (44.10)
**API 44.10:** `timeline_element_point`, `timeline_element_span`, `AddElement`, `Update`, `CanUpdateForwards`, `CanUpdateBackwards` found in `/Verse.org/Timeline`
**Label:** official, not tested by us

### [ANIM-057] Skeletal animation on entities is experimental and will be replaced
**Fact:** `PlaySkeletalAnimation[]` plays a `skeletal_animation` on an entity whose `mesh_component` has a skeletal mesh. Epic is building a new API, does not plan to fix this one, and will deprecate it.
**Do:** Do not build a game on it. Islands with it cannot be published.
**Source:** https://dev.epicgames.com/documentation/fortnite/skeletal-animation-in-scene-graph-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30), Epic's Fortnite API files (44.10)
**API 44.10:** `PlaySkeletalAnimation`, `skeletal_animation`, `mesh_component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ANIM-058] Switching on Scene Graph Animation renames assets (experimental)
**Fact:** Each animation becomes a class, and the old asset gets _asset at the end of its name. Verse code that uses the old names can stop compiling.
**Source:** https://dev.epicgames.com/documentation/fortnite/skeletal-animation-in-scene-graph-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us
