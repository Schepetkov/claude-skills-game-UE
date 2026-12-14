# Engine API reference: Sequencer, Control Rig, CineCamera, runtime playback (UE 5.9.0 source)

All paths are relative to the engine root `Engine/` (see "Finding the engine source" in SKILL.md).
§1 was rewritten against the 5.9.0 source (2026-12); §2–§6 were read from 5.8.2 source on 2026-10-23 and their
symbols re-checked in 5.9.0. Items marked **UNVERIFIED** were not proven from source.
Abbreviations: `AAT=Plugins/Experimental/Toolsets/AnimationAssistantToolset`, `CRL=ControlRigSequencerEditorLibrary`,
`LSES=LevelSequenceEditorSubsystem`, `LSEBL=LevelSequenceEditorBlueprintLibrary`.

---

## 1. Sequencer over MCP

### 1.0 What 5.9 changed

- **5.8:** `AnimationAssistantToolset` registered eight Python toolsets (`SequencerTools`, `SequencerKeyframingTools`,
  `SequencerControlRigTools`, `ControlRigTools`, `SequencerOutlinerTools`, `SequencerImportExportTools`,
  `SequencerCustomBindingTools`, `SequencerConditionTools`; 339 snake_case tools that wrapped the engine libraries).
- **5.9:** only `ControlRigTools` (44 Python tools, rig-asset authoring: hierarchy, graphs, nodes, pins, variables)
  is left in `$AAT/Content/Python/animation_toolset/toolsets/controlrig.py`. The plugin's C++ module registers
  `SequencerDirectorToolset` (4 tools: `GetOrCreateDirectorBlueprint`, `AddEventKey`, `CreateDynamicBindingResolver`,
  `CreateConditionEndpoint`; `$AAT/Source/AnimationAssistantToolset/Private/SequencerDirectorToolset.h`). Everything
  else is the engine's own scripting API: the toolset registry exposes every loaded class whose functions carry
  `meta=(AICallable)` (`Plugins/Experimental/ToolsetRegistry/Source/ToolsetRegistry/Private/ToolsetRegistry/ManifestBaker.cpp`).
- Tool name = `Provider.Method` (C++ class name without the `U`), arguments camelCase JSON, bools keep the `b`
  (`bSpawnable`). UObject references cross MCP as path strings. Python names differ: `CRL` is
  `unreal.ControlRigSequencerLibrary`, `SequencerToolsFunctionLibrary` is `unreal.SequencerTools`.
