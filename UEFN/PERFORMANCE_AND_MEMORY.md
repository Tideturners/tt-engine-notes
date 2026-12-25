# Performance and memory
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Know the two budgets: 300 MiB for publishing, and a runtime budget per platform.
2. Look at the Game Performance report after every push. Memory is measured on each cook.
3. Use the Memory Calculation for the publishing budget and Memory Snapshot for a running game.
4. Turn on streaming early, and keep Is Spatially Loaded on for most actors.
5. Give each complex mesh LODs and each texture mipmaps with power-of-two sizes.
6. Use Timing Insights and Verse Insights for stutter; test on a real phone.
7. Avoid many different devices, unique meshes and content packed into one spot.

## Memory budgets

### [PERF-001] You can publish only under 300 MiB
**Fact:** The publishing budget is worked out from the cooked data of your project. An island above it cannot be published. It is the same limit that used to read 100,000 units.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-002] The game has its own budget per platform
**Fact:** The runtime budget is what a running client has loaded. The two numbers go up and down together but are not equal, so check both.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-003] Passing the publishing check does not prove the game is safe
**Fact:** The calculation does not look at gameplay. Things your code creates while the game runs can still use too much memory.
**Do:** Play a full round with the Spatial Profiler open.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-004] Memory is measured on every cook
**Fact:** Each session launch, Refresh Session and Push Changes gives a new value. Live Edit alone does not, so the number can be old until you push.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-005] The Memory Calculation names each asset
**Fact:** Open it with Tools > Memory Calculation. It lists what each asset adds and where it is used. It also works without a session since 44.00.
**Do:** Begin with the largest category and follow its references.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-006] Click a point on the map to see what loads there
**Fact:** The Editor tab of the Spatial Profiler shows Map Memory Budget and Map Memory by Type. A click on a point opens the Memory Calculation filtered to it.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/spatial-profiler-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-007] The thermometer is gone
**Fact:** Running sessions no longer show the Current Memory Usage bar. Some of Epic's pages still speak of it. Look at the Game Performance report instead; it sits in the lower bar of the editor.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-008] Memory Snapshot shows a running client
**Fact:** It lists what is loaded right now, with links to the actors that use each asset. It can filter by persistent level objects or Scene Graph objects. It says nothing about the publishing budget.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-009] Monitor Performance must be on
**Fact:** Spatial Profiler and Memory Snapshot need this option in the Launch Session menu before the session starts. It is on by default.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-010] A console can drop out while you build
**Fact:** You may be over budget while you work. A team member on a console can then hit its memory limit and lose the session.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Saving memory

### [PERF-011] The first copy of a device is the costly one
**Fact:** Devices are among the most expensive actors. More copies of the same device cost much less than another kind of device.
**Do:** Replace rarely used devices with your own Verse code or reuse kinds you already have.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-012] Reuse assets
**Fact:** A forest of 100 trees made from 5 models costs far less than 100 unique trees.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-013] Spread content over the map
**Fact:** Streaming cannot unload what stands next to the player. Many actors in one small area therefore count together.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-014] Lower the triangles of your meshes
**Fact:** Lower Keep Triangle Percent under Nanite Settings, or use the Simplify tool. High-poly meshes cost memory even when they look small.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-015] Data layers hold what is not needed at the same time
**Fact:** Put parts that never show together on separate data layers, for example a hidden dungeon, and load them when needed.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-016] Verse material classes that share a parent save memory
**Fact:** Since 43.00 material instances inherit from a common class. Islands with many material properties in Verse use less client memory after a new upload.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-017] Very many localized texts in one module slow the start
**Fact:** Modules with more than 2000 `<localizes>` texts could hang while loading. Epic improved this in 42.30.
**Do:** Spread large text lists over several modules.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Streaming

### [PERF-018] Streaming loads only what is near
**Fact:** World Partition cuts the map into cells and loads those around the player. With streaming on, memory counts mostly the cells near the player instead of the whole island.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-019] The editor asks for streaming above 1 km
**Fact:** The question appears when the island is wider than 1 km. One actor or a landscape edge more than 1 km from the center is enough to trigger it.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-020] Is Spatially Loaded decides if an actor can stream
**Fact:** Actors with this option off are always in memory. Watch landscape streaming proxies: they hold much collision data.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-021] Default grid settings fit a Battle Royale map
**Fact:** Cell size and loading range can be changed in World Settings. The defaults are tuned for islands of that size.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-022] Devices and landscape stay loaded in the editor
**Fact:** You can unload regions in the editor to work faster, after you clear Disable Loading in Editor and reload the project. Landscape, devices and actors that are not spatially loaded stay.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-023] A packed mesh loads as a whole
**Fact:** The Packed Mesh node of PCG puts thousands of meshes in one entity and saves entities. It does not stream in parts.
**Do:** Make several packed meshes, one per area.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## HLODs

