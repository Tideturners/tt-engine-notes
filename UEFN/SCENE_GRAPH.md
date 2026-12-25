# Scene Graph
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Scene Graph is Beta but on by default in new projects, and islands with it can be published.
2. For new objects of your own, build entity prefabs with components. Use Epic devices for ready-made functions.
3. Write behavior as a `component` subclass with `<final_super>`.
4. Spawn prefabs from a device or after the round starts, not from component code that also runs in edit mode.
5. Use `/Verse.org/SpatialMath` and its Left, Up, Forward axes everywhere.
6. Move things with `keyframed_movement_component`, not with a loop that sets positions.
7. Avoid what is experimental: skeletal animation, perception, input as scene events, `FindPath`, loot pools.
8. Save and build often, and keep prefabs small.

## What it is and its state

### [SCENE-001] Scene Graph is Beta
**Fact:** Epic's pages say to use caution when shipping with it, and to expect crashes and instability. Some parts have their own experimental label and block publishing.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-002] Scene Graph is on in every new project (Beta)
**Fact:** No setting is needed to begin. Extra experimental parts are switched on in Project Settings.
**Source:** https://dev.epicgames.com/documentation/fortnite/getting-started-in-scene-graph-in-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-input-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-003] Epic's direction for new projects is Scene Graph (Beta)
**Fact:** The 44.10 notes tell AI agents in the editor to prefer Scene Graph over the older creative devices when a project has it. Epic has not removed devices, and many ready functions exist only there.
**Do:** Use entities for your own objects, and devices for the round, teams, spawners and similar.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-004] Entities and devices are two separate systems (Beta)
**Fact:** Actors, props and devices are not entities. They work together only through Verse code that you write.
**Source:** https://dev.epicgames.com/documentation/fortnite/getting-started-in-scene-graph-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-005] Fortnite and Fab assets do not work by default (Beta)
**Fact:** Mesh, sound and particle components exist only for assets that you import or create, and for a few basic shapes.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-006] Switching on Scene Graph changes names in old projects (Beta)
**Fact:** The generated class of a mesh is now a component; the mesh asset gets the ending _asset. Older code may stop compiling until you use the new name.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Entities and components

### [SCENE-007] An entity is a container and components make it do things (Beta)
**Fact:** `entity` holds components and child entities. All looks, sound and logic are in components.
**Source:** https://dev.epicgames.com/documentation/fortnite/working-with-entities-and-components-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/getting-started-in-scene-graph-in-fortnite
**API 44.10:** `entity` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-008] One component of a kind per entity (Beta)
**Fact:** An entity holds only one component from each family, where the family is the class marked `<final_super>`. So a capsule light and a rect light cannot be on the same entity. One Epic page shows two light types together; Epic's getting started page and the rule in the API files say no.
**Do:** Put a second light on a child entity.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-your-own-component-using-verse-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/getting-started-in-scene-graph-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-009] Your component is a class with final_super (Beta)
**Fact:** Write `class<final_super>(component)` for a direct subclass of `component`. In the editor, use Add Component > New Verse Component on an entity.
Not compiled yet:
```verse
spin_component := class<final_super>(component):
    OnBeginSimulation<override>():void =
        (super:)OnBeginSimulation()
    OnSimulate<override>()<suspends>:void =
        loop:
            Sleep(1.0)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-your-own-component-using-verse-in-unreal-editor-for-fortnite
**API 44.10:** `component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-010] A component goes through five steps (Beta)
**Fact:** They are `OnAddedToScene`, `OnBeginSimulation`, `OnSimulate`, `OnEndSimulation` and `OnRemovingFromScene`. Only `OnSimulate` may wait. Clean up subscriptions in `OnEndSimulation`.
**Do:** Call the parent version with `(super:)` in each override.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-your-own-component-using-verse-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `OnAddedToScene`, `OnBeginSimulation`, `OnSimulate`, `OnEndSimulation`, `OnRemovingFromScene` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-011] Component code also runs in edit mode (Beta)
**Fact:** Components run in edit mode and in play mode, while devices run only in the game. Prefabs that a component spawns can therefore appear while you edit.
**Do:** Spawn from the `OnBegin` of a device, or wait for the round.
Not compiled yet:
```verse
OnBeginSimulation<override>():void =
    (super:)OnBeginSimulation()
    if (Manager := Entity.GetFortRoundManager[]):
        Manager.SubscribeRoundStarted(OnRoundStarted)
OnRoundStarted()<suspends>:void =
    Print("Round started")
```
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite
**API 44.10:** `OnBegin` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [SCENE-012] A component stays with the entity it was made for (Beta)
**Fact:** Give the entity when you create the component: `my_component{Entity := MyEntity}`. Moving it to another entity logs an error since 44.00 and will be blocked later.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/fortnite/working-with-entities-and-components-in-unreal-editor-for-fortnite
**API 44.10:** `Entity` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-013] AddEntities puts an entity in the world (Beta)
**Fact:** `AddEntities` attaches children, and an entity is in the scene once its parent is. `RemoveFromParent` takes it out with everything below it.
**Source:** https://dev.epicgames.com/documentation/fortnite/working-with-entities-and-components-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `AddEntities`, `RemoveFromParent` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-014] The simulation entity is the root of everything (Beta)
**Fact:** `GetSimulationEntity[]` returns the top entity of the running scene. Add spawned prefabs there when they have no better parent.
**Source:** https://dev.epicgames.com/documentation/fortnite/working-with-entities-and-components-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** `GetSimulationEntity` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-015] Names must be Verse identifiers (Beta)
**Fact:** Since 44.00 new entity and prefab names follow the rules of Verse names: Door_01 works; Door 01, 1stDoor and Door-A do not. Older names keep working.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Finding things

