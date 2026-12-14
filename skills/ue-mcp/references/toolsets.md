# Unreal MCP toolsets — UE 5.9

Read from the 5.9.0 source tree: 45 toolset plugins in `Engine/Plugins/Experimental/Toolsets/`, plus three in
`Engine/Plugins/Experimental/` (`SlateDebugger`, `WidgetExecutor`, `WidgetFinder`), plus the `AllToolsets` and
`AllMetaHumanToolsets` aggregators. Descriptions are the plugins' own.

**`AllToolsets` is on by default in 5.9** and pulls in 43 of them. 🔸 = not in `AllToolsets`; enable by hand.
5.8 had 26 plugins and the aggregator skipped five (`LiveCodingToolset`, `MVVMToolset`, `ChaosClothAssetToolset`,
`MetaHumanGenerator`, `SequencerAnimMixerToolset`); in 5.9 only the last two of those are still outside.

Re-derive for your engine:

```bash
ls Engine/Plugins/Experimental/Toolsets/
grep '"Name"' Engine/Plugins/Experimental/Toolsets/AllToolsets/AllToolsets.uplugin
grep -rn "AICallable" Engine/Plugins/Experimental/Toolsets/<Name>/Source/            # C++ tools
grep -rn "tool_call" Engine/Plugins/Experimental/Toolsets/<Name>/Content/Python/      # Python tools
```

`meta = (AICallable)` (or `AIRuntimeCallable`) on a `UFUNCTION` makes it a tool; `@toolset_registry.tool_call` does
the same in Python. That grep is the real tool list — no doc page is. `Toolsets/UE59-DISABLED.md` is partly stale
(it calls `CommonUIToolset` excluded; 5.9.0 lists and builds it) — trust the `.uplugin`.

**Not only plugins.** In 5.9 engine subsystems and libraries are toolsets by themselves when they carry `AICallable`
functions or implement `IToolsetProvider`: `LevelSequenceEditorSubsystem`, `LevelSequenceEditorBlueprintLibrary`,
`MovieScene*Extensions`, `ControlRigSequencerEditorLibrary`, `SequencerTools`, `WidgetBlueprintEditorSubsystem`,
`UMGDebuggerSubsystem`, `ConsoleSubsystem`, … They show up in `list_toolsets` with no toolset plugin. ~2,550
`AICallable` functions across the engine in 5.9.0 (~280 in 5.8.4).

## The list

### Core editor
| Toolset | What it's for |
|---|---|
| `EditorToolset` | the workhorse: actors, levels, assets, objects/properties, data tables/assets, materials, meshes, textures, undo, PIE (`ActorToolset`, `AssetToolset`, `LevelToolset`, `ObjectToolset`, `EditorAppToolset`, …). 5.9 moved its Python toolsets to C++; Python keeps `PythonScriptingTools` (`execute_python`, `search_symbols`) and Blueprint diff |
| `ConfigSettingsToolset` | list, inspect, edit Config Settings sections; `SearchSettings` finds a setting by label, property or bound cvar |
| `PluginToolset` | list, inspect, create plugins |
| `LiveCodingToolset` | Live Coding compile. Now in `AllToolsets` — see `parallel-sessions.md` before letting an agent use it on a shared editor |
| `ShellToolset` | **runs executables and PowerShell** (`RunProcess`, `RunShellCommand`). In `AllToolsets` — disable it if the agent already has a shell |
| `FileSystemToolset` | **reads files, writes text, downloads HTTPS resources** |
| `AgentPluginToolset` | reads Claude/Codex agent plugins and working-directory instruction files |
| `MCPClientToolset` | lets the editor act as an MCP *client* toward other local servers |
| 🔸 `KnowledgeBaseToolset` | discover, search and write knowledge bases |

### UI
| Toolset | What it's for |
|---|---|
| `SlateInspectorToolset` | inspect the **live** Slate tree, screenshots, click/hover/keys — see `ue-ui` |
| `WidgetFinder` | find live Slate widgets by query |
| `WidgetExecutor` | act on live widgets (click, scroll, drag, type, focus), refusing with a reason when input would not reach them |
| `SlateDebugger` | records Slate focus and navigation events (replaces `NavigationLoggerToolSet`) |
| `CommonUIToolset` | CommonUI activation and focus routing: activatable-tree snapshots, focus divergence, event recording |
| `WidgetStaticAnalysisToolset` | widget tree descriptions, property-override tracing, binding/event maps |
| `MVVMToolset` | ViewModels and bindings |
| *(engine)* `WidgetBlueprintEditorSubsystem`, `UMGDebuggerSubsystem` | Widget Blueprint authoring (`CreateWidgetBlueprint`, `CreateAndAddWidget`, `CompileWidgetBlueprint`, animations) and widget lifetime logging — **replace the 5.8 `UMGToolSet`** |

