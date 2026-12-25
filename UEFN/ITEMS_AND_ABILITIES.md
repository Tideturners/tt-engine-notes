# Items, inventory, abilities, weapons and health
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Build every item as a prefab with `item_component`, `icon_component`, `description_component` and a mesh.
2. Give items with `AddItemDistribute` on the player's root inventory, never with `AddItem` on the root.
3. Put item rules in a subclass of `inventory_component` that answers the query events.
4. Start weapons from Epic's templates and abilities from template abilities. Write custom abilities only when those do not fit.
5. Use the health pipeline for new damage rules. It can be published since 44.00.
6. Save custom items through Verse, not with a Save Point device.
7. Avoid loot pools in an island that you want to publish: they are experimental.

## The item system (Beta)

### [ITEM-001] Custom items and inventories are Beta and can be published
**Fact:** The system left Experimental in 40.20, so islands with it can be published. The pages still carry a Beta label and ask for caution. You switch it on in Project Settings.
**Do:** Decide at the start of a project. It changes how the player's whole inventory works.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20), https://dev.epicgames.com/documentation/fortnite/custom-items-and-inventory-overview-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-002] Some island settings misbehave with custom items on (Beta)
**Fact:** Epic lists open problems with the settings Allow Item Pickup, Auto Pickup, Hide Build Resource, Infinite Durability, Infinite Gold, Infinite Reserve Energy, Keep Dropped Items Between Rounds and Show Gold Resource Count. Changing them from their default can cause unexpected behavior. The list is from 40.20; later notes do not say that it is solved.
**Do:** Leave these settings at default, or test each one you need.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-003] The normal Fortnite HUD works with custom items (Beta)
**Fact:** Since 40.30 the regular HUD is used when custom items are on. Devices that control the HUD therefore work as usual.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-30-fortnite-ecosystem-updates-and-release-notes (40.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Items

### [ITEM-004] An entity is an item only when it has an item_component (Beta)
**Fact:** `item_component` makes an entity something that can be owned, picked up, dropped and equipped. Without it, an entity under an inventory is just a child and inventory functions may break.
**Source:** https://dev.epicgames.com/documentation/fortnite/item-component-in-fortnite, https://dev.epicgames.com/documentation/fortnite/custom-items-and-inventory-overview-in-fortnite
**API 44.10:** `item_component` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-005] Categories decide where an item belongs (Beta)
**Fact:** `Categories` on `item_component` is an array of `item_category`. Fortnite's own are `WorldItem`, `Currency`, `Trap`, `Ammo`, `Resource`, `WeaponMelee` and `WeaponRanged`. You may add your own.
**Do:** Subclass `item_component` and override `Categories`. An item without a Fortnite category does not reach the matching Fortnite inventory.
Not compiled yet:
```verse
wood_item_component := class(item_component):
    Categories<override>:[]item_category = array{Resource}
```
**Source:** https://dev.epicgames.com/documentation/fortnite/item-component-in-fortnite, https://dev.epicgames.com/documentation/fortnite/fort-inventory-component-in-fortnite
**API 44.10:** `Categories`, `item_component`, `item_category` found in `/UnrealEngine.com/Itemization`; `WorldItem`, `Currency`, `Trap`, `Ammo`, `Resource`, `WeaponMelee`, `WeaponRanged` found in `/Fortnite.com/Itemization/FortniteItemCategories`
**Label:** official, not tested by us