### [SCENE-016] Ask an entity for a component with GetComponent (Beta)
**Fact:** `GetComponent[]` looks only on that entity and can fail. For the whole tree use `FindDescendantComponents`, `FindDescendantEntitiesWithComponent` or `FindAncestorComponents`.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** `GetComponent`, `FindDescendantComponents`, `FindDescendantEntitiesWithComponent`, `FindAncestorComponents` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-017] Wide searches are costly (Beta)
**Fact:** Searches over the tree take time with many entities.
**Do:** Search once at the start and keep the reference, or react to an event.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-018] Tags on entities can be searched, but the search is experimental
**Fact:** `AddTag` puts a tag on an entity. `FindDescendantEntitiesWithTag` and `FindAncestorEntitiesWithTag` find them, in no fixed order. The best practices page marks both functions as experimental; the API files show no such mark.
**Do:** Test publishing early if you depend on them. With a device at hand, `FindCreativeObjectsWithTag` is the other way for creative objects.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `AddTag` found in `/Verse.org/Simulation/Tags`; `FindCreativeObjectsWithTag` found in `/Fortnite.com/Devices`; `FindDescendantEntitiesWithTag`, `FindAncestorEntitiesWithTag` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-019] FindOverlapHits shows what is inside a volume now (Beta)
**Fact:** `FindOverlapHits` checks a shape at one place and returns every hit with its `TargetComponent`. With a volume of your own, the entity that asks can be among the hits.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite, https://dev.epicgames.com/documentation/fortnite/working-with-entities-and-components-in-unreal-editor-for-fortnite
**API 44.10:** `FindOverlapHits`, `TargetComponent` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-020] FindSweepHits moves a shape along a line (Beta)
**Fact:** `FindSweepHits` returns hits with `ContactPosition`, `ContactNormal` and `SourceHitDistance`. Use a `collision_point` for a plain ray.
Not compiled yet:
```verse
Ahead := vector3{Left := 0.0, Up := 0.0, Forward := 300.0}
for (Hit : Entity.FindSweepHits(Ahead, Entity.GetGlobalTransform(), collision_point{})):
    Print("Something is ahead")
```
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `FindSweepHits`, `ContactPosition`, `ContactNormal`, `SourceHitDistance`, `collision_point` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-021] Moves count in queries at once (Beta)
**Fact:** Since 43.00 an overlap or sweep in the same frame already sees an entity at its new place.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Prefabs

