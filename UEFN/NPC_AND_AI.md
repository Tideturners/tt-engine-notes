# NPCs and AI
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Make an NPC Character Definition, choose its type, and place it with an NPC Spawner device.
2. Begin with the default behavior. Write a script only for what it cannot do.
3. In the script, get `npc_actions_component` from the entity. The older interfaces are deprecated.
4. Check the result of every `NavigateTo`, because a path can fail at any time.
5. For fighters use the Guard type with `guard_actions_component`.
6. Avoid `Focus` as a plain step in a list: by default it never ends.
7. Avoid the perception senses and `FindPath` for a release: they are experimental.

## Set up an NPC

### [NPC-001] An NPC is a character definition placed by a spawner
**Fact:** The NPC Character Definition holds type, look, modifiers and behavior. An NPC Spawner device puts it into the level. Its page calls the definition an Early Access feature.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-npc-character-definitions-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/understanding-npc-behavior-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [NPC-002] There are four types of character
**Fact:** Custom has no behavior until you give it a script, Guard fights and patrols, Wildlife is an animal, and Participant stands in for a player.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-npc-character-definitions-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [NPC-003] Behavior is empty, default or Verse
**Fact:** Empty does nothing, default is Epic's behavior for the type, and Verse runs your own script. A script for a guard works on top of the default behavior.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-npc-character-definitions-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/create-custom-npc-behavior-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [NPC-004] Modifiers add features to a character
**Fact:** A modifier covers one feature, such as cosmetics, inventory or persona, and each kind can be added once. Modifiers set on the spawner win over those in the definition. Weapons from the inventory modifier work only for guards.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-npc-character-definitions-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [NPC-005] Changed looks work only for some types
**Fact:** Cosmetic retargeting, which puts another look on the character, works for Guard and Custom. Outfits of your own on NPCs from the new guard template are experimental.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-npc-character-definitions-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [NPC-006] Your script is a class made from npc_behavior
**Fact:** Subclass `npc_behavior` and override `OnBegin`, which may wait, and `OnEnd`. `GetAgent[]` and `GetEntity[]` give the character and can fail.
Not compiled yet:
```verse
stroll_behavior := class(npc_behavior):
    OnBegin<override>()<suspends>:void =
        if:
            Self := GetEntity[]
            Actions := Self.GetComponent[npc_actions_component]
        then:
            Actions.Idle(?Duration := 2.0)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/create-custom-npc-behavior-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `npc_behavior`, `OnBegin`, `OnEnd`, `GetAgent`, `GetEntity` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-007] Find the script from outside with GetNPCBehavior
**Fact:** `GetNPCBehavior[]` on an agent returns the running `npc_behavior`. Cast it to your own class to reach your functions.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `GetNPCBehavior`, `npc_behavior` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-008] Spawn and count from Verse
**Fact:** `npc_spawner_device` has `Spawn`, `SpawnAt`, `DespawnAll` and `GetAgents`. `SpawnAt` waits and returns an optional agent. `SetNPCCharacterDefinition[]` changes who comes next.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `npc_spawner_device`, `Spawn`, `SpawnAt`, `DespawnAll`, `GetAgents`, `SetNPCCharacterDefinition` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [NPC-009] Animals have their own spawner
**Fact:** `wildlife_spawner_device` places wildlife that can be tamed or ridden, depending on its options.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `wildlife_spawner_device` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

## Movement

### [NPC-010] Move with NavigateTo on npc_actions_component
**Fact:** `NavigateTo` takes a `navigation_target`, waits until the walk ends, and returns a `result`. Make the target with `MakeNavigationTarget` from a position or an agent. The older `navigatable` and `GetNavigatable` are deprecated.
Not compiled yet:
```verse
Goal := MakeNavigationTarget(Point)
Outcome := Actions.NavigateTo(Goal, ?MovementType := movement_types.Running)
if (Error := Outcome.GetError[]):
    Actions.Idle(?Duration := 1.0)