### [ITEM-006] An item knows its inventory and tells when it moves (Beta)
**Fact:** `GetParentInventory[]` gives the inventory that holds the item. `ChangeInventoryEvent` fires when it moves and carries the previous and the current inventory.
**Source:** https://dev.epicgames.com/documentation/fortnite/item-component-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `GetParentInventory`, `ChangeInventoryEvent` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-007] PickUp and Drop are calls on the item (Beta)
**Fact:** `PickUp[Inventory]` puts the item into an inventory, and `Drop[]` puts it into the world, optionally at a transform. Both can fail.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `PickUp`, `Drop` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-008] A pickup in the world needs three components (Beta)
**Fact:** `fort_item_pickup_interactable_component` lets a player take an entity into the root inventory. The entity also needs `item_component` and a `mesh_component`. Its page still says that projects with items cannot be published; the 40.20 release note lifted that for all custom item classes.
**Source:** https://dev.epicgames.com/documentation/fortnite/fort-item-pickup-interactable-component-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** `fort_item_pickup_interactable_component` found in `/Fortnite.com/Itemization`; `item_component` found in `/UnrealEngine.com/Itemization`; `mesh_component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ITEM-009] icon_component gives the picture (Beta)
**Fact:** `icon_component` holds one texture, `Icon`. The hotbar and the backpack show it once the item is picked up.
**Source:** https://dev.epicgames.com/documentation/fortnite/icon-component-in-fortnite
**API 44.10:** `icon_component` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ITEM-010] description_component gives the texts (Beta)
**Fact:** `description_component` has `Name`, `Description` and `ShortDescription`. Name and description appear in the backpack.
**Source:** https://dev.epicgames.com/documentation/fortnite/description-component-in-fortnite
**API 44.10:** `description_component`, `Name`, `Description`, `ShortDescription` found in `/Verse.org/Presentation`
**Label:** official, not tested by us

### [ITEM-011] rarity_component holds the rarity (Beta)
**Fact:** `rarity_component` has one variable, `Rarity`. Ready values such as `Rare` and `Mythic` are in `/Fortnite.com/Itemization/FortniteRarities`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20), Epic's Fortnite API files (44.10)
**API 44.10:** `rarity_component`, `Rarity` found in `/Verse.org/SceneGraph`; `Rare`, `Mythic` found in `/Fortnite.com/Itemization/FortniteRarities`
**Label:** official, not tested by us

### [ITEM-012] Fortnite items have fixed name patterns
**Fact:** Items are classes in `/Fortnite.com/Items`, weapons in `/Fortnite.com/Weapons`. A name reads item, product, version, rarity, for example `Bandage_BR_CH5S1_Common`.
**Do:** Look the exact name up in the API files. Some older names are deprecated and name their replacement.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20), Epic's Fortnite API files (44.10)
**API 44.10:** `Bandage_BR_CH5S1_Common` found in `/Fortnite.com/Items`
**Label:** official, not tested by us

## Inventories

