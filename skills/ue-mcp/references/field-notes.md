# Unreal MCP — field notes (seen in UE 5.8.x on a live project; tool names mapped to 5.9 below)

Things the tool schemas do not tell you. Each one cost at least one lost cycle in production use. The notes were
written against 5.8 tool names; the behaviour underneath (saving, PIE, LFS, capture limits) is engine behaviour and
still applies unless a line says otherwise.

## 5.8 → 5.9 tool names

5.9 replaced most Python toolsets with C++ ones and exposed engine libraries directly. Verified in 5.9.0 source;
check `describe_tools` for exact parameter names.

| 5.8 | 5.9 |
|---|---|
| `ObjectTools.get_properties` / `set_properties` / `list_properties` | `ObjectToolset.GetProperties` / `SetProperties(Instance, Values, bOverrideUnchangedValues)` / `ListProperties` (`Values` is still a JSON string) |
| `AssetTools.save_assets [...]`, `is_dirty` | `AssetToolset.SaveAsset(AssetPath)`, `IsDirty`; `LevelToolset.SaveCurrentLevel`, `SaveActor` |
| `ActorTools.set_actor_transform` | `ActorToolset.SetActorTransform` |
| `DataTableTools.set_rows` | `DataTableToolset.SetRows` |
| `EditorAppToolset.CaptureViewport` | removed — `SceneCaptureToolset.CaptureEditorViewport` / `CaptureGameViewport` / `Capture` |
| `UMGToolSet.CreateWidgetBlueprint`, `AddWidget`, `CompileWidgetBlueprint`, `GetWidgets` | `WidgetBlueprintEditorSubsystem.CreateWidgetBlueprint`, `CreateAndAddWidget`, `CompileWidgetBlueprint`, `GetWidgets` (`UMGToolSet` plugin removed) |
| `SemanticSearchToolset` | removed |
| `SequencerTools.*`, `SequencerKeyframingTools.*`, `SequencerControlRigTools.*`, … (Python) | engine libraries — see `ue-cinematics` references/engine-api.md §1 |
| Python toolsets `scene`, `asset`, `actor`, `object`, `material` under `editor_toolset/toolsets/*.py` | gone; C++ classes in `EditorToolset/Source/EditorToolset/Private/*Toolset.h`. Python left: `PythonScriptingTools` |
| no console/Python tool — write a `RunConsole` | `ConsoleSubsystem.RunConsoleCommand` (refuses `py`, returns only log category names), `GetCVarValue`, `SetCVarValue`, `SearchCVars`; `PythonScriptingTools.execute_python` (returns the last expression's value; call `read_me` first) |
| `describe_toolset` | `describe_toolsets` + `describe_tools` |

## Calling tools

- `call_tool` takes `toolset_name` (from `list_toolsets`), `tool_name` **without** the prefix, and `arguments` (an object).
- Object refs are full object paths (`/Game/X/A.A`, `/Game/Map.Map:PersistentLevel.Actor_0`); a package path is rejected.
- `ObjectTools.set_properties`: `values` is a **JSON string**, not an object (an object silently returns False). Keys are
  lowerCamelCase (`list_properties` gives the schema). Several keys may apply only partly and still return true — read back.
  `FLinearColor` = `{"r","g","b","a"}`; enums by name; a `SizeBox` override needs `bOverride_WidthOverride: true` too.
- `get/set_properties` on a **Blueprint asset path operates on its CDO** (`Default__X_C`); the `UBlueprint` object itself
  (bindings, animations) is not reachable from shipped toolsets — write a project tool.
- A `TMap` in a DataAsset is written **whole**: a partial map does not add keys.
- Over a raw JSON-RPC client every parameter is required, defaults included (`CaptureViewport` wants `captureTransform`,
  all six `annotations` fields and `bShowUI`). Session id = `Mcp-Session-Id` header of `initialize`.
- Tool names and args: 5.8 — grep `def ` in `EditorToolset/Content/Python/editor_toolset/toolsets/*.py`; 5.9 — grep
  `AICallable` in `EditorToolset/Source/EditorToolset/Private/*Toolset.h`, or `describe_tools`.
- 5.8 only: the Python toolsets (`scene`, `asset`, `actor`, `object`, `material`…) appear only with `PythonScriptPlugin`
  enabled. Transforms there are `location` / `rotation{pitch,yaw,roll}` / `scale`; a quaternion is accepted and ignored;
  `set_actor_transform` with one field resets the others (not re-checked on the 5.9 C++ `SetActorTransform`).

## Saving

- During PIE, `AssetTools.save_assets` / `is_dirty` answer **"Asset does not exist"** — StopPIE first.
- An explicit path of a new or freshly moved asset may also answer "does not exist"; `save_assets []` saves everything
  dirty — including a dirty map (check `git status` after).
- **Git LFS `lockable` files are read-only after commit**: `save_assets` silently "succeeds" and writes nothing.
  `git lfs lock` (or `chmod u+w`) first, then verify the bytes on disk (timestamp, a string you wrote).
  `EditorLoadingAndSavingUtils.save_map` on such a map instead opens a modal "Unable to save package … read-only":
  the game thread blocks, every MCP call times out, and a script that deletes/recreates assets fails half-way
  (`create_asset` returns None). Before a rebuild script, lock every file it rewrites (`git lfs lock` per file), and
  check for a modal by listing the editor process's visible windows (title "Message").
- In a shared editor, save right after a recompile — a peer closing the editor takes in-memory edits with it.
- `AssetTools.delete` on a loaded asset drops it from the registry but the file stays locked on disk until the editor exits.
- `TextureTools.import_file` onto an existing name answers "already exists" but **does** reimport the file; the live
  texture shows old pixels until an editor restart. `StaticMeshTools.import_file` onto an existing name returns the old asset.
- `AssetTools.duplicate` returns False for engine materials (and sometimes your own): use a commandlet
  `EditorAssetLibrary.duplicate_asset`, or a parameter with a neutral default in the shared material.
- Creating an asset during PIE pops a modal "Overwrite Existing Object" and freezes the game thread.

## Materials

- `MaterialTools.delete_expression` asserts `!IsRooted()` and kills the editor — disconnect, never delete nodes.
- Custom node `Inputs`: resize first with N copies of the default element (as `get_properties` returns it), then a
  second call with the real names. `auto` is a reserved word as an input name (material falls back to default, black).
- Run `recompile` as its own call: a Custom-node recompile can pass the client timeout and orphan a half-applied script.
- New material for skeletal meshes / Niagara: set `bUsedWithSkeletalMesh` / `bUsedWithNiagara*` at creation, otherwise
  "missing usage flag — Default Material will be used in game".

## Niagara toolset

- Every `NiagaraToolset_System.*` call builds a system view model and never frees it (~50 MB per call). Save after
  each emitter, restart the editor between batches of 2–3 systems, watch the process working set.
- The Cascade converter can leave every emitter disabled (`bIsEnabled: false`) — check `GetEmitterSummary` right away.
- `AssetTools.get_dependencies` takes `asset_path` (with `path` the output is empty and looks "clean").
- A component that cached the system by id keeps playing the old one after you swap it in data — restart PIE.
- New system from an existing one: `CreateNiagaraSystem {templateSystem}` copies it (the original stays untouched).
  Script names in stack refs are `ENiagaraScriptUsage` values: `ParticleSpawnScript`, `ParticleUpdateScript`,
  `EmitterUpdateScript`; a dynamic input's child is `inputNameStack: ["Sprite Size", "Value", "Minimum"]`.
  `GetDynamicInputChain` shows the real numbers hidden behind RandomRange / Multiply inputs.
  **The copy keeps every module of the template**, including tints: a template's update `Color` module with a
  `Scale Color` multiplier turned new white rain orange. After copying, walk the update script's inputs
  (`Scale Color` → 1,1,1, the `Color` input itself) — not only the spawn values you meant to change.
- A GPU emitter with `CalculateBoundsMode: Dynamic` has no real bounds; for a small ambient effect set `CPUSim` +
  `Fixed` bounds. Renderer `MinCameraDistance` (often 300 in templates) culls everything closer than 3 m.
- **Niagara does not simulate in the editor world** (game time stays 0, a capture there shows nothing or frozen spawn
  positions). Judge particles only in PIE.
- Material for Niagara sprites: `ParticleColor`'s main output is float3 — alpha comes from its `A` pin. `PC.a` in a
  Custom node fails to compile and the renderer silently uses the default lit material (black squares in an unlit
  scene). After a material edit grep the log for `Failed to compile Material`.

## Editor process and capture

- `Start-Process UnrealEditor.exe` opens the window minimized or larger than the work area: `ShowWindow(h, 3)` (maximize)
  and compare `GetWindowRect` with the screen. Before any Slate screenshot check `IsIconic` — a capture of a minimized
  window returned an empty PNG, the second one crashed the render thread (`RHIReadSurfaceData`).
  A **minimized editor also freezes PIE time**: `get_game_time_in_seconds` stays 0 and nothing animates, while MCP
  calls keep working. Restore it (`ShowWindow(h, 9)`) before any PIE check — "particles/animation broken" may be this.
- Looking at the editor from outside: capture **the editor's own windows** (`PrintWindow` per window handle of the
  editor process), never the whole desktop — the desktop shows whatever else the human has open.
