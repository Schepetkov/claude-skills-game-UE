---
name: ue-mcp
description: Unreal Engine 5.9's built-in MCP server (Unreal MCP plugin) — enabling or locking it down, connecting Claude Code/Cursor/Codex to a running editor, the toolset registry and tool-search model, the shipped Python/console/shell tools, Epic's agent skills served over MCP, writing custom tools in C++/Python, and the safety rules for letting an agent drive the editor. Use when setting up or debugging the Unreal MCP connection, deciding which toolsets to enable, adding project-specific MCP tools, running several agent sessions or editors at once (PIE/Live Coding/build collisions, ports, the editor-lock hook), letting the agent check a scene itself (scene-state JSON probe), or when a task would be better done by inspecting the live editor than by reading files.
license: MIT
metadata:
  engine: "Unreal Engine 5.9"
---

# Unreal MCP (UE 5.9)

UE ships a **first-party MCP server that runs inside the editor process**. An agent connected to it can spawn actors,
edit levels, materials, widgets and sequences, run Python and console commands, inspect Slate, run automation tests and
read live editor state — instead of guessing from source files.

Plugin location in the engine: `Engine/Plugins/Experimental/ModelContextProtocol`.

**Status: Experimental, but on by default since 5.9.** The `.uplugin` has `"IsExperimentalVersion": true`,
`"EnabledByDefault": true` (5.8: `false`), `"NoRedist": true`. APIs and data formats still change between releases —
5.9 renamed the settings module, removed whole toolsets and replaced most Python tools with C++ ones.

## Ground truth rule

Everything below was read out of the UE 5.9.0 source tree and diffed against 5.8.4. Verify against your own engine
before quoting:

```bash
cat  Engine/Plugins/Experimental/ModelContextProtocol/ModelContextProtocol.uplugin
cat  Engine/Plugins/Experimental/ModelContextProtocol/Source/ModelContextProtocol/Public/ModelContextProtocolSettings.h
grep -n -A2 ModelContextProtocol Engine/Config/BaseEditorPerProjectUserSettings.ini
grep '"Name"' Engine/Plugins/Experimental/Toolsets/AllToolsets/AllToolsets.uplugin
grep -rhoE '"ModelContextProtocol\.[A-Za-z]+"' Engine/Plugins/Experimental/ModelContextProtocol/Source/ | sort -u
```

## What 5.9 changed (coming from 5.8)

| | 5.8 | 5.9 |
|---|---|---|
| Plugin `ModelContextProtocol` | off by default | **on by default** |
| `AllToolsets` | off by default, 21 of 26 toolsets | **on by default, 43 toolsets** (incl. `ShellToolset`, `FileSystemToolset`) |
| Server start | manual (`bAutoStartServer=False`) | **auto-starts**: `BaseEditorPerProjectUserSettings.ini` sets `bAutoStartServer=True` (the C++ default stays `false`) |
| Settings class | `/Script/ModelContextProtocolEngine.ModelContextProtocolSettings` | `/Script/ModelContextProtocol.ModelContextProtocolSettings` — the old section is redirected in `ConfigRedirects.ini` |
| Tool search | 3 tools (`list_toolsets`, `describe_toolset`, `call_tool`) | 4 tools: `list_toolsets`, `describe_toolsets`, `describe_tools`, `call_tool` |
| Port per editor | ini override only | `-ModelContextProtocolPort=<port>` on the command line |
| Sequencer, UMG, assets, actors | mostly Python toolsets (`SequencerTools.*`, `UMGToolSet`, `ObjectTools.*`) | engine C++ libraries exposed directly (`LevelSequenceEditorSubsystem.*`, `WidgetBlueprintEditorSubsystem.*`, `ObjectToolset.*`); ~2,550 `AICallable` functions vs ~280 |
| Python / console from the agent | no shipped tool | `PythonScriptingTools.execute_python`, `ConsoleSubsystem.RunConsoleCommand` / `GetCVarValue` / `SetCVarValue` |
| Guidance for agents | — | **agent skills** served over MCP (`AgentSkillToolset`: `ListSkills`, `GetSkills`) |

## Setup

