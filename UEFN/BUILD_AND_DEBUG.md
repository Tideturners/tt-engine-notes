# Building and debugging Verse
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Make the device in Verse Explorer, build, place it in the level, then launch.
2. After each build read the whole message list, warnings included.
3. Launch or push before you call work finished: the check of saved data runs there.
4. Log through a `log` channel; `Print` also shows on the player's screen.
5. Treat every runtime error as serious, and look at the Verse tab in the Content Service Portal after a release.
6. Measure with `profile` and Verse Insights before you rewrite code for speed.
7. Avoid experimental features in an island that you want to publish soon.

## Creating and compiling

### [BUILD-001] A Verse device is made in Verse Explorer
**Fact:** Open Verse > Verse Explorer, right-click the project, choose "Add new Verse file to project" and pick the Verse Device template. After Verse > Build Verse Code it appears in the CreativeDevices folder, ready to drag into the level.
**Do:** A device that is not placed in the level does not run.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/create-your-own-device-using-verse-in-unreal-editor-for-fortnite
**API 44.10:** `creative_device` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [BUILD-002] Code starts in OnBegin after Start Game
**Fact:** Launch Session opens the client, and Start Game runs the code of the placed devices.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/create-your-own-device-using-verse-in-unreal-editor-for-fortnite
**API 44.10:** `OnBegin` found in `/Fortnite.com/Devices`
**Label:** official, not tested by us

### [BUILD-003] Push Verse Changes sends only code
**Fact:** Push Changes builds only the changed parts of the project, and Push Verse Only sends just the code. A Verse badge on the button shows that code is waiting.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-004] Skipped packages keep their messages
**Fact:** Verse builds only what changed. Since 43.00 messages from packages it skipped are shown as well.
**Do:** Read the full list after every build, not just the file you edited.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-005] Renaming a class in use leaves placeholders
**Fact:** When a Verse class is renamed, moved, deleted or does not compile, objects that use it become placeholders. They keep their values, and saving is blocked until they are fixed.
**Do:** Open Tools > Data Recovery to replace or delete the missing class. Do not remove the objects by hand first.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/en-us/fortnite/create-your-own-device-using-verse-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-006] Moved assets keep working through a redirector
**Fact:** When code uses an asset that you rename or move, the old name stays valid and gives a deprecation warning. This needs "Reflect UE Redirectors into Verse Manifest" in Project Settings.
**Do:** Update the references when the warning appears.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-007] Agents can write and compile Verse in the editor
**Fact:** The editor contains an MCP server. A connected tool can read and edit the project's Verse files, compile them, push code and read the client log.
**Source:** https://dev.epicgames.com/documentation/fortnite/uefn-mcp, https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Found only later than the build

### [BUILD-008] A clean build does not mean safe code
**Fact:** The compiler cannot see loops that never wait, bad saved data or values out of range. Those appear as runtime errors during play.
**Do:** Play each changed path once in a session.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-009] A plain build does not check saved data
**Fact:** Whether your saved types still match the published version is tested only at Launch Session, Push Changes, Push Verse Changes and publishing.
**Do:** Push before you hand over a change to saved types. When a release is refused for incompatible data, launch or push to see the error.
**Source:** https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite, https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-010] Memory is measured with every launch and push
**Fact:** Each cook gives a new memory value. An island above 300 MiB cannot be published, and the Game Performance report warns before that.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-011] Illegal property overrides block publishing
**Fact:** "Illegal property override" was a warning and has been an error since 41.00. A new or updated island with it cannot be published.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-012] Experimental features can block publishing
**Fact:** Release notes mark features such as Modifier Stacks as not publishable while they are experimental. The compiler also reports code that uses an experimental API.
**Do:** Look for "(Experimental)" in the notes before you design around a feature.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10), https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-013] The Publishing Report lists what is missing
**Fact:** It checks the project against the publishing requirements inside the editor.
**Do:** Open it days before a release, not on the day.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Warnings and errors

### [BUILD-014] Deprecated means it works but gives a warning
**Fact:** The code keeps running. The book says such warnings can become errors when you move to a newer language version.
**Do:** Replace each use when you see the first warning.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-015] A deprecation warning can come from the parent
**Fact:** The text "(via enclosing class ...)" means that the class or module is deprecated, not the member you used.
**Do:** Look for the replacement of the parent named in the message.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-016] Error 3588 means an ambiguous name
**Fact:** Two imported modules, or your own code and an update, offer the same name.
**Do:** Add a qualifier such as `(/Path/Module:)Name`, or remove one `using`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-017] Error 3509 after an update can be about skeletal meshes
**Fact:** With "Use Skeletal Meshes as Mesh Components" on, `SK_MyMesh` is a component class and `SK_MyMesh_asset` is the asset. Old uses of the asset name give this error.
**Do:** Add `_asset` where the asset is meant.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-018] "Not allowed by its context" is about effects
**Fact:** A message that names `no_rollback` means that you call an unmarked function in a failure context.
**Do:** Mark the called function `<transacts>` or narrower.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-019] concrete_subtype fields accept only <concrete> classes
**Fact:** Since 42.10 the editor enforces this for `@editable` fields of that type.
**Do:** Mark the class `<concrete>`, or choose another one.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-10-fortnite-ecosystem-updates-and-release-notes (42.10)
**API 44.10:** not an API name (built into the language)
**Label:** official, not tested by us

### [BUILD-020] A component must stay with its entity
**Fact:** Adding a component to another entity than the one it was made for logs an error since 44.00 and will be blocked later.
**Do:** Create it with `my_component{Entity := Target}` and add it to `Target`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Runtime errors