- `CaptureViewport` always renders the **editor** world (no PIE actors, no Niagara). `CaptureEditorImage` caps at 1280 px.
  Full resolution: `SlateInspectorToolset.Screenshot {ref:""}` (or `Observe` + `{ref:"w1"}`); the base64 is inside
  `result.content[].text` as escaped JSON. A Message Log tab or Content Drawer over the viewport ends up in the frame —
  close it via `SlateInspectorToolset.Windows close` / click the level tab.
- `SlateInspectorToolset.Click` by ref works only in the first PIE session of an editor run; drive UI by keyboard focus
  (`PressKey Up/Enter`) instead. `Hover` keeps working.
- After a crash the next launch blocks on an invisible "restore packages" dialog: move `Saved/Autosaves` aside.
- A modal "Save Content" / "Check Out" dialog on `CloseMainWindow` hangs MCP for everyone; save first, then close.
- Port 8000 may belong to another project's editor: check the process **command line** before trusting it. Second editor:
  5.9 — `-ModelContextProtocolPort=8001`; 5.8 —
  `-ini:EditorPerProjectUserSettings:[/Script/ModelContextProtocolEngine.ModelContextProtocolSettings]:ServerPortNumber=8001`.
  In 5.9 every editor auto-starts a server, so a second editor without its own port fails to bind and has no MCP.
  After an editor exits, 8000 frees with a delay — "HttpListener unable to bind" means wait for it.