- **Failures raise with a reason** (Epic's skill text: "Failures raise with the reason; read it before retrying").
  The 5.8 Python tools caught exceptions and returned the type default (`tool_call_impl.py`).
- Long operations have `...Async` variants (`LSES.OpenLevelSequenceAsync`, `PlayAsync`, `SetPlayheadFrameAsync`,
  `ForceUpdateAsync`, `WaitForEvaluationAsync`, `SetLockCameraCutToViewportAsync`, `CRL.BakeToControlRigFromReferenceAsync`,
  `CRL.ExportAnimSequenceFromSequencerAsync`, …). They run after the next editor-world tick; await them before reading
  a pose or capturing.
- `SequencerAnimMixerToolset` (Experimental, off, outside AllToolsets) shrank to one Python tool,
  `add_control_rig_to_layer`; the mixer itself is driven through `MovieSceneAnimMixer*Extensions` (needs the
  Experimental `MovieSceneAnimMixer` plugin).
- Automation tests moved to `AIAssistant.Toolsets.AnimationToolset.*` (`$AAT/Content/Python/animation_toolset/tests/`,
  `test_native_*.py` exercise the native providers — the best usage examples).

### 1.1 Providers (5.9.0, lines with `AICallable` per header)

| Provider | ≈ tools | What |
|---|---|---|
| `ControlRigSequencerEditorLibrary` (`Plugins/Animation/ControlRig/Source/ControlRigEditor/Public/`) | 238 | CR tracks, control values, keys, spaces, constraints, anim layers, bake/load, FBX, motion-trail-adjacent world transforms |
| `LevelSequenceEditorSubsystem` (`Plugins/MovieScene/LevelSequenceEditor/Source/LevelSequenceEditor/Public/`) | 145 | open/close/play/scrub (async), bindings (`AddActors`, `AddSpawnableFromClass/Instance`, `GetBoundObjectsForBinding`), `CreateCameraBinding`, clipboard, outliner, thumbnails |
| `MovieSceneSectionExtensions` (`Plugins/MovieScene/SequencerScripting/Source/SequencerScripting/Public/ExtensionLibraries/`) | 65 | ranges (`SetRange`, `SplitSection`, `TrimSection`, rows), channels (`GetNumericChannels`, `AddFloatKey`/`AddDoubleKey`, `GetChannelKeys`), `SetSkeletalAnimation`, `SetCameraCutBinding` |
| `MovieSceneSequenceExtensions` (same folder) | 50 | display rate, playback range, bindings, root tracks, folders, marked frames, section groups |
| `LevelSequenceEditorBlueprintLibrary` (LevelSequenceEditor) | 36 | `CreateLevelSequence`, `OpenLevelSequence`, focused-sequence state, selection, playback speed/loop |
| `MovieSceneTrackExtensions`, `…FolderExtensions`, `…BindingExtensions`, `…ConditionExtensions`, `…PropertyTrackExtensions`, `…SectionEasingExtensions`, `…TimeWarpExtensions`, `…BindingTagExtensions`, … | 16, 15, 9, 9, 4, 4, 6, 5, … | track/section structure, property paths, easing, conditions, tags |
| `SequencerToolsFunctionLibrary` (`SequencerScriptingEditor/Public/SequencerTools.h`) | 11 | FBX import/export, `ExportAnimSequence`, anim-sequence links |
| `MovieSceneAnimMixer*Extensions` (Experimental `MovieSceneAnimMixer`) | ~50 | mixer layers, transitions, decorations, root motion, bake |
| `SequencerDirectorToolset`, `ControlRigTools` (`AAT`) | 4, 44 | Director Blueprint events/resolvers; rig-asset authoring |

Recount on your engine: `rg -c AICallable --glob '*.h' Plugins/MovieScene Plugins/Animation/ControlRig`.

### 1.2 Epic's agent skills

`$AAT/Content/Python/animation_toolset/skills/*.py`, registered with `@agent_skill` from `init_unreal.py`, served by
`AgentSkillToolset.ListSkills` / `GetSkills`: `sequencer_core` (start here: lifecycle, time, tracks, property
discovery, verification), `sequencer_bindings`, `sequencer_keyframing`, `sequencer_camera`, `sequencer_control_rig`,
`sequencer_gameplay`, `sequencer_import_export`, `director`, `sequencer_anim_tools` (motion trails, Time Posing).
Points from them that this skill relies on:
- `CreateCameraBinding` adds a camera-cut section but does not extend it to the playback range; its auto-added
  transform section holds zeroed defaults that **override any spawn pose** — key the transform track to place a camera.
- `SetCameraCutBinding(section, cameraBinding, rootSequence)` takes the binding **proxy**, not a GUID; pass
  `rootSequence` in nested sequences. Verify with `ObjectToolset.GetProperties(section, ["cameraBindingId"])`.
- A Camera Cut track blends only with "Can Blend", off by default and **not settable from script**.
- `SetPropertyNameAndPath(track, name, path)` is required or keys land on nothing; struct fields use dot paths
  (`FocusSettings.ManualFocusDistance`), `CurrentAperture` / `CurrentFocalLength` are direct properties.
- Stacked takes in one range need `SetSectionRowIndex`, or the later one shadows the earlier.
- `CRL.MakeControlRigReference(path)` identifies a rig (class `/Script/ControlRig.FKControlRig` or an asset path);
  there is no name-substring matching any more. Layered tracks need a Backwards Solve; FK Control Rig has one.

### 1.3 5.8 tool → 5.9 tool

| 5.8 (Python toolset) | 5.9 (native) |
|---|---|
| `SequencerTools.create_level_sequence` | `LSEBL.CreateLevelSequence(packagePath, assetName)` |
| `SequencerTools.open_sequence` / `close_sequence` / `refresh_sequence` | `LSES.OpenLevelSequenceAsync` / `CloseLevelSequenceAsync` / `RefreshCurrentLevelSequenceAsync` |
| `set_playhead_frame`, `play`, `force_evaluate` | `LSES.SetPlayheadFrameAsync`, `PlayAsync`, `ForceUpdateAsync` (+ `WaitForEvaluationAsync`) |
| `set_playback_range`, `set_display_rate` | `MovieSceneSequenceExtensions.SetPlaybackRange`, `SetDisplayRate` |
| `add_actors`, `add_spawnable_from_class/instance`, `get_bound_objects` | `LSES.AddActors`, `AddSpawnableFromClass/Instance`, `GetBoundObjectsForBinding` |
| `create_camera(spawnable)` | `LSES.CreateCameraBinding(bSpawnable)` |
| `set_camera_lock` | `LSES.SetLockCameraCutToViewportAsync` |
| `add_track_to_binding` / `add_track_to_sequence` / `add_section` | `MovieSceneBindingExtensions.AddTrack` / `MovieSceneSequenceExtensions.AddTrack` / `MovieSceneTrackExtensions.AddSection` |
| `set_section_range`, `set_section_animation` | `MovieSceneSectionExtensions.SetRange`, `SetSkeletalAnimation` |
| `set_camera_cut_binding(section, guid_str)` | `MovieSceneSectionExtensions.SetCameraCutBinding(section, bindingProxy, rootSequence)` |
| `set_property_name_and_path` | `MovieScenePropertyTrackExtensions.SetPropertyNameAndPath` |
| `SequencerKeyframingTools.get_channel_names` / `add_key_float` | `MovieSceneSectionExtensions.GetNumericChannels` / `AddFloatKey(channelDescriptor, frame, value, …)` |
| `SequencerControlRigTools.find_or_create_track` | `CRL.FindOrCreateControlRigTrackFromReference(world, seq, ref, binding, bIsLayeredControlRig)` |
| `bake_to_control_rig` | `CRL.BakeToControlRigFromReference(world, seq, ref, exportOptions, bReduceKeys, tolerance, binding, bResetControls)` |
| `set_rotator` / `get_controls_info` | `CRL.SetLocalControlRigRotator` / `CRL.GetControlRigControls` |
| `SequencerImportExportTools.export_anim_sequence` | `SequencerToolsFunctionLibrary.ExportAnimSequence(world, seq, anim, exportOptions, binding, bCreateLink)` |
| `convert_to_spawnable`, conditions, outliner tools | `LSES` binding/outliner methods, `MovieSceneConditionExtensions` |
| `CaptureViewport` (EditorToolset) | `SceneCaptureToolset.CaptureEditorViewport` |

Check a name before calling: `describe_tools` over MCP, or grep the header.

### 1.4 Gotchas visible in code (5.8-era findings, still true in 5.9 unless marked)

- **Frames are DISPLAY-RATE frames**, not tick-resolution ticks: `SetPlayheadFrame` → `LSEBL.SetGlobalPosition`, whose
  `TimeUnit` defaults to `DisplayRate` (`LevelSequenceEditorBlueprintLibrary.h`); `MovieSceneSectionExtensions::SetRange`
  converts from display rate to tick resolution; channel `AddKey` defaults `EMovieSceneTimeUnit::DisplayRate`; all `CRL`
  get/set default `TimeUnit = DisplayRate`. Changing the tick resolution migrates frame times — avoid it.
- **Most tools need the sequence OPEN in Sequencer** (playback/selection/camera/layer tools act on the focused
  sequence; `CreateCamera` uses `Sequencer->GetFocusedMovieSceneSequence()`, `Source/Editor/Sequencer/Private/SequencerUtilities.cpp`).
  `CRL.GetLocal*` raise unless the sequence is focused (Epic's control-rig skill).
- `CreateCameraBinding(bSpawnable)` → `FSequencerUtilities::CreateCamera`: spawns a CineCameraActor at the **current
  viewport camera** pose, **pilots the viewport** to it, creates a Camera Cut track/section only if none exists and
  there is no Cinematic Shot track (`SequencerUtilities.cpp`, `LevelSequenceEditorSubsystem.cpp`). 5.9
  `bSpawnable=false` binds a plain possessable (5.8 `create_camera` made a Replaceable binding).
- Viewport pilot lock left on a destroyed spawnable can assert in `UTypedElementRegistry`; tests eject it
  (`LevelEditorSubsystem.eject_pilot_level_actor()` + unlock the camera cut) before closing.
- `AddActors` auto-creates a 3D transform track; a second transform track on the same binding cannot be keyed.
  Reuse via `FindTracksByType`.
- `BakeToControlRig[FromReference]` **removes every existing Control Rig track on that binding** and **disables the
  Skeletal Animation track** (`Plugins/Animation/ControlRig/Source/ControlRigEditor/Private/ControlRigSequencerEditorLibrary.cpp`).
  It is "replace the anim with editable keys", not an additive layer.
- A **layered (additive) Control Rig** requires a Backwards Solve event, **except FK Control Rig**, which is switched
  to `EControlRigFKRigExecuteMode::Additive` (`ControlRigSequencerEditorLibrary.cpp`).
- `CRL.FindOrCreateControlRigTrack` / `BakeToControlRig` (class argument) are `UE_DEPRECATED` in 5.9 in favour of the
  `...FromReference` versions taking `FControlRigAssetStrongReference` (`ControlRigSequencerEditorLibrary.h`); the
  `FromReference` functions do not exist in 5.8.4.
- `CRL.KeyControls(section, controlNames)` keys at the playhead; use `KeyControlsAtFrames` for explicit frames.
- After creating a CR track, set the CR section range and force an evaluation before reading values
  (5.8 tests: `get_section_to_key().set_range(0,120)`, `request_construction()`, `force_update()`; 5.9: `ForceUpdateAsync`
  / `WaitForEvaluationAsync`).
- Anim-layer tools log `No Anim Layers on Level Sequence` when none exist; space tools log `Can not find Space Channel`
  on rigs without space channels (tests mark these as expected errors).

### 1.5 5.8 Python surface (for 5.8 editors)

On 5.8 call the same libraries from Python (`unreal.ControlRigSequencerLibrary`, `unreal.LevelSequenceEditorSubsystem`,
`unreal.MovieSceneSectionExtensions`, snake_case) or the 5.8 toolsets above. The 5.8 FK layer:
`unreal.ControlRigSequencerLibrary.find_or_create_control_rig_track(world, seq, unreal.FKControlRig, binding,
is_layered_control_rig=True)`; the 5.8 value tools find the rig by substring of its class path
(`control_rig_asset_path="FKControlRig"`). 5.8 `set_camera_cut_binding` takes a GUID string and fails in 5.8.2
(`unreal.Guid(str)` takes no arguments) — use `section.set_camera_binding_id(seq.get_binding_id(binding))` or set
`CameraBindingID` through `ObjectTools.set_properties(section, {"CameraBindingID": {"guid": "<binding guid>",
"sequenceId": 0, "resolveParentIndex": -1}})` and read it back. 5.8 `add_spawnable_from_instance` called the deprecated (5.5)
sequence method — prefer `LevelSequenceEditorSubsystem.add_spawnable_from_instance`.

### 1.6 Recipe A — skeletal anim + FK additive Control Rig layer + bake to new AnimSequence (5.9 tool calls)

Assembled from Epic's `sequencer_core` / `sequencer_control_rig` / `sequencer_import_export` skills and the
`test_native_*` tests. Arguments abbreviated; check each schema with `describe_tools`.
```text
LevelSequenceEditorBlueprintLibrary.CreateLevelSequence {"packagePath": "/Game/Cine", "assetName": "LS_Test"}
LevelSequenceEditorSubsystem.OpenLevelSequenceAsync {"sequence": "/Game/Cine/LS_Test.LS_Test"}        # await
MovieSceneSequenceExtensions.SetPlaybackRange {"sequence": …, "startFrame": 0, "endFrame": 120}       # display frames
LevelToolset.AddToSceneFromAsset (skeletal mesh, bSnapToGround) → LevelSequenceEditorSubsystem.AddActors {"actors": [ … ]}
MovieSceneBindingExtensions.AddTrack {"inBinding": …, "trackType": "/Script/MovieSceneTracks.MovieSceneSkeletalAnimationTrack"}
MovieSceneTrackExtensions.AddSection → MovieSceneSectionExtensions.SetRange (0, 120)
MovieSceneSectionExtensions.SetSkeletalAnimation {"section": …, "animationAssetPath": "/Game/Anims/A_Idle"}
ControlRigSequencerEditorLibrary.MakeControlRigReference {"assetOrClassPath": "/Script/ControlRig.FKControlRig"}
ControlRigSequencerEditorLibrary.FindOrCreateControlRigTrackFromReference {…, "inRef": <ref>, "inBinding": …, "bIsLayeredControlRig": true}
ControlRigSequencerEditorLibrary.FindControlRigTracks → controlRig; GetControlRigControls → names
ControlRigSequencerEditorLibrary.SetLocalControlRigRotator {…, "controlName": <from GetControlRigControls>, "frame": 30, "value": {…}, "bSetKey": true}
(create an empty AnimSequence on the mesh's skeleton — AssetToolset / Python AnimSequenceFactory)
SequencerToolsFunctionLibrary.ExportAnimSequence {world, sequence, animSequence, exportOptions (null = defaults), binding, bCreateLink: false}
```
FK control naming is **UNVERIFIED** — read `GetControlRigControls` instead of guessing. Export options
(`UAnimSeqExportOption`): `bExportTransforms, bExportMorphTargets, bExportAttributeCurves, bRecordInWorldSpace,
bEvaluateAllSkeletalMeshComponents, Interpolation, CurveInterpolation, WarmUpFrames, DelayBeforeStart,
bUseCustomTimeRange, CustomStartFrame, CustomEndFrame, CustomDisplayRate, bUseCustomFrameRate, CustomFrameRate`
(`Source/Editor/UnrealEd/Classes/Exporters/AnimSeqExportOption.h`). Export uses the sequence display range and rate
unless overridden. `ExportAnimSequence` spins up its own `ULevelSequencePlayer` (works without an open Sequencer); use
`CRL.ExportAnimSequenceFromSequencer(anim, opts, binding, bCreateLink)` when the binding is a spawnable that only exists
in the open Sequencer (`SequencerScriptingEditor/Public/SequencerTools.h`, `ControlRigSequencerEditorLibrary.h`).

### 1.7 Recipe B — CineCamera, camera cut, lens/focus/transform keys (5.9 tool calls)
```text
LevelSequenceEditorSubsystem.CreateCameraBinding {"bSpawnable": true}       # cut track added if absent; viewport piloted
MovieSceneBindingExtensions.FindTracksByType (MovieScene3DTransformTrack) → GetSections → SetRange over the shot
MovieSceneSectionExtensions.GetNumericChannels → AddDoubleKey per Location.X/Y/Z, Rotation.X/Y/Z  # hold keys = static pose
# later shots: one camera each, then a cut section per shot:
MovieSceneSequenceExtensions.FindTracksByType (MovieSceneCameraCutTrack) → MovieSceneTrackExtensions.AddSection → SetRange
MovieSceneSectionExtensions.SetCameraCutBinding {"section": …, "cameraBinding": <proxy>, "rootSequence": null}
ObjectToolset.GetProperties {section, ["cameraBindingId"]}                   # verify
# lens/focus: the spawnable camera already owns keyed tracks for these on its component binding — edit those
MovieScenePropertyTrackExtensions.SetPropertyNameAndPath (only for new tracks): CurrentFocalLength, CurrentAperture,
  FocusSettings.ManualFocusDistance (cm)
LevelSequenceEditorSubsystem.SetLockCameraCutToViewportAsync {"bLock": true} → SetPlayheadFrameAsync → SceneCaptureToolset.CaptureEditorViewport
```
- Property names are real UPROPERTYs: `CurrentFocalLength`, `CurrentAperture`, `CurrentFocusDistance`, `FocusSettings`
  (`Source/Runtime/CinematicCamera/Public/CineCameraComponent.h`); Epic's camera skill confirms the dot path
  `FocusSettings.ManualFocusDistance`. The Sequencer FBX camera import itself names the track `CurrentFocalLength`
  (`Source/Editor/MovieSceneTools/Private/MovieSceneToolHelpers.cpp`).

---

## 2. Runtime playback from C++

- Build.cs modules (all exist under `Source/Runtime/`): `LevelSequence`, `MovieScene`, `MovieSceneTracks`, `CinematicCamera`
  (`ls -d Source/Runtime/{LevelSequence,MovieScene,MovieSceneTracks,CinematicCamera}`).
- Create: `static ULevelSequencePlayer* ULevelSequencePlayer::CreateLevelSequencePlayer(UObject* WorldContextObject, ULevelSequence*,
  FMovieSceneSequencePlaybackSettings Settings, ALevelSequenceActor*& OutActor)` (`Source/Runtime/LevelSequence/Public/LevelSequencePlayer.h:106`).
- Camera cut event: `FOnLevelSequencePlayerCameraCutEvent OnCameraCut` (dynamic multicast, param `UCameraComponent*`);
  `UCameraComponent* GetActiveCameraComponent()` (`LevelSequencePlayer.h:27,109-114`).
- Base player `UMovieSceneSequencePlayer` (`Source/Runtime/MovieScene/Public/MovieSceneSequencePlayer.h`): `Play, PlayReverse, PlayLooping(NumLoops=-1),
  Pause, Stop, StopAtCurrentTime, GoToEndAndStop, PlayTo(PlaybackParams, PlayToParams), SetPlaybackPosition(PlaybackParams), RestoreState,
  SetCompletionModeOverride, IsPlaying, IsPaused, SetPlayRate, SetHideHud, SetDisableCameraCuts, GetCurrentTime, GetDuration, SetFrameRange,
  SetTimeRange, GetBoundObjects(FMovieSceneObjectBindingID), GetObjectBindings(UObject*)`.
  Events (dynamic, `FOnMovieSceneSequencePlayerEvent`): `OnPlay, OnPlayReverse, OnStop, OnPause, OnFinished` ("finishes naturally (without
  explicitly calling stop)"); native `FOnMovieSceneSequencePlayerNativeEvent OnNativeFinished`; native `OnSequenceUpdated()` (:405-430).
- `FMovieSceneSequencePlaybackParams`: `Frame (FFrameTime)`, `Time (s)`, `MarkedFrame (FString)`, `Timecode`, `PositionType`
  (`Frame|Time|MarkedFrame|Timecode`), `UpdateMethod (EUpdatePositionMethod)`, `bHasJumped`. Frame is display-rate
  (MarkedFrame is converted tick->display, `MovieSceneSequencePlayer.cpp:121`).
- `FMovieSceneSequencePlaybackSettings` fields (`Source/Runtime/MovieScene/Public/MovieSceneSequencePlaybackSettings.h:49-130`):
  `bAutoPlay(false)`, `LoopCount (FMovieSceneSequenceLoopCount.Value; -1 infinite)`, `TickInterval`, `PlayRate(1)`, `StartTime(0, s)`,
  `bRandomStartTime`, `bDisableMovementInput`, `bDisableLookAtInput`, `bHidePlayer`, `bHideHud`, `bDisableCameraCuts`,
  `FinishCompletionStateOverride (None|ForceKeepState|ForceRestoreState)`, `bPauseAtEnd`, `bInheritTickIntervalFromOwner(true)`, `bDynamicWeighting`.
  **There is no `bRestoreState`** in 5.8 or 5.9 — use `FinishCompletionStateOverride` or per-section completion mode
  (`grep -n bRestoreState .../MovieSceneSequencePlaybackSettings.h` -> no match).
- `ALevelSequenceActor` (`Source/Runtime/LevelSequence/Public/LevelSequenceActor.h`):
  `PlaybackSettings` (:84), **`SequencePlayer` is `UE_DEPRECATED(5.4, "Direct access to SequencePlayer will be removed. Please use GetSequencePlayer()")`** (:86-88),
  use `ULevelSequencePlayer* GetSequencePlayer() const` (:153); `LevelSequenceAsset`, `SetSequence(ULevelSequence*)`, `CameraSettings`
  (`FLevelSequenceCameraSettings{bOverrideAspectRatioAxisConstraint, AspectRatioAxisConstraint}`), `BindingOverrides`, `bOverrideInstanceData`,
  `bReplicatePlayback`.
- Binding overrides on the actor: `SetBinding(FMovieSceneObjectBindingID, const TArray<AActor*>&, bool bAllowBindingsFromAsset=false)`,
  `SetBindingByTag(FName, const TArray<AActor*>&, bool bAllowBindingsFromAsset=false)`, `AddBinding`, `AddBindingByTag(FName, AActor*, bool)`,
  `RemoveBinding`, `RemoveBindingByTag`, `ResetBinding`, `ResetBindings`, `FindNamedBinding(FName)` ("Find Binding by Tag"), `FindNamedBindings` (:177-253).
  Doc: with `bAllowBindingsFromAsset=false` the override **replaces** the asset binding and **spawnables will not spawn**; `true` adds to them.
  Tags are authored in Sequencer (RMB binding -> Tags...) or via `MovieSceneBindingTagExtensions.TagBinding` (5.8 `tag_binding` tool).
- Minimal C++ (composed from the signatures above):
```cpp
FMovieSceneSequencePlaybackSettings S; S.bDisableMovementInput = S.bDisableLookAtInput = S.bHideHud = true;
S.FinishCompletionStateOverride = EMovieSceneCompletionModeOverride::ForceRestoreState;
ALevelSequenceActor* SeqActor = nullptr;
ULevelSequencePlayer* P = ULevelSequencePlayer::CreateLevelSequencePlayer(this, Seq, S, SeqActor);
SeqActor->SetBindingByTag(TEXT("Hero"), { HeroActor });      // before Play
P->OnFinished.AddDynamic(this, &UMyCine::HandleFinished);    // UFUNCTION handler
P->Play();
```

---

## 3. CineCamera

- `UCineCameraComponent` props: `Filmback (FCameraFilmbackSettings)`, `LensSettings`, `FocusSettings`, `CropSettings`, `CurrentFocalLength`,
  `CurrentAperture`, `CurrentFocusDistance`, `ExposureMethod`, `CustomNearClippingPlane`, `CurrentHorizontalFOV`; functions `SetFilmback,
  SetLensSettings, SetFocusSettings, SetCropSettings, SetCurrentAperture, SetCurrentFocalLength, SetFilmbackPresetByName, SetLensPresetByName,
  SetCropPresetByName, GetHorizontal/VerticalFieldOfView, static GetFilmbackPresetsCopy/GetLensPresetsCopy` (`Source/Runtime/CinematicCamera/Public/CineCameraComponent.h`).
- Presets live in config `[/Script/CinematicCamera.CineCameraSettings]` (`Config/BaseEngine.ini`; same values in 5.9.0):
  filmbacks `16:9 Film, 16:9 Digital Film (23.76x13.365), 16:9 DSLR, Super 8mm, Super 16mm, Super 35mm, 35mm Academy, 35mm Full Aperture,
  35mm VistaVision, IMAX 70mm, APS-C (Canon), Full Frame DSLR (36x24), Micro Four Thirds`; **DefaultFilmbackPreset="16:9 Digital Film"**.
  Lenses `12mm Prime f/2.8, 30mm Prime f/1.4, 50mm Prime f/1.8, 85mm Prime f/1.8, 105mm Prime f/2, 200mm Prime f/2, 24-70mm Zoom f/2.8,
  70-200mm Zoom f/2.8, Universal Zoom (4-1000mm)`; **DefaultLensPresetName="Universal Zoom"**, **DefaultLensFocalLength=35**, **DefaultLensFStop=2.8**;
  crops `No Crop, 1.33 (4:3), 1.77 (16:9), 2.39`. Constructor applies these and sets `bConstrainAspectRatio=true` (`CineCameraComponent.cpp:45-57`).
- `FCameraFocusSettings` defaults: **`FocusMethod=Manual`, `ManualFocusDistance=100000` (1 km — effectively background in focus)**,
  `bSmoothFocusChanges=false`, `FocusSmoothingInterpSpeed=8`, `FocusOffset=0` (`CineCameraSettings.h:272-283`).
  `ECameraFocusMethod {DoNotOverride, Manual, Tracking, Disable}` (:191-205).
  Tracking: `FCameraTrackingFocusSettings{ActorToTrack (TSoftObjectPtr<AActor>), RelativeOffset, bDrawDebugTrackingFocusPoint}` (Interp props, keyable).
- `ACineCameraActor::LookatTrackingSettings (FCameraLookatTrackingSettings)`: `bEnableLookAtTracking, LookAtTrackingInterpSpeed, ActorToTrack,
  RelativeOffset, bAllowRoll, bDrawDebugLookAtTrackingPosition` (`CineCameraActor.h:23-86`).
- `ACameraRig_Rail` and `ACameraRig_Crane` still exist (`Source/Runtime/CinematicCamera/Public/CameraRig_Rail.h:19`, `CameraRig_Crane.h:18`).
  Sequencer also has `FSequencerUtilities::CreateCameraWithRig` (attaches a new CineCamera to a rig actor, `SequencerUtilities.cpp:1160-1242`).
- Dialogue focal lengths: the engine ships 30/50/85/105 mm primes but no dialogue defaults. Conventional shot/reverse-shot
  ~35-50 mm mediums, 85 mm close-ups at f/1.8-2.8 with tracking focus on the speaker's head — **UNVERIFIED (craft convention, not engine data)**.

---

## 4. Control Rig for an arbitrary skeleton

- `UFKControlRig : UControlRig`, `UCLASS(NotBlueprintable, DisplayName="FK Control Rig")` — native, no asset, works on any skeleton
  (`Plugins/Animation/ControlRig/Source/ControlRig/Public/Rigs/FKControlRig.h:40-41`). Python class `unreal.FKControlRig`.
  `EControlRigFKRigExecuteMode {Replace, Additive, Direct}` (:24-37). Library: `get_fk_control_rig_apply_mode(rig)`,
  `set_control_rig_apply_mode(rig, mode)`, `is_fk_control_rig(rig)` (`ControlRigSequencerEditorLibrary.h:1387, ~1415-1423`).
- Sequencer UI: Add Track menu on a binding has "FK Control Rig" ("Adds the FK Control Rig") and an FK bone-selection dialog
  ("Select Bones You Want To Be Active On The FK Control Rig") (`ControlRigEditor/Private/Sequencer/ControlRigParameterTrackEditor.cpp:2021-2022, 6756, 6916`).
- Content Browser AnimSequence context menu "Edit With FK Control Rig" -> `EditWithFKControlRig` -> `BakeToControlRig(UFKControlRig::StaticClass(), ...)`,
  which creates a new Level Sequence `Driving_<AnimName>` next to the anim, baked to an FK rig (`ControlRigEditorModule.cpp:1068, 1162, 1232-1290`).
  Also "Bake To Control Rig" submenu (`ControlRigEditorModule.cpp:1175`, `BakeToControlRigHelper.cpp:351`).
- Skeletal animation track menu items (`Source/Editor/MovieSceneTools/Private/TrackEditors/CommonAnimationTrackEditor.cpp`):
  **"Bake Animation Sequence"** (tooltip: bake for this skeletal mesh using Sequencer display range and display rate),
  "Create Linked Animation Sequence" (:2824), "Open/Delete Linked Animation Sequence", "Import Anim Sequence Into This Section",
  "Add AutoBake"/"Remove AutoBake" (:2787-2801).
- Python (`unreal.ControlRigSequencerLibrary`, ScriptName of `UControlRigSequencerEditorLibrary`, `ControlRigSequencerEditorLibrary.h:121`), verified names:
  `get_visible_control_rigs`, `get_control_rigs(seq)` -> `[ControlRigSequencerBindingProxy{control_rig, track}]`,
  `find_or_create_control_rig_track(world, seq, cr_class, binding, is_layered_control_rig=False)`,
  `find_or_create_control_rig_component_track`, `bake_to_control_rig(world, seq, cr_class, export_options, reduce_keys, tolerance, binding, reset_controls=True)`,
  `load_anim_sequence_into_control_rig_section_with_range(section, anim, skel_comp, start_frame, use_custom_anim_range, anim_start, anim_end, time_unit, key_reduce, tolerance, interpolation, reset_controls, onto_selected_controls)`
  (old `load_anim_sequence_into_control_rig_section` deprecated 5.6), `export_anim_sequence_from_sequencer(anim, opts, binding, create_link)`,
  `get_linked_anim_track`, `get_or_create_linked_anim_track`, `add_auto_bake(bindings)`, `isolate_linked_anim_track(s)`, `delete_linked_anim_sequence/track`,
  `smart_reduce(params, section)`, `key_controls`, `key_controls_at_frames`, `get/set_local_control_rig_{float,bool,int,vector2d,position,rotator,scale,euler_transform,transform_no_scale,transform}` (+ plural batch forms),
  `get/set_control_rig_world_transform(s)`, `batch_get/set_control_transforms`, `get_control_values`, `collapse_control_rig_anim_layers(seq, track, key_reduce, tolerance)`,
  `collapse_control_rig_anim_layers_with_settings`, `set_control_rig_layered_mode(track, is_layered)`, `is_layered_control_rig`, `set/get_control_rig_priority_order`,
  `get_anim_layers`, `add_anim_layer_from_selection`, `delete/duplicate/reorder/merge_anim_layers`, `merge_anim_layers_with_settings`,
  space: `set_control_rig_space`, `bake_control_rig_space`, `delete/move_control_rig_space`, `get_space_channel`; constraints: `add_constraint`, `bake_constraint(s)`;
  `tween_control_rig`, `snap_control_rig`, `import_fbx_to_control_rig_track`, `export_fbx_from_control_rig_section`, `replace_control_rig`,
  `recreate_control_rig_with_new_settings`, `bake_time_warp`, `delete_time_warp`.
  Proof: `grep -n "static.*(" Plugins/Animation/ControlRig/Source/ControlRigEditor/Public/ControlRigSequencerEditorLibrary.h`.
- `unreal.SequencerTools` (ScriptName of `USequencerToolsFunctionLibrary`): `render_movie`, `cancel_movie_render`, `get_bound_objects(world, seq, bindings, range)`,
  `get_object_bindings`, `export_level_sequence_fbx(params)`, `export_anim_sequence(world, seq, anim, opts, binding, create_link)`,
  `export_anim_sequence_wait_for_delegate`, `link_anim_sequence`, `clear_linked_anim_sequences`, `get_level_sequence_link_from_anim_sequence`,
  `get_anim_sequence_link_from_level_sequence`, `import_level_sequence_fbx`, `create_event`, `create_quick_binding`,
  `import_fbx_to_control_rig`, `export_fbx_from_control_rig` (`Plugins/MovieScene/SequencerScripting/Source/SequencerScriptingEditor/Public/SequencerTools.h:130-296`).
- Animation layers: editor class `UAnimLayer`/`UAnimLayers` (`ControlRigEditor/Private/Sequencer/AnimLayers/AnimLayers.h:229-234`), driven
  by the layer functions above; collapse/merge bakes layers into one section.
- Modular Rig: `UModularRig : UControlRig` present (`ControlRig/Public/ModularRig.h:167-168`). Module library plugin `ControlRigModules`
  ("Control Rig Modules") is **Beta, EnabledByDefault true**, content folders `Modules`, `Modules56`, `Modules58` with
  `Spine, Neck, Arm, Leg, Foot, Finger, Shoulder, Chain, Tail, AnimalSpine, AnimalNeck, HindLeg, Hinge, Piston, Wheel, ...`
  (`Plugins/Animation/ControlRigModules/ControlRigModules.uplugin`, `ls .../Content/Modules`). ControlRig itself `EnabledByDefault: true`.
- `AnimatorKit` plugin: "Utilities for Animating in Unreal with Sequencer", Beta, EnabledByDefault true (`Plugins/Animation/AnimatorKit/AnimatorKit.uplugin`).
  Contents not inspected — **UNVERIFIED** what it adds.

---

## 5. Rendering frames for review

- Movie Render Queue plugin `Plugins/MovieScene/MovieRenderPipeline` ("Movie Render Queue", `EnabledByDefault: false`, not Beta). Includes
  Movie Render Graph (`MovieRenderPipelineCore/Public/Graph/...`). Python examples ship in `.../MovieRenderPipeline/Content/Python/`:
  `MovieGraphQuickRenderExample.py`, `MoviePipelineEditorExample.py`, `MovieGraphCreateConfigExample.py`, `mrq_stills.py`, etc.
- **Quick Render (5.6+ graph)** minimal: `unreal.get_editor_subsystem(unreal.MovieGraphQuickRenderSubsystem).begin_quick_render(mode, settings)` with
  `settings = unreal.MovieGraphQuickRenderModeSettings()`; `mode` from `EMovieGraphQuickRenderMode {CurrentSequence, UseViewportCameraInSequence,
  CurrentViewport (Still), SelectedCameras (Still)}`; `settings.level_sequence_override`, `frame_range_type = CUSTOM`, `custom_start_frame/custom_end_frame`,
  `post_render_behavior`, `graph_preset` (defaults to `/MovieRenderPipeline/DefaultQuickRenderGraph`)
  (`MovieGraphQuickRenderExample.py`, `MovieRenderPipelineCore/Public/Graph/MovieGraphQuickRenderSettings.h:28-44,145-147`,
  `.../Private/Graph/MovieGraphQuickRenderSettings.cpp:110`).
- Legacy MRQ: `subsystem = get_editor_subsystem(MoviePipelineQueueSubsystem)`, `job = queue.allocate_new_job(unreal.MoviePipelineExecutorJob)`,
  `job.sequence`/`job.map` (SoftObjectPath, `MoviePipelineQueue.h:692-696`), `job.get_configuration().find_or_add_setting_by_class(MoviePipelineOutputSetting /
  MoviePipelineDeferredPassBase / MoviePipelineImageSequenceOutput_PNG)`, then `subsystem.render_queue_with_executor_instance(unreal.MoviePipelinePIEExecutor(subsystem))`
  (`MoviePipelineEditorExample.py:127-187`). **PIE executor starts a PIE session** — conflicts with a shared editor.
- Lighter path (no MRQ, no PIE): `LevelSequenceEditorBlueprintLibrary.set_lock_camera_cut_to_viewport(True)`, set playhead
  (`set_global_position(MovieSceneSequencePlaybackParams(frame=FrameTime(FrameNumber(n))))` = `set_playhead_frame`), `force_update()`, then a viewport capture,
  e.g. `unreal.AutomationLibrary.take_high_res_screenshot(res_x, res_y, filename, camera=None, ...)`
  (`Source/Developer/FunctionalTesting/Public/AutomationBlueprintFunctionLibrary.h:143`). `SetCurrentTime(int)`/`SetCurrentLocalTime(int)` are
  deprecated since 5.4 (`LevelSequenceEditorBlueprintLibrary.h:88-101`). Whether the screenshot waits a frame for the lock to apply — **UNVERIFIED**;
  issue it on a later tick.

---

## 6. New / notable in 5.7-5.9 (verified only)

- **Sequencer Anim Mixer** (`MovieSceneAnimMixer`, Experimental, off by default): `MovieSceneAnimationMixerTrack` with layers, transitions
  (`MovieSceneAnimTransitionSectionBase`) and decorations; Control Rig can live on a mixer layer (5.8 `add_child_track_to_layer`, 5.9 `SequencerAnimMixerTools.add_control_rig_to_layer`). The MovieSceneTools
  editor has `IMovieSceneAnimMixerBakeProvider.h` (`Source/Editor/MovieSceneTools/Public/`) for baking mixer output. Toolset: `SequencerAnimMixerTools`.
- **Custom bindings** are now the model for spawnables/replaceables: `UMovieSceneSpawnableActorBinding`, `UMovieSceneReplaceableActorBinding`
  (used by 5.8 `create_camera`; 5.9 `CreateCameraBinding(false)` makes a plain possessable); scripting `AddSpawnableFrom*` on the sequence deprecated 5.5 in favour of `LevelSequenceEditorSubsystem`.
- **Section/track conditions** exposed to scripting (`MovieSceneConditionExtensions.h`; 5.8 `SequencerConditionTools`).
- **GameplayCameras** (`Plugins/Cameras/GameplayCameras`, "modular and data-driven camera system", **Experimental but EnabledByDefault true**):
  has Sequencer integration — `FGameplayCameraComponentTrackEditor` (tracks for `UGameplayCameraComponentBase` parameters) and a
  `MovieSceneCameraFramingZoneTrack/Section` (`GameplayCameras/Public/MovieScene/`, `GameplayCamerasEditor/Private/Sequencer/`). Camera directors:
  Single, PriorityQueue, StateTree, Blueprint (`GameplayCameras/Public/Directors/`). Whether a camera-cut can target a GameplayCameraComponent — **UNVERIFIED**.
- **CameraCalibration** (`Plugins/VirtualProduction/CameraCalibration*`): lens distortion/calibration for virtual production; not needed for game cinematics.
- Control Rig: `LoadAnimSequenceIntoControlRigSectionWithRange` (5.6), time-warp bake/delete on CR sections, `SmartReduce`, `MergeAnimLayersWithSettings`.