### [SCENE-022] A prefab is a class in Verse (Beta)
**Fact:** Save a group of entities as an Entity Prefab and build. It becomes a class in the assets file of the project, and you make a copy with `my_prefab{}` and `AddEntities`.
Not compiled yet:
```verse
SpawnLamp(Parent:entity, Place:transform):void =
    Lamp := lamp_prefab{}
    Parent.AddEntities(array{Lamp})
    Lamp.SetGlobalTransform(Place)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/prefabs-and-prefab-instances-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** `AddEntities` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-023] A child prefab is a subclass of its parent (Beta)
**Fact:** Since 43.00 a prefab made from another is its subclass in Verse. Casts work, and a change in the parent reaches the child.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/fortnite/prefabs-and-prefab-instances-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-024] Overrides win over later changes in the prefab (Beta)
**Fact:** A value changed on a placed copy stays when the prefab changes. Overridden copies cannot be saved back to the prefab asset, and prefab edits reach the copies only after saving.
**Do:** Change the prefab, not the copies. Use Clear Override to follow the prefab again.
**Source:** https://dev.epicgames.com/documentation/fortnite/prefabs-and-prefab-instances-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite, https://dev.epicgames.com/documentation/fortnite/getting-started-in-scene-graph-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-025] Imported models can become prefabs directly (Beta)
**Fact:** Create Prefab is ticked by default when you import glTF, USD, FBX or OBJ. A prefab made this way cannot be reimported.
**Source:** https://dev.epicgames.com/documentation/fortnite/entity-prefabs
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-026] Switch on redirectors before you move or rename assets (Beta)
**Fact:** Since 43.00 the project setting Reflect UE Redirectors into Verse Manifest keeps the old name working in Verse and prefabs, with a warning. The known issues page still says that generated classes cannot use redirectors; it was last updated for 42.00, so the newer note counts.
**Do:** Without the setting, links can break when assets move.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-027] A missing class leaves a placeholder (Beta)
**Fact:** Entities and components whose class is gone become placeholders, which keep their values and block saving. Tools > Data Recovery lists them.
**Do:** Restore the class, or use Replace. Replace and Delete cannot be undone.
**Source:** https://dev.epicgames.com/documentation/fortnite/data-recovery-system-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-028] Fill large areas with a packed mesh (Beta)
**Fact:** A packed mesh puts thousands of still meshes from a PCG graph into one entity. Its parts cannot be moved or scripted one by one.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-029] Child entities reach a player only when they matter (Beta)
**Fact:** Since 42.20 the children of a prefab spawned in the game appear on a player's device only once they are relevant to that player.
**Do:** Do not write code for the player's device that expects all children to be there.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Transforms and movement

### [SCENE-030] Scene Graph uses Left, Up and Forward (Beta)
**Fact:** `transform` and `vector3` from `/Verse.org/SpatialMath` have the axes `Left`, `Up` and `Forward`. Devices and props also still have the older X, Y and Z types.
**Do:** Convert with `FromTransform`, `FromVector3` and `FromRotation`. Never import both modules without naming which `vector3` you mean.
**Source:** https://dev.epicgames.com/documentation/fortnite/transforms-in-scene-graph-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `transform`, `vector3`, `Left`, `Up`, `Forward` found in `/Verse.org/SpatialMath`; `FromTransform`, `FromVector3`, `FromRotation` found in `/UnrealEngine.com/Temporary/SpatialMath`
**Label:** official, not tested by us

### [SCENE-031] An entity made in Verse has no transform at first (Beta)
**Fact:** Entities placed in the editor get a `transform_component`; `entity{}` does not. `SetLocalTransform` and `SetGlobalTransform` add one by themselves and are the preferred way.
**Source:** https://dev.epicgames.com/documentation/fortnite/transforms-in-scene-graph-in-unreal-editor-for-fortnite
**API 44.10:** `transform_component`, `entity`, `SetLocalTransform`, `SetGlobalTransform` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-032] Local is relative to the parent or to an origin (Beta)
**Fact:** `GetLocalTransform` is relative to the parent, unless `SetOrigin` names another entity through `entity_origin`. `ResetOrigin` goes back to the parent.
**Source:** https://dev.epicgames.com/documentation/fortnite/transforms-in-scene-graph-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `GetLocalTransform`, `SetOrigin`, `entity_origin`, `ResetOrigin` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-033] Avoid negative scale (Beta)
**Fact:** Epic lists negative scale as a known problem: children can behave wrongly when rotated.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-graph-known-issues-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-034] Keyframed movement is the efficient way to move (Beta)
**Fact:** `keyframed_movement_component` takes a list with `SetKeyframes` and starts with `Play`. The movement is updated on the players' devices. Each keyframe is relative to the one before.
**Do:** Set the scale of every step to 1. Epic's page shows an example with scale 0, which would shrink the entity.
**Source:** https://dev.epicgames.com/documentation/fortnite/keyframed-movement-component-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** `keyframed_movement_component`, `SetKeyframes`, `Play` found in `/Verse.org/SceneGraph/KeyframedMovement`
**Label:** official, not tested by us

### [SCENE-035] Three playback modes for keyframes (Beta)
**Fact:** They are `oneshot_keyframed_movement_playback_mode`, `loop_keyframed_movement_playback_mode` and `pingpong_keyframed_movement_playback_mode`. `FinishedEvent` and `KeyframeReachedEvent` report progress.
**Source:** https://dev.epicgames.com/documentation/fortnite/keyframed-movement-component-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `oneshot_keyframed_movement_playback_mode`, `loop_keyframed_movement_playback_mode`, `pingpong_keyframed_movement_playback_mode`, `FinishedEvent`, `KeyframeReachedEvent` found in `/Verse.org/SceneGraph/KeyframedMovement`
**Label:** official, not tested by us

### [SCENE-036] Characters ride on moving meshes (Beta)
**Fact:** Since 41.10 a character stays on a moving `mesh_component` and can walk on it, as on a moving platform.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** `mesh_component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