- Any running editor of the same engine holds the Live Coding mutex: `Build.bat … -NoHotReloadFromIDE`.
- **Live Coding:** touching any `.h` (UCLASS or not) → full build with the editor closed. Live Coding patches every source
  newer than the DLL, including other sessions' headers; it keeps function-local statics of the old module; static
  `FAutoConsoleCommand`s in a patched `.cpp` can re-register onto the wrong lambdas. Patches do not survive a restart.
  With a **unity build** even a one-line `.cpp` change is unsafe: the patch recompiles the whole unity blob, so other
  files' file-scope `TAutoConsoleVariable`s are constructed a second time, fail to register and stay null — the next
  PIE crashes in `GetValueOnGameThread` inside a file nobody touched. A full `Build.bat` of a small module takes
  seconds; where this bit twice, deny Live Coding in the editor-lock hook (`UE_EDITOR_DENY=live-coding`).
- `py "<file>"` through a console command resolves a relative path against `Engine/Binaries/Win64`, not the
  project: "Could not load Python file" lands only in the log and the call still returns "ran". Always pass an
  absolute path, and delete the script's output file before the run — a stale one from the previous run reads as success.
- After an editor restart Claude Code's MCP client stays "session expired" until `/mcp` → Reconnect. A raw JSON-RPC
  client technically works, but it bypasses the editor-lock hooks (they watch MCP tool calls) and the harness may
  deny it as a bypass — ask the human for `/mcp` instead of working around it.