```
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** `NavigateTo`, `navigation_target`, `MakeNavigationTarget`, `navigatable`, `GetNavigatable` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-011] A walk can end without arriving
**Fact:** On failure the result holds a `navigation_action_error_type`, on success a `navigation_action_success_type`. `ReachRadius` sets how near is near enough, and `AllowPartialPath` permits going as far as possible.
**Do:** Put a short `Idle` before a new try, so that a blocked path does not become a loop without a pause.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `navigation_action_error_type`, `navigation_action_success_type`, `ReachRadius`, `AllowPartialPath`, `Idle` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-012] Speed is a variable, pace is an argument
**Fact:** `MovementSpeedMultiplier` on `npc_actions_component` changes the speed. Walking or running is chosen per call with `MovementType`. The values are in `/Fortnite.com/AI/movement_types`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `MovementSpeedMultiplier`, `npc_actions_component`, `MovementType` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-013] Focus keeps looking until you stop it
**Fact:** `Focus` turns the character to a position or an entity. `LockFocus` is on by default and then the call never ends. The page speaks of an agent as target; the API files take an `entity`.
**Do:** Run it beside the movement in a `race`, or turn `LockFocus` off.
Not compiled yet:
```verse
race:
    Actions.Focus(PlayerEntity)
    Actions.NavigateTo(Goal)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/create-custom-npc-behavior-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `Focus`, `LockFocus` found in `/Fortnite.com/AI`; `entity` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [NPC-014] Characters walk only on the navigation mesh
**Fact:** The mesh is built from the level. Places that it does not cover cannot be reached, and moving Scene Graph objects leave the mesh until they stand still again.
**Do:** Show the navigation mesh in the editor when a character refuses to go somewhere.
**Source:** https://dev.epicgames.com/documentation/fortnite/create-custom-npc-behavior-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/understanding-npc-behavior-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/41-20-fortnite-ecosystem-updates-and-release-notes-in-fortnite (41.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [NPC-015] Paths can be calculated without walking (experimental)
**Fact:** `FindPath` in `/Verse.org/Navigation` calculates a route on the ground for the present moment. `StaleEvent` tells you when it is out of date. It is experimental, so an island with it cannot be published.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `FindPath`, `StaleEvent` found in `/Verse.org/Navigation`
**Label:** official, not tested by us

## Guards

### [NPC-016] Guards have their own actions component
**Fact:** `guard_actions_component` is a subclass of `npc_actions_component`. It adds `Attack`, `MoveInRangeToAttack`, `RoamAround`, `Crouch`, `Jump`, `Slide` and `Revive`. Each returns a `result`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `guard_actions_component`, `npc_actions_component`, `Attack`, `MoveInRangeToAttack`, `RoamAround`, `Crouch`, `Jump`, `Slide` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-017] Tether keeps a guard near a place
**Fact:** `Tether` takes a position or an entity and one radius; `Untether` ends it. The page describes an inner and an outer radius, which belong to the deprecated `fort_leashable`. The API files settle it: one `Radius`.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/fortnite/create-custom-npc-behavior-in-unreal-editor-for-fortnite
**API 44.10:** `Tether`, `Untether`, `fort_leashable`, `Radius` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-018] Awareness tells what a character noticed
**Fact:** `npc_awareness_component` has `DetectTargetEvent`, `SeeTargetEvent`, `HearTargetEvent` and `ForgetTargetEvent`. An `npc_target_info` holds the `Target`, `HasLineOfSight` and `LastKnownPosition`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `npc_awareness_component`, `DetectTargetEvent`, `SeeTargetEvent`, `HearTargetEvent`, `ForgetTargetEvent`, `npc_target_info`, `Target`, `HasLineOfSight` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-019] Guards also have an alert level and a main threat
**Fact:** `guard_awareness_component` adds `AlertLevel` with `AlertLevelChangeEvent`, and `PrimaryThreat`. The page describes the states idle, patrolling, suspicious, alert and attacking.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/understanding-npc-behavior-in-unreal-editor-for-fortnite
**API 44.10:** `guard_awareness_component`, `AlertLevel`, `AlertLevelChangeEvent`, `PrimaryThreat` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-020] A script reacts to damage through the character
**Fact:** Get the `fort_character` of the agent and subscribe to `DamagedEvent`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `fort_character` found in `/Fortnite.com/Characters`; `DamagedEvent` found in `/Fortnite.com/Game`
**Label:** official, not tested by us

### [NPC-021] Guard spawners can be changed during the game
**Fact:** `guard_spawner_device` lets you set health, shield, `Accuracy`, `PatrolRange` and more from Verse. `ForceAttackTarget` sends its guards after one agent, and `Hire` lets a player hire them.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `guard_spawner_device`, `Accuracy`, `PatrolRange`, `ForceAttackTarget`, `Hire` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [NPC-022] Patrol paths are assigned to a guard
**Fact:** `ai_patrol_path_device` marks a route. `Assign` gives it to a patroller from Verse.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `ai_patrol_path_device`, `Assign` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