### [ITEM-013] A player starts with a root inventory that holds nothing itself (Beta)
**Fact:** The root is a parent for other inventories and refuses items. A player needs at least one inventory below it to receive anything. Inventories you put on your own entities do not have this limit.
**Source:** https://dev.epicgames.com/documentation/fortnite/inventory-component-in-fortnite, https://dev.epicgames.com/documentation/fortnite/custom-items-and-inventory-overview-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-014] Find the root on the child entities of the agent (Beta)
**Fact:** There is no ready function for the root inventory. It is the first `inventory_component` found when you go down from the agent.
Not compiled yet:
```verse
(Agent:agent).FindRootInventory()<transacts><decides>:inventory_component =
    Found := for:
        Child : Agent.GetEntities()
        Inventory := Child.GetComponent[inventory_component]
    do:
        Inventory
    Found[0]
```
**Source:** https://dev.epicgames.com/documentation/fortnite/inventory-component-in-fortnite
**API 44.10:** `inventory_component` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-015] AddItemDistribute finds the right inventory by itself (Beta)
**Fact:** `AddItem` tries exactly one inventory. `AddItemDistribute` also asks all inventories below it and uses the most suitable one.
**Do:** Call `AddItemDistribute` on the root to give a player an item. If it lands in the wrong place, remove inventories or add rules.
**Source:** https://dev.epicgames.com/documentation/fortnite/inventory-component-in-fortnite, https://dev.epicgames.com/documentation/fortnite/custom-items-and-inventory-overview-in-fortnite
**API 44.10:** `AddItem`, `AddItemDistribute` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-016] Adding and removing give a result with the reasons (Beta)
**Fact:** `AddItem`, `AddItemDistribute` and `RemoveItem` return a `result`: details on success, or a list of errors. `CanAddItem`, `CanAddItemDistribute` and `CanRemoveItem` ask first without doing it.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `AddItem`, `AddItemDistribute`, `RemoveItem`, `CanAddItem`, `CanAddItemDistribute`, `CanRemoveItem` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-017] Get looks one level down, Find looks all the way (Beta)
**Fact:** `GetItems` and `GetInventories` return direct children only. `FindItems` and `FindInventories` return everything below.
**Source:** https://dev.epicgames.com/documentation/fortnite/inventory-component-in-fortnite
**API 44.10:** `GetItems`, `GetInventories`, `FindItems`, `FindInventories` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-018] Inventories report what enters, leaves and is equipped (Beta)
**Fact:** Use `AddItemEvent`, `RemoveItemEvent`, `EquipItemEvent` and `UnequipItemEvent` on the inventory. Since 44.00 the remove events fire after the removal is complete, so queries in the handler see the new state.
**Source:** https://dev.epicgames.com/documentation/fortnite/inventory-component-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `AddItemEvent`, `RemoveItemEvent`, `EquipItemEvent`, `UnequipItemEvent` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-019] The start inventories come from Island Settings (Beta)
**Fact:** Custom Inventory Configuration in Island Settings decides which inventories every player begins with. You can start with the root alone or with the Battle Royale set.
**Source:** https://dev.epicgames.com/documentation/fortnite/inventory-component-in-fortnite, https://dev.epicgames.com/documentation/fortnite/fort-inventory-component-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-020] Fortnite's own inventories each take one kind of item (Beta)
**Fact:** `fort_inventory_weapon_hotbar_component` takes weapons and consumables, `fort_inventory_resources_component` building material, `fort_inventory_ammo_component` ammo, `fort_inventory_trap_component` traps and `fort_inventory_currencies_component` currency. They can be added and removed from Verse.
**Source:** https://dev.epicgames.com/documentation/fortnite/fort-inventory-component-in-fortnite
**API 44.10:** `fort_inventory_weapon_hotbar_component`, `fort_inventory_resources_component`, `fort_inventory_ammo_component`, `fort_inventory_trap_component`, `fort_inventory_currencies_component` found in `/Fortnite.com/Itemization`
**Label:** official, not tested by us

### [ITEM-021] Edit Mode needs three of Fortnite's inventories (Beta)
**Fact:** Editing in Creative stops working without the base `fort_inventory_component`, `fort_inventory_build_hotbar_component` and `fort_inventory_harvest_tool_component`.
**Source:** https://dev.epicgames.com/documentation/fortnite/fort-inventory-component-in-fortnite
**API 44.10:** `fort_inventory_component`, `fort_inventory_build_hotbar_component`, `fort_inventory_harvest_tool_component` found in `/Fortnite.com/Itemization`
**Label:** official, not tested by us

### [ITEM-022] The weapon hotbar has five slots and the number can be set (Beta)
**Fact:** The page gives five slots, as in Fortnite. The API files also have `SetMaxSlots` on `fort_inventory_weapon_hotbar_component`, and `GetMaxSlots[]` to read it.
**Source:** https://dev.epicgames.com/documentation/fortnite/fort-inventory-component-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `SetMaxSlots`, `fort_inventory_weapon_hotbar_component`, `GetMaxSlots` found in `/Fortnite.com/Itemization`
**Label:** official, not tested by us