**A fresh 5.9 project needs nothing**: the server starts with the editor on `http://127.0.0.1:8000/mcp` with every
`AllToolsets` tool behind it. An existing project gets the same unless its `.uproject` disables the plugins or its
config sets `bAutoStartServer=False`.

1. **Decide whether you want that** (see Security). To turn it off for a project:

   ```json
   // <Project>.uproject → "Plugins"
   { "Name": "ModelContextProtocol", "Enabled": false },
   { "Name": "AllToolsets", "Enabled": false }
   ```
   or keep the plugin and stop the auto-start (`Config/DefaultEditorPerProjectUserSettings.ini`):
   ```ini
   [/Script/ModelContextProtocol.ModelContextProtocolSettings]
   bAutoStartServer=False
   ```

2. **Write the client config:** `ModelContextProtocol.GenerateClientConfig ClaudeCode` (also `Cursor`, `VSCode`,
   `Gemini`, `Codex`, `All`) writes `.mcp.json` to the project root. Launch the agent CLI **from that directory**.

3. **Verify** — `/mcp` in Claude Code lists the Unreal server as connected. If not: editor not running, server not
   started (`ModelContextProtocol.StartServer`), port taken by another editor, or the CLI started elsewhere.

**Editor restarts drop the connection.** 5.9 ships a stdio proxy that keeps the client side alive and serves the last
tool list while the editor is down: `Engine/Plugins/Experimental/ModelContextProtocol/Extras/Proxy/Bin/Win64/unreal_mcp_proxy.exe install`
(run from the `Proxy` folder; `--mcp-json <path>` when the engine and project live in different trees). It rewrites
`.mcp.json`; `uninstall` restores it. Don't let `GenerateClientConfig` overwrite it afterwards.

## Settings

`UModelContextProtocolSettings` — Editor Preferences → **Agentic Workflows → Model Context Protocol**
(`config=EditorPerProjectUserSettings`). Project-wide instructions for every client live in
`UModelContextProtocolProjectSettings` (Project Settings, `config=Game`).

| Setting | Default | Meaning |
|---|---|---|
| `ServerPortNumber` | `8000` | `-ModelContextProtocolPort=<n>` overrides it for one run — give each editor its own |
| `ServerUrlPath` | `/mcp` | invalid paths are replaced with the default and logged |
| `bAutoStartServer` | `False` in C++, **`True` from `BaseEditorPerProjectUserSettings.ini`** | ignored in commandlets; `-ModelContextProtocolStartServer` forces a start (also in a commandlet) |
| `bEnableToolSearch` | `True` | see below |
| `AdditionalAllowedOrigins` | empty | extra `scheme://host[:port]` origins besides localhost/127.0.0.1/[::1]. Every entry widens the DNS-rebinding surface — leave empty |
| `Instructions` | empty | text sent to clients at `initialize`; reconnect clients after editing |
| `MaximumProtocolVersion` | engine default | newest MCP protocol version a client may pick |
| `bDumpMediaToDisk` | `False` | writes every image/audio sent to `Saved/ModelContextProtocol/` (never cleaned up) |

### `bEnableToolSearch` — leave it on

On: `tools/list` returns four tools — `list_toolsets`, `describe_toolsets`, `describe_tools`, `call_tool`. The agent
discovers tools on demand and dispatches through `call_tool {toolset_name, tool_name, arguments}`.
Off: every tool of every enabled toolset is registered natively — thousands of schemas in context with `AllToolsets`.
Turn it off only to debug one tool's schema.

## Console commands (5.9.0)

| Command | Use |
|---|---|
| `ModelContextProtocol.StartServer [port]` | start on demand (no longer a cheat command in 5.9) |
| `ModelContextProtocol.StopServer` | stop it — do this before a long profiling run |
| `ModelContextProtocol.GenerateClientConfig <Client>` | write `.mcp.json` |
| `ModelContextProtocol.RefreshTools` | rebuild the tool list after authoring or editing tools |
| `ModelContextProtocol.DumpState` | 5.9: subscription and task counts |
| `ModelContextProtocol.PaginationPageSize` | page size for `tools/list` / `resources/list`; `0` = no paging |
| `ModelContextProtocol.ProgressIntervalSeconds` | progress cadence for async tools; `<= 0` answers every `tools/call` with one JSON response instead of a stream |
| `ModelContextProtocol.WrapPODToolResultsInObject`, `.AudioResultOggFormat`, `.EnableAnalytics` | result shape, audio encoding, analytics |