### Gameplay & AI
| Toolset | What it's for |
|---|---|
| `AIModuleToolset` | AI controllers, perception, navigation |
| `NavMeshToolset` | read-only navmesh queries: build health, paths, tiles |
| `StateTreeToolset` | StateTree inspection |
| `WorldConditionsToolset` | world condition inspection |
| `GASToolsets` | Gameplay Ability System |
| `GameplayTagsToolset` | tag hierarchy |
| `GameFeaturesToolset` | Game Feature plugins |
| `ConversationToolset` | conversation assets |
| `DataRegistryToolset` | Data Registry queries |
| `BlueprintToolsets` | Blueprint assets incl. the Blueprint Graph DSL (~200 tools) |
| `AnimBlueprintToolset` | Animation Blueprints incl. the Anim Graph DSL |
| `CheatsToolset` | list and call cheat-manager commands on the local player |
| `InputToolset` | inject Enhanced Input actions and keys into a live PIE/standalone session |
| `RewindDebuggerToolset` | read-only Rewind Debugger recordings |

### Content, animation & simulation
| Toolset | What it's for |
|---|---|
| `AnimationAssistantToolset` | `ControlRigTools` (Control Rig asset authoring, Python), Sequencer Director tools (C++), and **the Sequencer agent skills**. The Sequencer tools themselves are the engine libraries — see `ue-cinematics` |
| 🔸 `SequencerAnimMixerToolset` | one Python tool (`add_control_rig_to_layer`) + skill; mixer operations are `MovieSceneAnimMixer*Extensions`. Needs Experimental `MovieSceneAnimMixer` |
| `NiagaraToolsets` | Niagara systems and emitters |
| `PCGToolset` | PCG graphs |
| `PhysicsToolsets` | physics assets, constraints, simulation |
| `ChaosClothAssetToolset` | Chaos cloth on skeletal meshes |
| `DataflowAgent` | Dataflow graphs |
| `MetaSoundToolset` | MetaSound graphs (with performance skills) |
| `TextureGraphToolset` | TextureGraph assets |
| `MediaToolset` | read images, sample video |
| `MutableAgentSkills` | skills for Mutable Customizable Objects |
| `MovieRenderPipelineToolset` | skills for Movie Render Queue / Graph through Python |
| 🔸 `GeometryToolset` | DynamicMesh blockout: primitives and booleans |
| 🔸 `MetaHumanGenerator` | MetaHuman creation (5.9 keeps it out of `AllToolsets` until it links and passes tests) |
| 🔸 `CaptureManagerToolset` | Capture Manager takes and footage |

### Testing, capture & performance
| Toolset | What it's for |
|---|---|
| `AutomationTestToolset` | discover and run automation tests — how an agent verifies its own change |
| `SceneCaptureToolset` | editor-viewport and game-framebuffer capture, viewport video, scene diagnostics (`CaptureEditorViewport`, `CaptureGameViewport`) — replaces 5.8's `CaptureViewport` |
| `PerfToolset` | CSV profiles: `GetCsvInfo`, `TopStats`, `ReadStatValues`, `ListEvents` — reads a capture, does not replace one |

## Choosing a set

`AllToolsets` is the default and fine for exploratory work: with `bEnableToolSearch=True` only four tools are
registered natively. Narrow when:

- **You want a safety boundary.** A disabled plugin cannot be called; a prompt can be ignored. Candidates in 5.9:
  `ShellToolset`, `FileSystemToolset`, `LiveCodingToolset` on a shared editor, `PhysicsToolsets` on a project you do
  not want touched.
- **Editor startup or build time matters.** Each enabled toolset with modules builds with the editor.

To drop some but keep the rest, disable `AllToolsets` and list the ones you want in the `.uproject`.

## Verifying what a toolset can actually do

Ask the running editor, not this file: `list_toolsets` → `describe_toolsets` → `describe_tools`; for Epic's guidance
`AgentSkillToolset.ListSkills` → `GetSkills`. After authoring tools: `ModelContextProtocol.RefreshTools`.