### [PERF-024] HLODs keep far things visible
**Fact:** Without them, objects vanish when their cell unloads. With them, a simple merged mesh stands in at a distance. They cost more memory than none, and less than no streaming.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-025] Make LODs before you build HLODs
**Fact:** An HLOD is built from the lowest LOD of each asset. Without LODs it is built from the full mesh and becomes very costly.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-026] Leave out what nobody sees from afar
**Fact:** Clear Include Actor in HLOD for indoor props, underground parts and small objects. Large background objects can also be left out when they stay loaded all the time.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-027] A second HLOD build is faster
**Fact:** Build > Build HLODs renews only areas that changed. The build needs streaming to be on.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-028] Built HLODs are not shown in the editor
**Fact:** They are not loaded by default. Search for them in the Outliner and pin them.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-029] A larger loading range makes smaller HLODs possible
**Fact:** The loading range is the nearest distance at which an HLOD is seen. When it is farther away, the HLOD can be simpler and takes less storage.
**Source:** https://dev.epicgames.com/documentation/fortnite/streaming-and-hlods-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Meshes and textures

### [PERF-030] Meshes above 30,000 vertices get a warning
**Fact:** The check looks at LOD0 of static meshes. Since 42.00 it also reports complex meshes with no LODs and wrong Minimum LOD for Quality values, and offers a quick fix.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00), https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-031] Three LODs are the goal
**Fact:** Epic advises LOD0, LOD1 and LOD2 for each asset, each with half the polygons of the one before. Keep the outline and do not break UV borders.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-032] Imports get phone-friendly LOD settings
**Fact:** Since 42.00 imported static meshes get Minimum LOD 2 for the Low and Medium quality levels. Such devices need real LODs to use it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-033] Vertex guide by size against the player
**Fact:** Epic's guide is 1000 vertices up to half a character, 3000 up to a character and 5000 above that. Test the real asset in UEFN.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-034] A character is 192 cm tall and the grid is 512 cm
**Fact:** One unit is one centimeter, and Z is up in modeling tools. Build doors, stairs and furniture to that scale.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-035] Textures without mipmaps fail validation
**Fact:** A texture with MipGenSettings set to No Mipmaps cannot pass. Mipmaps need power-of-two sizes such as 512 or 1024.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-036] Textures should be 2K or smaller
**Fact:** Epic's guide sets 2K as the upper size and 512 as the goal for phones and Nintendo Switch. A texture that cannot stream always takes its full memory.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite, https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-037] One material per mesh is best
**Fact:** Each material on a mesh is an extra cost. For weak devices, aim for one material section per mesh.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-038] Pack three maps into one texture
**Fact:** In a specular map put specular in red, metallic in green and roughness in blue. Normal maps use the DirectX form.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-039] Keep collision simple
**Fact:** Each static mesh needs collision. Use at most about 10 convex shapes, named UCX_ plus the mesh name when you make them in another tool.
**Source:** https://dev.epicgames.com/documentation/fortnite/fortniteready-assets-best-practices-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Finding slow spots

### [PERF-040] The Spatial Profiler draws numbers on the map
**Fact:** It records memory, draw calls, frame time, actor and entity counts by place while someone plays. A double-click on a spot takes the camera, and in a session the player, there.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/spatial-profiler-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-041] Set the right profile before you judge
**Fact:** The thresholds depend on the profile: Desktop, Console (Gen 8, 9 and Portable), Mobile or Default. Cells show the middle value by default; choose Max Value to find peaks.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/spatial-profiler-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-042] Save a capture before and after a change
**Fact:** Captures can be saved and opened again to compare. A Memory Snapshot is a separate capture.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/spatial-profiler-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-043] Timing Insights shows where frame time goes
**Fact:** It measures time, not memory, in a running session, for the client or the server. Use it when the game stutters.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00), https://dev.epicgames.com/documentation/fortnite/profiling-your-island-with-the-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-044] Verse Insights names the slow function
**Fact:** Before you launch, open Launch Options, switch Use Verse VM on and pick Server as the target. Your Verse functions then appear in the timing view.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-045] Profile on a real phone
**Fact:** Since 43.00 a session on a connected iOS or Android device reports to the same tools. It does not collect data from players.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-046] The Creator Portal shows live performance
**Fact:** Projects > Technical has a Client tab with crashes, hitch rate and missed frames, and a Server tab with frame time, CPU and memory. The server goals are 33.3 ms per frame and 75% of one core.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-047] An agent can profile for you
**Fact:** Through the editor's MCP server an agent can run these tools, explain the result and change assets. Its work can slow the editor and disturb the measurement, so check odd results yourself.
**Source:** https://dev.epicgames.com/documentation/fortnite/profiling-your-island-with-the-uefn-mcp
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-048] Predicted code can switch itself off
**Fact:** `<predicts>` functions run on the device of the player. The network overlay shows whether this is On or Auto-disabled because of performance.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-049] UI that is off the screen costs less
**Fact:** Since 43.10 the game skips work for widgets that are completely off the screen.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Project size

### [PERF-050] Uploads may be 4 GB
**Fact:** The limit for the size of an island upload went from 2 GB to 4 GB in 44.10. This is separate from the 300 MiB memory budget.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-051] Project Size shows three numbers
**Fact:** Last Uploaded, Upload Size and Download Size. The project must be cooked once, for example by launching a session. Refresh the window after each push.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/project-size-tool-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-052] Sort by type, then by package
**Fact:** By Type shows which kind of asset is large, and By Package shows the single files. Show Dependencies shows what comes from outside, such as Fab packs.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/project-size-tool-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-053] The size of a failed upload can be seen
**Fact:** Since 44.10 the tool has a Staged source that reports the last prepared data. Use it when a project is too large to upload.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PERF-054] Metasounds and long audio count too
**Fact:** Audio can be compressed only so far. Length and quality decide the size.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/project-size-tool-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us
