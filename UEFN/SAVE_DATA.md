# Saving player data
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Use one `weak_map(player, save_data)` whose value is one class.
2. Give that class a `Version` field and a default for every field.
3. Decide field names and types before the first publish. Later you can only add.
4. In each update, write out every field of the record (SAVE-007).
5. Mark saved enums `<open>` when their list may grow. Avoid saved structs.
6. Test each change with live data and as a new user.
7. Avoid rolling the island back: it wipes the saves.

## How saving works

### [SAVE-001] Saved data is a module variable keyed by player
**Fact:** `var Saves:weak_map(player, save_data) = map{}` at module level is all it takes. Writing an entry saves it, and it is loaded when the player joins.
Not compiled yet:
```verse
save_data := class<final><persistable>:
    Version:int = 1
    Coins:int = 0

var Saves:weak_map(player, save_data) = map{}

GetSave(Player:player)<transacts>:save_data =
    if (Data := Saves[Player]) then Data else save_data{}
```
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** `player` found in `/Verse.org/Simulation`; `weak_map` is built into the language
**Label:** official, not tested by us

### [SAVE-002] Data keyed by session is not saved
**Fact:** `weak_map(session, t)` takes any type, but it lasts only for the current session and does not carry over to the next round.
**Do:** Use it for shared state of the running round, with `GetSession()` as the key.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** `session` and `GetSession` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [SAVE-003] Player data can be used only while the player is in the game
**Fact:** After a player leaves, their entry can be neither read nor written in that session. It is available again when they return.
**Do:** Save when something happens, not when the player leaves. Check `Player.IsActive[]` before a late write.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://dev.epicgames.com/documentation/fortnite/custom-round-logic-using-verse
**API 44.10:** `IsActive` on `player` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [SAVE-004] New players have no entry yet
**Fact:** `Saves[Player]` fails until something is stored. A reader needs a default for that case.
**Do:** Set a starting value for everyone present at the start and for everyone who joins later, but only when `not Saves[Player]` holds.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-005] A failed load keeps the player out
**Fact:** When saved data exists but cannot be loaded, the player cannot join. This protects the old data from being overwritten. Since 44.10 it also covers records that cannot be read back; before, those loaded as empty and were lost at the next save.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-006] Change saved data by storing a new object
**Fact:** Saved classes have no `var` fields. You build a new object with the changed value and store it whole, which makes each save all or nothing.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-007] To change a saved record, name every field
**Fact:** The copy constructor shortcut does not work for changing one field. UEFN 44.10 refuses a field after the constructor call ("All field initializers must come before constructor calls"), and Epic's Verse book says that fields before a call that builds the same class are ignored, so the new value would be lost.
**Do:** Write out every field: the changed one with its new value, the others from the old record. Extend each update when the class gains a field. A forgotten field falls back to its default and wipes the saved value.
This pattern compiled in our test file in UEFN 44.10 on 2026-12-24. Not yet played:
```verse
AddCoins(Player:player, Amount:int)<transacts><decides>:void =
    Old := GetSave(Player)
    set Saves[Player] = save_data:
        Version := Old.Version
        Coins := Old.Coins + Amount
```
**Source:** our own build on 2026-12-24, https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** the error is proven by us; that earlier fields are ignored is official, not tested by us

## What can be saved

### [SAVE-008] Plain values and containers can be saved
**Fact:** `logic`, `int`, `float`, `string`, `char`, `char32` and `color` can be saved, and arrays, maps, options and tuples when everything in them can. `vector2`, `vector2i` and `vector3` can too.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** `color` found in `/Verse.org/Colors`; `vector2` and `vector2i` found in `/UnrealEngine.com/Temporary/UI`; `vector3` found in `/Verse.org/SpatialMath`
**Label:** official, not tested by us

### [SAVE-009] A saved class must be final and simple
**Fact:** In 44.10 it needs `<final><persistable>`. It may not be `<unique>`, generic, or have a parent or interface, and it may not have `var` fields. Every field type must be savable, and defaults may not call functions.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-010] These field types can never be saved
**Fact:** `any`, `comparable`, `type`, `rational`, functions, `weak_map`, `generator`, interface types, class references such as `castable_subtype(t)`, and any class, struct or enum without `<persistable>`.
**Do:** Save a name or number that identifies an object, not the object.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-011] Whole numbers are saved in 64 bits
**Fact:** Saving a larger `int` stops with a runtime error.
**Do:** Cap counters that keep multiplying before you store them.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-012] A map with void values saves a set
**Fact:** `Rooms:[int]void = map{}` stores just the keys. `void` alone as a field type is refused.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-013] Scene Graph items need Verse saving
**Fact:** Entities such as weapon templates are not compatible with the older ways of saving, for example the Save Point device.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Limits