- **Preview video of a game world (PIE):** put a dormant `SceneCapture2D` (tagged) into the level beforehand — Python
  cannot spawn into the PIE world (`GameplayStatics` has no deferred spawn there), but finds the PIE copy with
  `get_all_actors_with_tag`. Drive it from a `register_slate_post_tick_callback`, timestamp frames with the game
  time and resample to a fixed fps. A background (unfocused) editor throttles PIE to ~3 fps;
  `bThrottleCPUWhenNotForeground` is not reachable from Python — expect choppy previews or ask for focus.
  Exporting a full-size frame takes longer than a game frame, so even a focused editor gives a slideshow: set
  `GameplayStatics.set_global_time_dilation(world, 0.05)` for the capture (one exported frame ≈ 1/30 s of game time),
  record by game time, and put dilation back to 1 afterwards.
- Copy the player's view into that capture from the **view target actor** (its location, rotation and the cine
  camera's `get_horizontal_field_of_view()`), not from `PlayerCameraManager`. The camera manager reports the
  previous frame's view, so around a `SetViewTarget` the recording shows a black or duplicated frame the player never sees.
- A `CameraActor` with **Auto Activate for Player** in a streamed level takes the player's view the moment its level
  becomes visible, in the middle of whatever your code shows. Clear it on load (`AutoActivateForPlayer` is protected:
  `FindFProperty<FByteProperty>(ACameraActor::StaticClass(), "AutoActivateForPlayer")->SetPropertyValue_InContainer(Cam,
  EAutoReceiveInput::Disabled)`) or re-assert the view target every tick while it matters.
- `ULevelStreaming::SetShouldBeVisible(false)` takes several frames to remove a level. Two scenes sharing one origin
  show through each other for those frames: hide the old one early and wait for `!IsLevelVisible()` before the switch.
- When a launch hangs on the "Restore Packages" dialog (log frozen at frame 0, MCP calls time out),
  `PostMessage(hwnd, WM_CLOSE)` to that window skips the restore and the load continues; `WM_KEYDOWN Escape` does nothing.
  The packages it offered can be your own: toggling sublevel visibility for a capture (`set_level_visibility`) marks
  those levels dirty, so check `Saved/Autosaves/PackageRestoreData.json` before you kill an editor.
- Saving an asset while PIE runs reports success but writes nothing (`The Editor is currently in a play mode`) — save
  after `StopPIE` and check the file on disk.

## Console and Python

- No shipped tool executes console commands. Pattern: a project C++ tool (e.g. `RunConsole(Command)`), which also runs
  Python in the live editor via `py "<file>" <args>`. Exec functions of a PlayerController do not arrive through it —
  call `unreal.SystemLibrary.execute_console_command(world, cmd, pc)` from Python.
- `slomo` through such a tool is unknown in PIE; use `GameplayStatics.set_global_time_dilation` from Python.
- Debug cvars live across PIE sessions until the editor closes — reset them in the same command.
- Level streaming from Python in PIE: `LevelStreaming` has no `set_should_be_visible`; `set_editor_property("should_be_visible", …)`
  is accepted but the world never re-evaluates the level; `LatentActionInfo` cannot be built (its fields are protected),
  so `load_stream_level` / `unload_stream_level` are unusable. For a preview, hide the level's actors
  (`set_actor_hidden_in_game`); for the real thing, C++ `SetShouldBeVisible`.