### [ITEM-023] Write inventory rules by answering a query event (Beta)
**Fact:** Before an item enters or leaves, the inventory receives `add_item_query_event` or `remove_item_query_event` in `OnReceive`. Calling `AddError` on the event makes the action fail. The item gets the same event.
**Do:** Subclass `inventory_component`, and call the parent's `OnReceive` at the end.
Not compiled yet:
```verse
small_bag_component := class(inventory_component):
    OnReceive<override>(SceneEvent:scene_event):logic =
        if:
            Query := add_item_query_event[SceneEvent]
            GetItems().Length >= 3
        then:
            Query.AddError(add_item_error{})
        (super:)OnReceive(SceneEvent)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/inventory-component-in-fortnite
**API 44.10:** `add_item_query_event`, `remove_item_query_event`, `AddError`, `inventory_component` found in `/UnrealEngine.com/Itemization`; `OnReceive` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ITEM-024] Equipping can be refused the same way (Beta)
**Fact:** `equip_item_query_event` and `unequip_item_query_event` also take errors through `AddError`. `CanEquip` and `CanUnequip` ask first.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `equip_item_query_event`, `unequip_item_query_event`, `AddError`, `CanEquip`, `CanUnequip` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-025] Equip and Unequip are calls on the item (Beta)
**Fact:** `Equip` and `Unequip` on `item_component` return a `result` with possible errors. `IsEquipped[]` tests the state, and `ChangeEquippedEvent` fires on every change.
**Source:** https://dev.epicgames.com/documentation/fortnite/item-component-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `Equip`, `Unequip`, `item_component`, `IsEquipped`, `ChangeEquippedEvent` found in `/UnrealEngine.com/Itemization`
**Label:** official, not tested by us

### [ITEM-026] Custom items are saved only through Verse
**Fact:** Scene Graph items, such as weapons made from templates, are not saved by the Save Point device. Epic says to use Verse persistence.
**Do:** Save an identifier and a count per item, and build the item again when the player returns.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Stacks

### [ITEM-027] Stacking needs a stackable component (Beta)
**Fact:** `basic_stackable_component` is the ready one for prefabs. Set `split_prefab_type` to the prefab that a split creates, and set the maximum size.
**Source:** https://dev.epicgames.com/documentation/fortnite/stackable-component-in-fortnite
**API 44.10:** `basic_stackable_component`, `split_prefab_type` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ITEM-028] Stacks merge only when told to (Beta)
**Fact:** Two stacks in the world do not merge by themselves. Call `MergeInto[]`, which can fail, and `Split[]` to take an amount off into a new entity.
**Source:** https://dev.epicgames.com/documentation/fortnite/stackable-component-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `MergeInto`, `Split` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ITEM-029] You decide what may merge (Beta)
**Fact:** Override `CanMergeInto` in your own `stackable_component`. Other components can take part through the `has_merge_rules` interface with `AllowMergeInto` and `OnMergeInto`.
**Source:** https://dev.epicgames.com/documentation/fortnite/stackable-component-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `CanMergeInto`, `stackable_component`, `has_merge_rules`, `AllowMergeInto`, `OnMergeInto` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ITEM-030] Check for empty stacks after a merge (Beta)
**Fact:** Epic's page names a bug: a stack that was merged away may stay in the scene.
**Do:** After merging, look at `StackSize` and remove the entity yourself when it is used up.
**Source:** https://dev.epicgames.com/documentation/fortnite/stackable-component-in-fortnite
**API 44.10:** `StackSize` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ITEM-031] Stack sizes are changed by functions, not by set (Beta)
**Fact:** `StackSize` and `MaxStackSize` can only be read. Use `SetStackSize` and `SetMaxStackSize`; `ChangeStackSizeEvent` reports the old and new number.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `StackSize`, `MaxStackSize`, `SetStackSize`, `SetMaxStackSize`, `ChangeStackSizeEvent` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

## Weapons and held items

### [ITEM-032] Four weapon templates are the base for own weapons
**Fact:** `pistol_template`, `sub_machine_gun_template`, `assault_rifle_template` and `shotgun_template` are entity prefabs. You choose one as the base class of a new Entity Prefab, then change mesh, effects, sounds and numbers.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** `pistol_template`, `sub_machine_gun_template`, `assault_rifle_template`, `shotgun_template` found in `/Fortnite.com/Armory`
**Label:** official, not tested by us

### [ITEM-033] Weapon numbers can be changed while the game runs
**Fact:** The weapon component of a template has set functions such as `SetDamage`, `SetFireRate`, `SetReloadTime` and `SetMagazineCapacity`. The component classes themselves are internal, so your code cannot name every one of them as a type.
**Do:** Test early whether your code can reach the component. Otherwise make one prefab per version.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `SetDamage`, `SetFireRate`, `SetReloadTime`, `SetMagazineCapacity` found in `/Fortnite.com/Armory`
**Label:** official, not tested by us

### [ITEM-034] Weapon prefabs are real subclasses of their template
**Fact:** Since 43.00 a prefab made from a template appears in Verse as a subclass of that template. Casts and access to the template's fields work.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-035] held_item_template is for things that are not weapons
**Fact:** `held_item_template` is a ready prefab for a carried object, with a torch as the default look. Use it for lanterns, tools or banners.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** `held_item_template` found in `/Fortnite.com/Armory`
**Label:** official, not tested by us

### [ITEM-036] The pose of a held item has five choices
**Fact:** `fort_item_owner_pose_modifier_component` sets how the character holds the item: fire torch, flashlight, map, small or large consumable. It works only on `held_item_template`, and Verse cannot add or remove it. `SetEquippedPose` changes the pose during the game.
**Source:** https://dev.epicgames.com/documentation/fortnite/fort-item-owner-pose-modifier-component-in-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `fort_item_owner_pose_modifier_component`, `SetEquippedPose` found in `/Fortnite.com/Itemization`; `held_item_template` found in `/Fortnite.com/Armory`
**Label:** official, not tested by us

## Abilities

### [ITEM-037] Template abilities can be published and need no code
**Fact:** A template ability has an input action, a target query and a timeline of effects. Abilities left Experimental in 42.40, and since 42.30 you no longer need your own context class.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40), https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30), https://dev.epicgames.com/documentation/fortnite/fortnite-template-abilities-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-038] Template abilities start at once on the player's device
**Fact:** Their timeline is known in advance, so animation, sound and projectiles begin without waiting for the server.
**Do:** Prefer them for anything a player triggers by button.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortnite-template-abilities-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-039] An ability reaches the player through an item
**Fact:** The item entity needs `item_component` and `fort_item_ability_component`. The second lists abilities that work while the item is owned and others that work only while it is equipped. In code, use `AddItemAbility` and `AddItemEquippedAbility`.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortnite-template-abilities-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `item_component` found in `/UnrealEngine.com/Itemization`; `fort_item_ability_component`, `AddItemAbility`, `AddItemEquippedAbility` found in `/Fortnite.com/Abilities`
**Label:** official, not tested by us

### [ITEM-040] Timeline elements are points or spans
**Fact:** A point happens once at a time, such as `fort_ability_heal_point` or `fort_ability_damage_point`. A span has a begin and an end, such as `fort_ability_animation_element_span`. The page calls the last one fort_ability_animation_span; the API files have the longer name.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortnite-template-abilities-in-unreal-editor-for-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `fort_ability_heal_point`, `fort_ability_damage_point`, `fort_ability_animation_element_span` found in `/Fortnite.com/Abilities`
**Label:** official, not tested by us

### [ITEM-041] There are three ready ways to find targets
**Fact:** `fort_self_ability_target_query` hits the user, `fort_reticle_ability_target_query` what the player aims at, and `fort_wedge_ability_target_query` an area in front. `Targets` limits by affiliation. `Angle` of the wedge is in radians.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** `fort_self_ability_target_query`, `fort_reticle_ability_target_query`, `fort_wedge_ability_target_query`, `Targets`, `Angle` found in `/Fortnite.com/Abilities`
**Label:** official, not tested by us

### [ITEM-042] Your own timeline elements extend two classes
**Fact:** Subclass `fort_ability_point` and override `AbilityPoint`, or subclass `fort_ability_span` and override `AbilitySpanStarted` and `AbilitySpanStopped`.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `fort_ability_point`, `AbilityPoint`, `fort_ability_span`, `AbilitySpanStarted`, `AbilitySpanStopped` found in `/Fortnite.com/Abilities`
**Label:** official, not tested by us

### [ITEM-043] Full control means writing an ability class
**Fact:** `ability` in `/UnrealEngine.com/Abilities` has `CanUse`, `Use`, `BeginUseEvent` and `EndUseEvent`. Its effect is an entity with an `ability_effect_component`, where `OnBeginUse` and `OnEndUse` run.
**Do:** Use it only for logic that template abilities cannot express.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00), Epic's Fortnite API files (44.10)
**API 44.10:** `ability`, `CanUse`, `Use`, `BeginUseEvent`, `EndUseEvent`, `ability_effect_component`, `OnBeginUse`, `OnEndUse` found in `/UnrealEngine.com/Abilities`
**Label:** official, not tested by us

### [ITEM-044] Abilities work with entities, not agents
**Fact:** `Instigator`, `Participants` and `Targets` in `ability_context` are entities since 42.40. When `Use` fails, the reason is in the log.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40), Epic's Fortnite API files (44.10)
**API 44.10:** `Instigator`, `Participants`, `Targets`, `ability_context`, `Use` found in `/UnrealEngine.com/Abilities`
**Label:** official, not tested by us

### [ITEM-045] Status effects can be removed again
**Fact:** `fort_ability_status_effect_removal_point` takes chosen status effects off the target. Ready effects are burn, icy feet, pepper and slap.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30), Epic's Fortnite API files (44.10)
**API 44.10:** `fort_ability_status_effect_removal_point` found in `/Fortnite.com/Abilities`
**Label:** official, not tested by us

## Health and damage

### [ITEM-046] A character is damaged and healed through fort_character
**Fact:** `fort_character` has `Damage`, `Heal`, `SetHealth`, `SetMaxHealth`, `SetShield` and `SetVulnerability`. `DamagedEvent`, `HealedEvent` and `EliminatedEvent` report what happened.
**Do:** Pass `damage_args` with `Instigator`, so that the elimination is credited to the right player.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `fort_character`, `SetVulnerability`, `EliminatedEvent` found in `/Fortnite.com/Characters`; `Damage`, `Heal`, `SetHealth`, `SetMaxHealth`, `SetShield`, `DamagedEvent`, `HealedEvent`, `damage_args` found in `/Fortnite.com/Game`
**Label:** official, not tested by us

### [ITEM-047] A hit on a weak point can be recognized
**Fact:** `damage_result` has `IsWeakpointDamage`, next to `Amount`, `Instigator` and `Source`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00), Epic's Fortnite API files (44.10)
**API 44.10:** `damage_result`, `IsWeakpointDamage`, `Amount`, `Instigator`, `Source` found in `/Fortnite.com/Game`
**Label:** official, not tested by us

### [ITEM-048] The health pipeline can be published since 44.00
**Fact:** The pipeline handles damage and healing for any entity, not only for players. Most Fortnite weapons, abilities and explosions go through it. Import `/UnrealEngine.com/HealthPipeline`, and `/Fortnite.com/FortHealthPipeline` for Fortnite's own pools.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-049] Health is a list of pools
**Fact:** `health_component` holds `health_pool_entry` objects with a current and a maximum value. Fortnite's are `fort_overshield`, `fort_shield` and `fort_health`, found by the tags `fort_overshield_tag`, `fort_shield_tag` and `fort_health_tag`.
Not compiled yet:
```verse
if:
    Health := Target.GetComponent[health_component]
    Shield := Health.GetHealthPool[fort_shield_tag]