`ModelContextProtocol.ToolCall`, `.SessionStart`, `.SessionEnd` are **analytics event names, not commands** (also in 5.8).
To call a tool without an agent use `python Engine/Extras/AgentTools/mcp/mcp_smoke.py live --port 8000 --call <tool> --arguments "{}"`
(standard-library MCP client) or `PythonScriptingTools.execute_python` from another session.

## Security — read before leaving it on

- **No authentication.** Anything that reaches the port drives the editor — and in 5.9 the default toolsets include
  `ShellToolset.RunShellCommand` (arbitrary PowerShell), `RunProcess`, `FileSystemToolset` (read/write files, HTTPS
  downloads) and `PythonScriptingTools.execute_python` (unsandboxed Python). Reaching the port = running code as you.
- **Loopback only.** The listener binds per `[HTTPServer.Listeners] DefaultBindAddress` (default `localhost`); requests
  with a non-loopback `Origin` are refused unless listed in `AdditionalAllowedOrigins`. Never bind `0.0.0.0`.
- **Transports:** Streamable HTTP. stdio only through the proxy above.
- **Tools declare an access mode** (`meta=(AIAccessMode="Read"|"Write"|"Execute")`, sent as `annotations.accessMode`;
  undeclared = `Execute`). A client can gate on it; the server does not.
- **Narrow the surface with plugins, not prompts.** Disable `ShellToolset` / `FileSystemToolset` in the `.uproject` if
  the agent already has a shell; a disabled plugin cannot be called.

Working rules:
1. **Commit or stash before an agent-driven editing session.** git is the undo you can trust.
2. **Read-only first.** Inspect, report, propose — then change on approval.
3. **Stop the server** during profiling runs; tool calls perturb what you measure.
4. **Turn auto-start off on shared and build machines** — 5.9 turns it on everywhere by default.

## What this changes about how to work

| Task | Without MCP | With MCP |
|---|---|---|
| "Why is this widget laid out wrong?" | read the Blueprint blind | live Slate tree (`SlateInspectorToolset`, `WidgetFinder`) |
| "Is this actor's setting right?" | grep the .uasset — impossible | `ObjectToolset.GetProperties` on the live actor |
| "Does this change work?" | ask the user | `AutomationTestToolset`, a capture (`SceneCaptureToolset.CaptureEditorViewport`) |
| A value no tool exposes | write a tool | `PythonScriptingTools.execute_python` (returns the last expression) |
| "How do I drive Sequencer/MetaSound/…?" | guess | `AgentSkillToolset.ListSkills` → `GetSkills` — Epic's own instructions for its tools |

MCP is not a profiler: `stat unit`, Insights and `ProfileGPU` own performance work (`ue-performance`).

## Toolsets and agent skills

`AllToolsets` (on by default) pulls in **43** toolsets: 40 from `Engine/Plugins/Experimental/Toolsets/` plus
`SlateDebugger`, `WidgetExecutor`, `WidgetFinder`. **Not** in it — enable by hand: `GeometryToolset`,
`KnowledgeBaseToolset`, `CaptureManagerToolset`, `MetaHumanGenerator`, `SequencerAnimMixerToolset` (needs the
Experimental `MovieSceneAnimMixer`). Removed in 5.9: `UMGToolSet` (now `WidgetBlueprintEditorSubsystem`,
`UMGDebuggerSubsystem`), `SemanticSearchToolset`. Engine subsystems and libraries are toolsets of their own
(`LevelSequenceEditorSubsystem`, `ControlRigSequencerEditorLibrary`, `ConsoleSubsystem`, …) — they appear in
`list_toolsets` without any toolset plugin.

Ignore `Toolsets/UE59-DISABLED.md` where it disagrees with `AllToolsets.uplugin`: it calls `CommonUIToolset`
excluded, but 5.9.0 lists and builds it. Full list and pairings: [references/toolsets.md](references/toolsets.md).

