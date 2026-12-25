# Editor tools: agents, Python and Lore
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Turn on Lore for each new project and commit small steps with a description.
2. Sync before you begin to work.
3. Start the MCP server in Editor Preferences and make the config file for your agent.
4. Let the agent show a plan, change little at a time, and commit before large scripts.
5. Validate the project after each script. Python content is not checked while it is made.
6. Avoid scripts from people you do not trust: Python has full access to the editor.
7. Avoid a second version control system in the same folder.

## Agents in the editor (MCP)

### [TOOL-001] Epic's MCP server is part of the editor
**Fact:** It runs inside UEFN and talks to agents such as Claude Code or Cursor over a local connection. Agents can edit Verse, entities, devices and UI, and run sessions. What they make are normal, editable parts of your project.
**Source:** https://dev.epicgames.com/documentation/fortnite/uefn-mcp, https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-002] Set it up in Editor Preferences
**Fact:** Go to Agentic Workflows > Model Context Protocol, start the server, choose your agent and press Generate Client Config. This writes a file named .mcp.json into the FortniteGame folder of the install.
**Do:** Start the agent from the folder with that file.
**Source:** https://dev.epicgames.com/documentation/fortnite/uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-003] The settings belong to the editor, not the project
**Fact:** Since 43.00 you no longer turn MCP on for each project. Editor settings have Start and Stop controls.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-004] Change the port if 8000 is taken
**Fact:** The server uses port 8000 by default. Set Server Port Number in Editor Preferences. If a connection fails, restart the editor.
**Source:** https://dev.epicgames.com/documentation/fortnite/uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-005] Your agent can live in a panel
**Fact:** Unreal Assistant (44.00) runs your own coding agent inside UEFN. You can drag assets into the chat.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-006] The toolsets grow with each release
**Fact:** They cover Verse, entities, devices, sessions, prefabs, PCG, profiling, sequences, audio, retargeting, scene capture, Fab, Verse tags and map memory. Which ones you see depends on your build.
**Do:** Ask the agent to list its tools first.
**Source:** https://dev.epicgames.com/documentation/fortnite/uefn-mcp, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10), https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-007] MCP can read the publishing memory
**Fact:** 44.00 added a toolset for Memory Calculation and Map Memory. An Epic page still says that agents cannot open the calculation; the release note is newer.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-008] Placing devices has a new call
**Fact:** Since 44.00 the call PlaceDevice is retired. Agents place devices with LevelToolset.AddToSceneFromAsset and change their properties with the general object tools.
**Do:** Update saved prompts and scripts that name the old calls.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-009] Unknown arguments are refused
**Fact:** Since 44.00 a misspelled argument or a value out of range gives an error. Before, it was silently ignored.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-010] Calls can be rolled back one by one
**Fact:** Since 44.00 each tool call has its own undo buffer. Agents can also see and stop calls that run in the background.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-011] Check left, up and forward
**Fact:** The Python toolsets use X, Y, Z, while UEFN shows Left, Up, Forward. Agents sometimes convert wrongly.
**Do:** Check positions in the level after a script.
**Source:** https://dev.epicgames.com/documentation/fortnite/uefn-mcp, https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-012] The editor can hang during calls
**Fact:** Epic lists this as a known issue. Save before long jobs.
**Source:** https://dev.epicgames.com/documentation/fortnite/uefn-mcp, https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-013] Agents are told to prefer Scene Graph
**Fact:** Since 44.10 the server advises agents to use Scene Graph instead of older devices in projects that have it. Say so when you want devices.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-014] Name things exactly
**Fact:** "The Timer device" works better than "the thing I added". Ask for a plan when a job has several steps, and keep each change small enough to review.
**Source:** https://dev.epicgames.com/documentation/fortnite/uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

## Python (Beta)