## Events between entities

### [SCENE-037] Scene events carry a message through the tree (Beta)
**Fact:** Make a class that implements `scene_event`. `SendDown` gives it to the entity and everything below, `SendUp` to the entities above.
**Do:** Keep the target narrow; a broadcast over a large tree is costly.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-events-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** `scene_event`, `SendDown`, `SendUp` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-038] OnReceive returns whether the event is used up (Beta)
**Fact:** Override `OnReceive` in a component. Returning true consumes the event and stops it, false lets it go on.
Not compiled yet:
```verse
alarm_event := class(scene_event){}
siren_component := class<final_super>(component):
    OnReceive<override>(SceneEvent:scene_event):logic =
        if (alarm_event[SceneEvent]):
            Print("Alarm")
        (super:)OnReceive(SceneEvent)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-events-in-unreal-editor-for-fortnite
**API 44.10:** `OnReceive` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-039] Scene events run on the server (Beta)
**Fact:** Only the server calls `OnReceive`. An entity must be in the scene to get an event.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-events-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** `OnReceive` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-040] Do not name your own event damage_event
**Fact:** Epic's page on scene events defines its own `damage_event` as an example. The health pipeline now has a class of that name, so using both makes names clash.
**Source:** https://dev.epicgames.com/documentation/fortnite/scene-events-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `damage_event` found in `/UnrealEngine.com/HealthPipeline`
**Label:** official, not tested by us

## Ready components

### [SCENE-041] Meshes tell when an entity enters (Beta)
**Fact:** `mesh_component` has `EntityEnteredEvent` and `EntityExitedEvent`, and switches `Collidable`, `Queryable` and `Visible`. The class for your own mesh appears after import and build.
**Source:** https://dev.epicgames.com/documentation/fortnite/mesh-component-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** `mesh_component`, `EntityEnteredEvent`, `EntityExitedEvent`, `Collidable`, `Queryable`, `Visible` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-042] Skeletal meshes can be published without animation (Beta)
**Fact:** Since 44.00 a skeletal mesh works as a component in its rest pose. Animating it with `PlaySkeletalAnimation` needs an experimental setting, blocks publishing, and Epic plans to replace this API.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** `PlaySkeletalAnimation` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-043] Particles and sounds play by themselves unless told not to (Beta)
**Fact:** `particle_system_component` and `sound_component` have `Play` and `Stop`, and `AutoPlay` is on by default. Since 43.00, enabling a component no longer starts it when `AutoPlay` is off.
**Source:** https://dev.epicgames.com/documentation/fortnite/particle-system-component-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/sound-component-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `particle_system_component`, `sound_component`, `Play`, `Stop`, `AutoPlay` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-044] Four placed lights and one sun (Beta)
**Fact:** The types are `sphere_light_component`, `capsule_light_component`, `rect_light_component`, `spot_light_component` and `directional_light_component`. One Epic page says point_light_component; the API files call it `sphere_light_component`.
**Source:** https://dev.epicgames.com/documentation/fortnite/light-components-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `sphere_light_component`, `capsule_light_component`, `rect_light_component`, `spot_light_component`, `directional_light_component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-045] Interaction needs a mesh and an interactable component (Beta)
**Fact:** `basic_interactable_component` has a cooldown, a hold time and a limit on uses. Since 43.00 `StartedEvent` fires when the hold begins, so give the result in `SucceededEvent`.
**Source:** https://dev.epicgames.com/documentation/fortnite/interactable-components, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `basic_interactable_component`, `StartedEvent`, `SucceededEvent` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-046] Entities can be shown to chosen players (Beta)
**Fact:** `SetPresentableToPlayers` limits who sees an entity.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `SetPresentableToPlayers` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-047] Ask which entities a player controls (Beta)
**Fact:** `GetPossessedEntities` on an agent lists what the agent controls, and `possessable_component` holds the `Agent`. Epic adds that component itself; you can only read it.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** `GetPossessedEntities`, `possessable_component`, `Agent` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-048] Widgets can stand in the world as entities (Beta)
**Fact:** Since 41.20 you can drag a User Widget into the level or a prefab. It becomes an entity class with the name of the widget and the ending _entity.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite (41.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SCENE-049] A project folder named UI needs full paths (Beta)
**Fact:** `/Verse.org/SceneGraph` has its own module UI since 44.00. Code that imports it and also uses a project module UI fails with error 3588.
**Do:** Write the full path of your own module, or choose another folder name in a new project.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Cameras