- Importing a generated grid mesh (OBJ) from Python: the importer mirrors one horizontal axis and flips V, and Nanite
  is on by default — a flat 65×65-vertex grid came back with 282 vertices, so WPO had nothing to bend. Write the OBJ
  pre-compensated (check one corner vertex's position and UV after import) and turn Nanite off with
  `StaticMeshEditorSubsystem.set_nanite_settings(mesh, settings, True)`; `StaticMesh.build()` does not exist.
- Python gotchas: `duplicate_asset` a map + `load_level` = fatal "World Memory Leaks" (use
  `LevelEditorSubsystem.new_level_from_template`); `unreal.Rotator(a,b,c)` is (roll, pitch, yaw); positional
  `unreal.Color(...)` is not RGB — use keywords; unary minus on `unreal.Vector` mutates in place; `set_editor_property(None)`
  does not clear a `TSoftClassPtr`; PowerShell `Set-Content -Encoding utf8` writes a BOM → SyntaxError.
- A live CDO write reaches the next PIE only for `Config` properties; header defaults need a rebuild.
  `UUserWidget::TickFrequency` has no C++ setter — set it on the WBP CDO.

## Shots without the editor

- `-game -csvCaptureFrames=N -ExitAfterCsvProfiling "-csvExecCmds=10:cmd a,450:HighResShot 1"`: commands by frame
  number, comma-separated, arguments with spaces in quotes (`+` is sent literally). `-ExecCmds` fire on frame 1, before
  Nanite/GI settle. `HighResShot` has no UI — `Screenshot showui <name>`. A window capture uses `PrintWindow`, never a
  screen grab (other people's windows).
- Shots in another project's editor: `-ExecCmds="py <script>"` (not `-ExecutePythonScript`, it quits) with
  `bThrottleCPUWhenNotForeground=False`; step a `register_slate_post_tick_callback` state machine only when
  `get_frame_count()` moved.
- Asset thumbnails without an engine: the package embeds a PNG/JPEG (`\x89PNG…IEND`, `FFD8…FFD9` from the end), BGR.

## Building a WBP over UMGToolSet (5.8)

In 5.9 the same operations live on `WidgetBlueprintEditorSubsystem` (`CreateWidgetBlueprint`, `CreateAndAddWidget`,
`CompileWidgetBlueprint`, `GetWidgets`); parameter names changed — read `describe_tools`. The traps below (empty tree,
inherited `BindWidget` fields, Overlay slot alignment, compile before PIE) are UMG behaviour and still apply.

- `UMGToolSet.CreateWidgetBlueprint {folderPath, assetName, parentClass:{refPath:"/Script/<Module>.<Class>"}}` gives an
  **empty tree**: add the root (CanvasPanel/Overlay) with `AddWidget` without `parentWidget`; `BindWidget` fields of the
  C++ parent show up in `GetWidgets` as `bInherited` with `widget: "None"` until added.
- `AddWidget {widgetBlueprint, widgetClass:{refPath}, widgetDisplayName, parentWidget?, childIndex}` returns refPaths of
  widget, slot and parent (the root's slot/parent are the string `"None"`). Canvas slots take
  `LayoutData {offsets, anchors, alignment}` + `bAutoSize` as one JSON. A Button holds one child.
- Brush JSON: `{"drawAs":"RoundedBox","tintColor":{...},"outlineSettings":{cornerRadii,color,width,roundingType}}`;
  font: `{"fontObject":{"refPath":"…Font.Font"},"typefaceFontName":"Default","size":N}`.
- `CompileWidgetBlueprint`, then `save_assets []`. Build the C++ parent first: a rebuilt WBP over an unbuilt parent plus
  someone's `StartPIE` pops a modal "Blueprint Asset Compilation Error" that hangs the game thread and MCP for everyone.
- `DataTableTools.set_rows`: a nested struct is written whole — omitted fields reset to defaults (FTextBlockStyle becomes magenta).