### [TOOL-015] Python must be allowed twice (Beta)
**Fact:** Turn on Enable Project Python Scripts in Project Settings; other Python settings moved to Editor Preferences in 43.00. When a project with Python is opened, UEFN also asks whether to allow it on your machine.
**Do:** Allow only projects you trust. Tick it in every new project: Project > Project Settings > Beta Access > Enable Project Python Scripts. It is stored in the `.uefnproject` file (`bEnablePythonForProject`). While it is off, the project's own `Content/Python/init_unreal.py` does not run and nothing says so.
**Source:** https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official; the setting, where it is stored and the start-up script are proven by us (44.10, 2026-12-24)

### [TOOL-016] Use execute_python since 44.00 (Beta)
**Fact:** It runs a script in the editor with the Unreal Python API, can call the other MCP tools through toolset_registry.execute_tool, and returns text or JSON. The older programmatic toolset is retired; Epic's Python page still teaches it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-017] A script has no safety net (Beta)
**Fact:** It can change or delete anything in the project and can crash the editor. The editor freezes until it is done, and calls that wait are refused.
**Do:** Commit first, test with ten objects, and split large jobs.
**Source:** https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-018] Change only what the editor also shows (Beta)
**Fact:** Scripts can set properties that UEFN does not allow. Validation then fails, and the island cannot be published until you fix them.
**Source:** https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-019] Do not touch content outside the project (Beta)
**Fact:** Such changes can crash the editor or never reach your game. The same goes for assets that the Content Browser does not show.
**Source:** https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-020] One action needs no script (Beta)
**Fact:** Use one tool call for one object and a script for many. In Epic's test with 1000 cubes, single calls took about 200 seconds and Execute Python 5 to 14.
**Source:** https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-021] Editing part of a copy now gives an error (Beta)
**Fact:** Since 44.00, setting a field on a temporary copy of a struct raises RuntimeError instead of being lost. Use the new edit and modify functions of containers and objects.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-022] A failed material no longer looks fine (Beta)
**Fact:** Since 44.00 get_statistics raises an error when a material did not compile, and the check functions raise one when the editor has no renderer.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-023] Test scripts again after each release (Beta)
**Fact:** Epic advises this, because tools and names change.
**Source:** https://dev.epicgames.com/documentation/fortnite/python-scripting-with-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

## Lore version control

### [TOOL-024] Lore is the new name of Unreal Revision Control
**Fact:** The name changed in 41.10. Projects, history and work steps stayed the same. Some of Epic's pages and buttons still use the old name.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10), https://dev.epicgames.com/documentation/fortnite/lore-version-control-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-025] Lore is on for new projects
**Fact:** You choose it in Project Defaults together with the team. Projects with Lore are stored on Epic's servers.
**Source:** https://dev.epicgames.com/documentation/fortnite/lore-version-control-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-026] Commit and Sync are the two daily buttons
**Fact:** Commit makes a new shared revision from your changes. Sync gets the latest revision. Until 44.00 they were named Check-in Changes and Sync Latest.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/fortnite/lore-version-control-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-027] Saving is not committing
**Fact:** Saving writes to your disk. Only a commit makes a revision that you and your team can return to.
**Source:** https://dev.epicgames.com/documentation/fortnite/lore-version-control-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-028] A checked-out asset is locked for others
**Fact:** Auto Checkout takes an asset for you when you change it. If someone else has it, Auto Revert undoes your change and warns you.
**Do:** Look at the icons in the Outliner before you start. Do not check out everything.
**Source:** https://dev.epicgames.com/documentation/fortnite/lore-version-control-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/lore-version-control-best-practices-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-029] Some source files have no version history
**Fact:** Lore keeps versions of Unreal formats but not of files from other tools such as Blender or Photoshop.
**Do:** Store those files somewhere else with their own versions.
**Source:** https://dev.epicgames.com/documentation/fortnite/lore-version-control-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-030] Do not mix two systems
**Fact:** Another version control or backup tool on the same folder can cause unexpected behavior.
**Source:** https://dev.epicgames.com/documentation/fortnite/lore-version-control-best-practices-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-031] One file can go back on its own
**Fact:** Right-click the asset and use Revert for changes you have not submitted. History shows who changed it, when and why.
**Source:** https://dev.epicgames.com/documentation/fortnite/lore-version-control-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-032] Backups run by themselves
**Fact:** Lore backs up your work on each save, also for Verse files saved in VS Code since 44.00. Settings can switch this off.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00), https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-033] Branches can be archived and restored
**Fact:** The Branch Explorer (Beta) can archive a branch when it is merged or later, and restore it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-034] Verse and project files can be compared in VS Code
**Fact:** Since 43.00 .verse, .uefnproject and .uplugin files open as a comparison there. The extension file is named Lore.vsix.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-035] Do not use the desktop client yet
**Fact:** Note 41.10 says that the separate Lore desktop client does not work with UEFN projects. No later note in our sources lifts this.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Other editor tools