### [SCENE-050] Scene Graph cameras can be published since 44.00
**Fact:** The camera page still says Experimental; the 44.00 note is newer and lifts it. Choose `perspective_camera_component`, `orthographic_camera_component` or `physical_camera_component`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/fortnite/camera-component-in-unreal-editor-for-fortnite
**API 44.10:** `perspective_camera_component`, `orthographic_camera_component`, `physical_camera_component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-051] A director shows the camera with the highest priority
**Fact:** `camera_director_component` takes cameras with `AddCamera[]` and a priority. Cancel the returned value to remove that camera again.
**Source:** https://dev.epicgames.com/documentation/fortnite/camera-component-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `camera_director_component`, `AddCamera` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-052] Build a camera from modifiers
**Fact:** Epic's released modifiers include `fort_attach_to_entity_camera_modifier`, `fort_boom_arm_camera_modifier`, `fort_offset_camera_modifier`, `fort_collision_push_camera_modifier` and two for framing. They run in the order in which they were added. `fort_field_of_view_camera_modifier` is experimental.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `fort_attach_to_entity_camera_modifier`, `fort_boom_arm_camera_modifier`, `fort_offset_camera_modifier`, `fort_collision_push_camera_modifier`, `fort_field_of_view_camera_modifier` found in `/Fortnite.com/SceneGraphCameras`
**Label:** official, not tested by us

### [SCENE-053] Modifiers of a director go into their own lists
**Fact:** The normal `CameraModifiers` of a director do not change the cameras it shows. Use `PreCameraModifiers`, `PostCameraModifiers` or `PresentationCameraModifiers`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `CameraModifiers`, `PreCameraModifiers`, `PostCameraModifiers`, `PresentationCameraModifiers` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-054] Camera angles are in radians
**Fact:** `FieldOfView` and other camera angles use radians since 43.00.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `FieldOfView` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-055] Your own camera modifier has a cost
**Fact:** Implement `modifier(camera_state)`; a subclass of `camera_modifier` cannot override its calculation yet. The whole camera then runs on the server and reacts later.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** `camera_state`, `camera_modifier` found in `/Verse.org/SceneGraph`; `modifier` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [SCENE-056] Facing and interaction still follow the Fortnite camera
**Fact:** A Scene Graph camera changes the view, but not the facing of the character or its reach for interaction.
**Do:** Place one of the control devices, Third Person or Side Scroller, as Epic suggests.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Perception (experimental)

### [SCENE-057] Entities can see, hear and touch (experimental)
**Fact:** Put an emitter on what is sensed and a detector on what senses, for example `sight_emitter_component` and `sight_detector_component`. A detector does nothing until something subscribes to it. Islands with it cannot be published.
**Source:** https://dev.epicgames.com/documentation/fortnite/perception-with-scene-graph
**API 44.10:** `sight_emitter_component`, `sight_detector_component` found in `/Verse.org/Perception`
**Label:** official, not tested by us

### [SCENE-058] Perception events carry handles (experimental)
**Fact:** Since 44.00 `DetectedEntity` is an `entity_handle`; call `GetEntity[]` on it to get the entity. `HalfAngle` of the sight detector may now go up to pi. The page still gives half of that as the limit; the 44.00 note is newer.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/fortnite/perception-with-scene-graph, Epic's Fortnite API files (44.10)
**API 44.10:** `DetectedEntity`, `HalfAngle` found in `/Verse.org/Perception`; `entity_handle`, `GetEntity` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [SCENE-059] Touch does not notice characters (experimental)
**Fact:** `touch_detector_component` sees neither players nor NPCs, and objects moved by keyframes do not count either. For players use `EntityEnteredEvent` on a mesh.
**Source:** https://dev.epicgames.com/documentation/fortnite/perception-with-scene-graph, https://dev.epicgames.com/documentation/fortnite/scene-graph-best-practices-in-fortnite
**API 44.10:** `touch_detector_component` found in `/Verse.org/Perception`; `EntityEnteredEvent` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

## Not in Fortnite yet

### [SCENE-060] Players will climb onto entities from 44.20
**Fact:** Epic announced that entities allow mantling by default from 44.20, also on existing islands. `fort_mantleable_component` will switch it off for one entity; it is not in 44.10.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** NOT FOUND: `fort_mantleable_component`
**Label:** official, not tested by us