## Talking characters

### [NPC-023] Scripted dialogs need only a device
**Fact:** `conversation_device` runs a dialog that you wrote in a Conversation Bank. `InitiateConversation` starts it, and `OnConversationEvent` sends the agent and a number that you set in the dialog.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-devices-in-unreal-editor-for-fortnite
**API 44.10:** `conversation_device`, `InitiateConversation`, `OnConversationEvent` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [NPC-024] AI conversations can be published since 41.30
**Fact:** A character with a Persona Modifier gets a `persona_component` and can speak with players. Voice Chat must be on in the island.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-30-fortnite-ecosystem-updates-and-release-notes (41.30), https://dev.epicgames.com/documentation/fortnite/add-an-npc-to-a-conversation-in-unreal-editor-for-fortnite
**API 44.10:** `persona_component` found in `/UnrealEngine.com/Conversations`
**Label:** official, not tested by us

### [NPC-025] Personality and voice can be changed in the game
**Fact:** `SetPersonality[]` and `SetVoice[]` can both fail. Some Fortnite characters are fixed to their own voice and persona.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/fortnite/add-an-npc-to-a-conversation-in-unreal-editor-for-fortnite
**API 44.10:** `SetPersonality`, `SetVoice` found in `/UnrealEngine.com/Conversations`
**Label:** official, not tested by us

### [NPC-026] A player speaks to one persona at a time
**Fact:** `SetConversationTarget` connects a player to a persona over a voice channel, and `ClearConversationTarget` ends it.
**Do:** Clear it in `OnEnd`, and connect players who join later.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/fortnite/add-an-npc-to-a-conversation-in-unreal-editor-for-fortnite
**API 44.10:** `SetConversationTarget`, `ClearConversationTarget` found in `/UnrealEngine.com/Conversations`; `OnEnd` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

### [NPC-027] The voice channel must be registered first
**Fact:** Make a voice channel and register it with `AddChatChannel` on the simulation entity. That brings the channel online; `SetConversationTarget` then takes it to connect a player.
**Source:** https://dev.epicgames.com/documentation/fortnite/add-an-npc-to-a-conversation-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `AddChatChannel` found in `/Verse.org/Chat`; `SetConversationTarget` found in `/UnrealEngine.com/Conversations`
**Label:** official, not tested by us

### [NPC-028] Ask the AI for data, not only speech
**Fact:** `GetAISession` returns an `ai_session`. `Prompt` sends a message and returns a value of the type you name, or an `ai_error`. `RegisterAction` lets the AI call a function of yours.
**Do:** Handle `ai_timeout_error`, `ai_throttled_error`, `ai_moderated_error` and `ai_character_limit_error`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `GetAISession`, `ai_session`, `Prompt`, `ai_error`, `RegisterAction`, `ai_timeout_error`, `ai_throttled_error`, `ai_moderated_error` found in `/UnrealEngine.com/Conversations`
**Label:** official, not tested by us

## Sidekicks

### [NPC-029] Sidekicks can be NPCs or the player's own
**Fact:** `npc_sidekick_component` is for a sidekick that you place, `equipped_sidekick_component` for the one a player brought. Both have `PlayReaction[]` and `MoodOverride`.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** `npc_sidekick_component`, `equipped_sidekick_component`, `PlayReaction`, `MoodOverride` found in `/Fortnite.com/AI`
**Label:** official, not tested by us

## Testing

### [NPC-030] Debug drawing must be allowed in Island Settings
**Fact:** Debug shapes from Verse appear only when Verse Debug Draw is on in the Debug tab of Island Settings. They never show in a published island.
**Source:** https://dev.epicgames.com/documentation/fortnite/create-custom-npc-behavior-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [NPC-031] Changed modifiers apply in Live Edit since 44.10
**Fact:** Before 44.10 edits to modifiers could be ignored during Live Edit.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [NPC-032] The language model behind AI conversations is changing
**Fact:** The new model is `gemma-4-26b-npc-v1`. The earlier model is retired from conversations on February 28, 2027, and islands and prompts must be updated before that.
**Do:** Start new characters on the new model and test your prompts with it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us