### [TOOL-036] The Verse button color shows the state
**Fact:** Green means no errors, orange warnings, red errors. An arrow means that changes are waiting to be built.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-reference-for-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-037] Push only what changed
**Fact:** Push Changes cooks only changed parts since 41.00, and Push Verse Changes sends only code. The Edit List panel shows what is already live and what needs a push.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-038] More things update live
**Fact:** Since 43.00 changes to prefab assets and volumes such as Post Process Volume reach the session without a push.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-039] Live Edit works during a running game
**Fact:** Some changes in UEFN show at once while the game runs. Changes made in the game client during play are not sent back to UEFN.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/40-40-fortnite-ecosystem-updates-and-release-notes (40.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-040] Session Inspector explains a failed launch
**Fact:** It shows the state of each cook job and the parts the project depends on. Since 42.20 it has a progress bar and a log.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00), https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-041] Data Recovery repairs lost classes
**Fact:** When a Verse class is missing, UEFN puts placeholders in its place. Tools > Data Recovery lists and fixes them.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-reference-for-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-042] Unreal Canvas makes models and outfits with AI
**Fact:** It is a workspace in UEFN (44.00) that turns text or pictures into 3D assets and outfits. Included models have a monthly allowance; you can also add your own API keys.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-043] Texts can be translated from the Build menu
**Fact:** Export Localization gives a file to translate by hand, and Build Auto Localization translates all text into the languages you choose. Auto-localization needs a native language to be set.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-reference-for-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/41-10-fortnite-ecosystem-updates-and-release-notes (41.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-044] Source assets on Fab can be changed
**Fact:** Since 42.40 Fab offers UEFN source assets: whole systems, many with Verse and Scene Graph, that open in UEFN and can be edited.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-045] PCG fills large areas by rules
**Fact:** PCG (43.00) fills large areas by rules instead of by hand. Its graph runs in the editor, and agents can build graphs through MCP.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-046] Agents can click through real widgets
**Fact:** Since 44.10 a plugin named WidgetExecutor sends input to live widgets for agents and Python, in the editor and in cooked builds. The tool ShowObject brings an asset or actor into view.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-047] A shared MetaSound becomes read-only
**Fact:** Since 44.10 a MetaSound asset can no longer be edited once its access is raised from Private, and it cannot go back to Private. The editor warns you first.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [TOOL-048] The first Python message to a closed Unreal Assistant panel is lost
[proven by us] · 2026-12-24 · UEFN 44.10
**Symptom:** A Python script calls `unreal.AIAssistantInstance.get().send_text_message(...)` while the Unreal Assistant panel is closed. The panel opens, but the message never arrives and the panel stays on an empty New Chat.
**Cause:** The first call opens the panel; the message sent with it is not delivered. Why is not known.
**Fix:** Call `get_conversation_json('')` first and repeat it every few seconds until its result says `is_complete`. Then call `send_text_message(...)`.
**Tried and failed:** Sending the message a second time while the panel is still opening.
**See also:** [TOOL-005], [TOOL-016]
**API 44.10:** editor Python names, not in `API/`, which lists Verse names only