then:
    set Shield.CurrentValue = Shield.MaxValue
```
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `health_component`, `health_pool_entry` found in `/UnrealEngine.com/HealthPipeline`; `fort_overshield`, `fort_shield`, `fort_health`, `fort_overshield_tag`, `fort_shield_tag`, `fort_health_tag` found in `/Fortnite.com/FortHealthPipeline`
**Label:** official, not tested by us

### [ITEM-050] Pools can be set up only in code
**Fact:** Since 44.00 pools cannot be edited in the Details panel or in class defaults. Use `AddHealthPool`, `RemoveHealthPool`, `GetHealthPools` and `GetHealthPool[]`. Values saved on placed entities are not kept.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `AddHealthPool`, `RemoveHealthPool`, `GetHealthPools`, `GetHealthPool` found in `/UnrealEngine.com/HealthPipeline`
**Label:** official, not tested by us

### [ITEM-051] Deal damage by sending a damage_event
**Fact:** `damage_event` and `healing_event` are scene events with `Context` and `Entries`. Each `health_adjustment_entry` has a `HealthDelta` and `Categories`, and the outcome is in `Result`.
**Do:** Send it to the target entity with `SendDown`. Test the sign of `HealthDelta` first: the pages we read do not state it.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/fortnite/scene-events-in-unreal-editor-for-fortnite
**API 44.10:** `damage_event`, `healing_event`, `Context`, `Entries`, `health_adjustment_entry`, `HealthDelta`, `Categories`, `Result` found in `/UnrealEngine.com/HealthPipeline`; `SendDown` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [ITEM-052] Modifiers change damage before it counts
**Fact:** Damage and healing each have a stack of modifiers on `health_component` and on every pool. Subclass `health_adjustment_modifier` and add it with `AddModifier`. Modifiers run in the order they were added.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10), https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), Epic's Fortnite API files (44.10)
**API 44.10:** `health_component`, `health_adjustment_modifier` found in `/UnrealEngine.com/HealthPipeline`; `AddModifier` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [ITEM-053] Listen for damage on the health component
**Fact:** `OnDamaged`, `OnHealed` and `OnDied` are events of `health_component`. A hit of zero also reports a result since 43.10.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** `OnDamaged`, `OnHealed`, `OnDied`, `health_component` found in `/UnrealEngine.com/HealthPipeline`
**Label:** official, not tested by us

### [ITEM-054] Weapons do not hurt every kind of entity
**Fact:** The Flare Gun, Pumpkin Launcher and Ripsaw Launcher do no damage to entities, and Fortnite healing items such as the Slurp Bazooka cannot heal them. Fire and gas hit an entity once on entry, not over time.
**Do:** Give your players weapons that you tested against your own entities.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-055] Team rules do not protect entities
**Fact:** The 43.00 list of known problems says that team, friendly fire and self filtering do not apply to entities. Physics collisions do not damage them either. Later notes do not name these as fixed.
**Do:** Check the attacker's team in your own modifier.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [ITEM-056] Vehicles, building props and wildlife are outside the pipeline
**Fact:** Fortnite's health component works only on NPC templates; vehicles and building props do not use the pipeline yet. On wildlife templates, `AddHealthPool` and `RemoveHealthPool` do nothing and shield absorbs no damage.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `AddHealthPool`, `RemoveHealthPool` found in `/UnrealEngine.com/HealthPipeline`
**Label:** official, not tested by us

## Loot (experimental)

### [ITEM-057] Loot pools pick rewards by weight (experimental)
**Fact:** `weighted_loot_pool` holds options with a weight, a number of rolls and an optional limit per option. A pool can contain another pool. Islands with it cannot be published yet.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10), https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `weighted_loot_pool` found in `/UnrealEngine.com/LootPools`
**Label:** official, not tested by us

### [ITEM-058] Loot options are read and changed by functions (experimental)
**Fact:** Use `AddOption`, `RemoveOption` and `GetOptions` on the pool, and `AddLootPool`, `RemoveLootPool` and `GetLootPools` on `basic_lootable_component`. The fields behind them became private in 44.00. `SelectLoot[]` makes the draw.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), Epic's Fortnite API files (44.10)
**API 44.10:** `AddOption`, `RemoveOption`, `GetOptions`, `AddLootPool`, `RemoveLootPool`, `GetLootPools`, `basic_lootable_component`, `SelectLoot` found in `/UnrealEngine.com/LootPools`
**Label:** official, not tested by us

### [ITEM-059] Fortnite's own loot tables are ready to roll (experimental)
**Fact:** `/Fortnite.com/LootPools` has pools for chest, rare chest, ammo box, rare ammo box, supply drop and food box, for example `fort_loot_pool_chest`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** `fort_loot_pool_chest` found in `/Fortnite.com/LootPools`
**Label:** official, not tested by us

## Not in Fortnite yet

### [ITEM-060] An inventory for collectibles
**Fact:** Epic's page lists `fort_inventory_collectibles_component` and a category `Collectible`. Neither is in the 44.10 API files.
**Do:** Use your own category and your own inventory subclass.
**Source:** https://dev.epicgames.com/documentation/fortnite/fort-inventory-component-in-fortnite
**API 44.10:** NOT FOUND: `fort_inventory_collectibles_component`, `Collectible`
**Label:** official, not tested by us