### [SAVE-014] One saved record holds at most 256 KB per player
**Fact:** That is about 24,000 numbers or 200,000 characters. Above it the save fails with a runtime error.
**Do:** Limit lists that grow, such as histories, in your own code. Changing a number that is already there does not make the record bigger.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-015] The limit for saved player maps went from four to six
**Fact:** The compiler counts the module variables of type `weak_map(player, t)` and refuses too many. The 43.00 release note raises the maximum for `weak_map` variables per project module from 4 to 6. The save page still says four and the page about rounds still says two.
**Do:** Plan with one or two. If you need more than four, let the compiler confirm it in your project first.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://dev.epicgames.com/documentation/fortnite/custom-round-logic-using-verse, https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-016] A project that uses its whole allowance needs one class
**Fact:** At least one saved map must then hold a class, and at most three may hold something else. Only a class can grow later.
**Do:** Use one map with one class for everything.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md, https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-017] Many small saved objects waste space
**Fact:** The book says each saved object stores its class name and all its field names again.
**Do:** Store long lists as parallel arrays inside one object instead of an array of objects.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## After publishing

### [SAVE-018] A saved class can only gain fields with defaults
**Fact:** Adding a field with a default is the one safe change, and old saves then load with that default. Fields cannot be removed, renamed or given another type.
**Do:** Leave unused fields in place, and add a new one instead of changing an old one.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md, https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-019] A saved struct can never change
**Fact:** No field can be added or removed after the island is published.
**Do:** Use a class unless the shape is certain to stay, such as a pair of coordinates.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-020] A saved variable cannot be removed or change its type
**Fact:** `weak_map(player, int)` stays that way for the life of the island. Even wrapping the value in an option or an array, or swapping a tuple for an array, is refused.
**Do:** Start with a class as the value, even for one number.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-021] Open enums can grow, closed ones cannot
**Fact:** An enum is closed unless marked `<open>`. A closed one can never get new values or become open after publishing. No saved enum may lose or rename a value.
Not compiled yet:
```verse
item_kind := enum<persistable><open>:
    Wood
    Stone
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md, https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-022] The check against the published version runs at launch, push and publish
**Fact:** The types of the saved maps are compared with the published version at Launch Session, Push Changes, Push Verse Changes, first publish and when a new public version is activated. A plain build does not find a mismatch. In the Creator Portal the check can take minutes, and a failed one blocks the release.
**Do:** Launch or push once before you call a change to saved data finished.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-023] Reset saved data in code
**Fact:** To force a reset, store a fresh default object when the player joins, and use a `Version` field to know who was reset already.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-024] Rolling the island back wipes all saves
**Fact:** Going back to an earlier version in the Creator Portal resets the saved data of everyone who plays that version.
**Do:** Repair forward with a new version instead.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-025] Old saved vector3 fields can be converted from 45.00
**Fact:** 45.00 will let a saved `vector3` from the old spatial math module be changed to the one in `/Verse.org/SpatialMath`, and the data converts by itself.
**Do:** Leave published fields as they are until then. Use the new type in saves that are not published yet.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `vector3` found in `/Verse.org/SpatialMath`; `vector3` found in `/UnrealEngine.com/Temporary/SpatialMath`
**Label:** official, not tested by us

## Testing saves

### [SAVE-026] Island Settings choose the save data for a test
**Fact:** "Persistence Behavior: Edit Session" and "Persistence Behavior: Playtest Session" each offer Import From Live, a copy of the real data, and Simulate New User, which starts empty. Live data stays unchanged by the empty start. Both also cover the Save Point and Tracker devices.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-027] Import From Live needs a published island
**Fact:** It works only when the island is live and the tester has played that live version.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-028] In an edit session saves last until you relaunch
**Fact:** The setting is applied at launch. Data stays across several games in the same session and is reset by the next launch.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-029] In a playtest the setting counts only at the first join
**Fact:** After that the tester's data stays, also when they leave and return with the same code.
**Do:** Use a fresh playtest code when a tester should start over.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SAVE-030] Test each change to saves four ways
**Fact:** Epic advises to test both in an edit session and in a playtest by code, each with live data and as a new user.
**Do:** Make this the fixed list before every update that touches a saved class.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

## Rounds

### [SAVE-031] OnBegin runs again in every round
**Fact:** A device's `OnBegin` starts anew each round, and session data does not carry over.
**Do:** What must last across rounds belongs in a player save. Reset it when the player leaves and when the last round ends.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-round-logic-using-verse, https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** `OnBegin` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [SAVE-032] The current round number can be read directly
**Fact:** `Entity.GetFortRoundManager[]` gives a `fort_round_manager` with `RoundNumber`, `SubscribeRoundStarted` and `SubscribeRoundEnded`. The page about rounds says there is no such call and works it out from saved player data; the API files show there is.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/fortnite/custom-round-logic-using-verse
**API 44.10:** `fort_round_manager` and `GetFortRoundManager` found in `/Fortnite.com/Game`
**Label:** official, not tested by us

### [SAVE-033] The total number of rounds must be typed in
**Fact:** The page about rounds knows no call for it and uses an `@editable` number, which must match Total Rounds in Island Settings.
**Source:** https://dev.epicgames.com/documentation/fortnite/custom-round-logic-using-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

## Not in Fortnite yet

### [SAVE-034] The helper FitsInPlayerMap is not in the 44.10 API files
**Fact:** Epic's save page advises `FitsInPlayerMap` to test a record's size before saving. The API files of 44.10 do not list it, and those decide here.
**Do:** Try it in your project before you build on it, and keep your own upper limits either way.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse, Epic's Fortnite API files (44.10)
**API 44.10:** `FitsInPlayerMap` NOT FOUND
**Label:** official, not tested by us