### [BUILD-021] A runtime error stops your Verse code
**Fact:** The debugging page says that all further Verse code stops. The book is narrower: an error in a spawned task ends that task and does not spread. Neither version makes an error harmless.
**Do:** Treat each runtime error as a bug that must be fixed before release.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-022] Two loops cause most of them
**Fact:** An endless `loop` that never waits, and a loop that keeps spawning tasks that never end, both compile and then fail in play.
**Do:** Wait in every loop. Spawn once per player, outside the loop.
Not compiled yet:
```verse
WatchAll(Players:[]player):void =
    for (Player : Players):
        spawn{WatchOne(Player)}

WatchOne(Player:player)<suspends>:void =
    loop:
        if (not Player.IsActive[]):
            break
        Sleep(1.0)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** `player`, `IsActive` and `Sleep` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [BUILD-023] Errors from live islands are listed in the Content Service Portal
**Fact:** Each project there has a Verse tab with the kinds of runtime errors and their call stacks. Reports stay for up to 30 days. Epic calls the feature early.
**Do:** Look there after every release.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

## Logging

### [BUILD-024] Print also shows on the player's screen
**Fact:** `Print("text")` writes to the screen, the in-game log and the Output Log. `?Duration` and `?Color` change how it looks.
**Do:** Use it while testing and take it out before release.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse, Epic's Fortnite API files (44.10)
**API 44.10:** `Print` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [BUILD-025] A log with a channel stays off the screen
**Fact:** A `log` writes only to the logs and puts the channel's name before each message. The channel class stands at module level.
Not compiled yet:
```verse
using { /UnrealEngine.com/Temporary/Diagnostics }

shop_log := class(log_channel){}

shop := class:
    Logger:log = log{Channel := shop_log}
    Open():void =
        Logger.Print("Opened")
        Logger.Print("Stock low", ?Level := log_level.Warning)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** `log`, `log_channel` and `log_level` found in `/UnrealEngine.com/Temporary/Diagnostics`
**Label:** official, not tested by us

### [BUILD-026] Five log levels, with Normal as the default
**Fact:** The levels are Debug, Verbose, Normal, Warning (yellow) and Error (red). Set one for the whole log with `DefaultLevel` or per message with `?Level`. For Debug and Verbose the page contradicts itself: its table names the in-game log, a caption the Output Log.
**Do:** Look in both logs for these two levels.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** `log_level` found in `/UnrealEngine.com/Temporary/Diagnostics`; its five values are not listed there
**Label:** official, not tested by us

### [BUILD-027] PrintCallStack shows how the code got here
**Fact:** `Logger.PrintCallStack()` prints the chain of calls, the newest first.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** `PrintCallStack` found in `/UnrealEngine.com/Temporary/Diagnostics`
**Label:** official, not tested by us

### [BUILD-028] Debug Draw shows distances and sight lines
**Fact:** `debug_draw` draws shapes in the world for testing, for example how far a prop will move. They appear only when Verse Debug Draw is on in the Debug tab of Island Settings, and never in a published island.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse, https://dev.epicgames.com/documentation/fortnite/create-custom-npc-behavior-in-unreal-editor-for-fortnite
**API 44.10:** `debug_draw` found in `/UnrealEngine.com/Temporary/Diagnostics`
**Label:** official, not tested by us

### [BUILD-029] ToDiagnostic makes any value printable
**Fact:** `ToString` exists only for some types. `ToDiagnostic(Value)` accepts everything, also very large integers, and `Print` takes its result.
**Do:** Use it in test messages, not in text for players.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** `ToDiagnostic` and `Print` found in `/Verse.org/Verse`
**Label:** official, not tested by us

## Finding slow code

### [BUILD-030] profile times one piece of code
**Fact:** `profile("Find target"): ...` around a block writes how long it took and passes the block's value on. The label is optional.
**Do:** Do not write empty round brackets after `profile`; that is an error.
Not compiled yet:
```verse
FindFour(Values:[]int)<transacts>:int =
    profile("Find four"):
        if (Index := Values.Find[4]) then Index else -1
```
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-031] Use Find instead of a full loop
**Fact:** `Find[]` stops at the first match, while a `for` checks everything. Since 44.10 `Find` and similar functions no longer collect all matches first.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse, https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** `Find` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [BUILD-032] Verse Insights shows which function causes a hitch
**Fact:** It is part of Timing Insights and shows your functions as events when you capture with Server as the target. "Use Verse VM" must be on in Launch Options before the launch.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-033] Watch the server numbers after release
**Fact:** The Creator Portal shows server frame time against 33.3 ms, CPU use against 75% of one core, and memory. Markers show when you published.
**Do:** Compare the days before and after each update.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [BUILD-034] Split player checks into one task each
**Fact:** One loop over all players gets slower with every player and every extra check.
**Do:** Spawn one watcher per player and end it when the player leaves.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

## Order and timing

### [BUILD-035] Wait for an event, not for a guessed time
**Fact:** Matching `Sleep` values in two places break as soon as one changes. A custom `event()` that is signalled at the end keeps the order.
**Do:** Start waiting before the work that signals begins.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `event` found in `/Verse.org/Verse`; `Sleep` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

## Debugger

### [BUILD-036] VS Code can step through Verse (alpha)
**Fact:** Run > Start Debugging, or F5, connects to a running session. "Use Verse VM" must be on. Breakpoints, stepping, local variables and the call stack work.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us