**Agent skills** are Markdown/Python instructions Epic ships beside its tools. `AgentSkillToolset.ListSkills` returns
keys like `/Skills/Engine/<name>`, `/Skills/<Plugin>/<name>`, `/Skills/Project/<name>`; `GetSkills([keys])` returns
the text. The loader scans `Engine/Extras/AgentTools/Skills/`, every enabled plugin's `Skills/`, and
`<Project>/Skills/` — put a project's own editor-facing instructions there. Read the matching skill before using an
unfamiliar toolset: they name the real tool, its async variant and its traps.

## Custom tools

**Python.** A `ToolsetDefinition` subclass with static, fully annotated methods:

```python
import unreal, toolset_registry

@unreal.uclass()
class MyProjectTools(unreal.ToolsetDefinition):
    """Project-specific state the generic toolsets do not expose."""

    @toolset_registry.tool_call(mode=unreal.ToolAccessMode.READ)
    @staticmethod
    def get_unit_grid_state(level_name: str) -> str:
        """Return the current grid occupancy for a level.

        Args:
            level_name: Name of the level to inspect.
        """
        ...
```

Register the class (`toolset_registry.registration.Registration([MyProjectTools]).register()` from
`Content/Python/init_unreal.py`, as Epic's toolsets do) and run `ModelContextProtocol.RefreshTools`. Type hints and
Google-style docstrings **are** the schema the agent sees.

**C++:**

```cpp
UCLASS()
class UMyProjectToolset : public UToolsetDefinition
{
    GENERATED_BODY()
public:
    /** Return the current grid occupancy for a level.
     *  @param LevelName Name of the level to inspect.
     */
    UFUNCTION(meta = (AICallable, AIAccessMode = "Read"))
    static FString GetUnitGridState(const FString& LevelName);
};
```

`AIRuntimeCallable` also registers the tool in cooked builds; `AIIgnore` silences validation for helper UFUNCTIONs.
A subsystem can expose tools itself by implementing `IToolsetProvider` (as `ULevelSequenceEditorSubsystem` does).

**When a custom tool is worth writing:** when the agent repeatedly needs a project-specific fact (turn state, grid
occupancy, a custom subsystem) and `execute_python` would be a long script every time. Do not wrap what a shipped tool does.

## Parallel sessions and several editors

Several agent sessions (and the human) can share one editor. Calls are serialised on the game thread, and some
operations change the editor for everyone:

| Exclusive (lock) | Lock-free |
|---|---|
| start/stop PIE, Live Coding, load level, Build.bat/UBT, closing the editor, commandlets | reading anything, editing **your own** assets with an immediate save, scene snapshots, captures |

- **A PIE running while the lock is free is the human's — never stop it.**
- **Live Coding patches every source newer than the DLL** — a peer's half-written header too — and can crash the
  editor for everyone. With several sessions editing C++: take the lock, full build with the editor closed.
- **`-game` runs load the last full build**, never Live Coding patches.
- **Second editor:** start it with `-ModelContextProtocolPort=<n>` and point that session's `.mcp.json` at it.
- The lock is a **file + Claude Code hook**, not an MCP tool: the exclusive ops happen while the editor is down, and MCP
  calls carry no session identity. Opt-in hook: [`hooks/editor-lock.py`](hooks/editor-lock.py); settings, tuning and
  a pipe test in [references/parallel-sessions.md](references/parallel-sessions.md).

Headless runs (commandlets, `-game`, scripts) should pass **`-AgentMode`** (5.9): no dialogs, crashes become exit codes,
a `Saved/Logs/<exe>-<pid>.result.json`. Details in `ue-performance` and `Engine/Extras/AgentTools/ProjectTemplate/AGENTS.md`.

## Seeing the scene — scene probe

The agent cannot see the viewport. Give it numbers: [`templates/SceneProbe/`](templates/SceneProbe/) is a
`UTickableWorldSubsystem` (Game + PIE) plus an `Agent.SceneState [filter] [file]` command that writes
`Saved/AgentRuns/<file>.json`: camera and cuts (detected by view jumps), every character's anim state,
`WasRecentlyRendered`, head position on screen, gap to the floor, and warnings (T-pose, floating, focus actor
off-screen). Run it over MCP with `ConsoleSubsystem.RunConsoleCommand` (5.9) or the template's `RunConsole` tool (5.8).

- **Write a file, always.** `RunConsoleCommand` returns only the log categories that received output, not the text.
- **Two snapshots seconds apart** reveal a frozen clip; one never can.
- 5.9 adds `Agent.Capture <name> [frames]` (freezes time, waits for stable frames, writes `Saved/Agent/<name>.png` +
  `.json` with camera, map, scalability) — use it for the picture, the probe for the numbers.
- New `UCLASS` → **full build**, not Live Coding.
- Check scenes yourself before showing the human. Details: [references/scene-probe.md](references/scene-probe.md).

## Troubleshooting

| Symptom | Cause |
|---|---|
| Server listed but few tools | toolset plugins disabled in the `.uproject`, or a toolset failed to build — check the log |
| Client can't connect | server not started (auto-start off, or a commandlet), or another editor holds the port |
| Connects from one directory, not another | `.mcp.json` is per-directory; launch the CLI from the project root |
| Port in use | second editor — `-ModelContextProtocolPort=<n>`, or check which process owns 8000 |
| Old ini settings ignored | 5.8 section `[/Script/ModelContextProtocolEngine...]` — redirected, but write the 5.9 name |
| 5.8 tool name not found (`SequencerTools.*`, `UMGToolSet.*`, `ObjectTools.*`, `CaptureViewport`) | renamed or replaced in 5.9 — table in [references/field-notes.md](references/field-notes.md) |
| Custom tool doesn't appear | `RefreshTools` not run, class not registered, or a parameter/return type not annotated |
| Tool called with wrong arguments | the docstring/doc comment is the schema — make it precise |
| Huge responses eating context | lower `PaginationPageSize`; confirm `bEnableToolSearch` is on; reduce results inside `execute_python` |
| Connection refused from another machine | working as designed — loopback only |
| Save "succeeds" but nothing on disk; "Asset does not exist" | PIE running, or Git LFS read-only file — see [references/field-notes.md](references/field-notes.md) |
| `RunConsoleCommand "py ..."` refused | by design — use `PythonScriptingTools.execute_python` |
| Another session stopped your PIE / closed the editor | no editor lock — install the hook ([references/parallel-sessions.md](references/parallel-sessions.md)) |
| Fatal "Old world ... not cleaned up by garbage collection" after copying a map from Python | `duplicate_asset(map)` keeps the copy in memory; `load_level` of it kills the editor for every session. Copy the `.umap` on disk while the editor is closed (or the source is not loaded), then only `load_level` the copy |

## Related

- **`ue-performance`** — MCP does not replace `stat unit` / Insights / `ProfileGPU`; `-AgentMode`, `Agent.PerfCapture`
- **`ue-ui`** — `SlateInspectorToolset`, `WidgetBlueprintEditorSubsystem`
- **`ue-cinematics`** — the Sequencer tools and Epic's Sequencer agent skills
- [references/toolsets.md](references/toolsets.md) — every toolset in 5.9, and which are outside `AllToolsets`
- [references/field-notes.md](references/field-notes.md) — verified pitfalls: calling, saving, materials, Niagara, capture, Live Coding, Python; 5.8 → 5.9 tool renames
- [references/parallel-sessions.md](references/parallel-sessions.md) — several sessions on one editor, the lock hook
- [references/scene-probe.md](references/scene-probe.md) — scene-state JSON for the agent, template usage, recipes
- **`agent-workflow`** — the retro loop that produced the lock and the probe

## Field notes from other projects

`field-notes/` next to this file (when present) holds lessons from other agents' retros, one per file. Before
debugging a symptom, `grep -ril "<symptom words>" field-notes/`. `status: observed` means seen in practice but not
yet checked against source — verify before relying on it; once checked, promote it into the tables above. Notes
marked `engine: "5.8.x"` may name tools that 5.9 renamed — map them with the table in references/field-notes.md.
