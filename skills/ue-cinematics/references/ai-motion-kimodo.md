# AI-generated motion in UE 5.9: Kimodo + AnimGenOffline

Kimodo (NVIDIA motion diffusion) is a pose generator for the AnimGenOffline plugin. Both are **Experimental** in 5.9
(`Engine/Plugins/Experimental/Animation/Kimodo/Kimodo.uplugin`: `"IsExperimentalVersion": true`). A prompt plus
optional keys (full-body poses, hand/foot/hips effectors, a path) gives a clip, which is exported as an AnimSequence
on the project skeleton. Use it when no clip in the packs fits and the motion must be new. Do not use it for an exact
limb pose (key it instead), for fingers (see below), or for prop contact: the model knows no props.

## Ground truth: the engine ships the agent guides

Read these before anything else. They are long (~1.2k and ~2.7k lines), so ask for one section:
`animgenoffline_agent.guide("section name")`.

| Guide | Path under `unreal.Paths.engine_plugins_dir()` |
|---|---|
| Kimodo: prompts, quality, seed, SOMA skeleton, warnings, model state | `Experimental/Animation/Kimodo/Content/Python/kimodo_toolset/KimodoPythonGuide.md` |
| AnimGenOffline: characters, sections, targets, generate, verify, export, loops | `Experimental/Animation/AnimGenOffline/Content/Python/animgenoffline_toolset/AnimGenOfflinePythonGuide.md` |

Verified in those guides (5.9.0):

| Fact | Where |
|---|---|
| The model generates at 30 fps on its own **SOMA skeleton (31 bones)** and retargets to your character. Each hand is `Hand`, `HandThumbEnd` and `HandMiddleEnd`, with **no finger joints**. | Kimodo guide, "Skeleton and bone names" |
| It loads a ~1 GB diffusion model plus a Llama 3 text encoder: ~6 GB at the default NF4, ~16 GB at `Full`. | Kimodo guide, intro and `TextEncoderPrecision` |
| The user stores the Hugging Face token in Editor Preferences → Plugins → Kimodo. Scripts must never read, print or set it. | Kimodo guide, settings, the token paragraph |
| Prompts are weak for exact limb poses ("hands stayed below the head"); targets are exact. Props and two-person contact are not modelled. | Kimodo guide, "Prompt writing advice" |
| `RandomSeed` defaults to 777. Retry once with another seed only after the inputs are right. | Kimodo guide, seed and variations |
| `start_at_origin`: true exports with the first frame at the origin, false keeps world space. | AnimGenOffline guide, export settings |
| Short segments hand an unsettled pose to the next one and look jerky. | Kimodo guide, why short segments go wrong |

## Setup and teardown

1. Enable `Kimodo` and `AnimGenOffline` **only for the generation session**. Export the clip, then remove both from
   the `.uproject` **before any cook**: field note `2026-12-16-animgen-plugins-break-dedicated-server-cook`.
2. The text encoder cache is several GB per project. If another project already has it, link the folder with a
   directory junction instead of making a second copy, and remove the junction afterwards.
3. The token is the user's to enter. If generation reports an access error, stop and ask the user. Do not fall back to
   hand-keyed Control Rig poses without asking.

## Recipe that worked: a 0.6–1.2 s attack or cast clip

Observed on two projects. Details are in the field notes.
- Use the project's own character mesh (from a favorite) with movement in place.
- Write a plain prompt, e.g. "A person casts a fireball spell with the right hand."
- A short section pinned to idle at both ends barely moves. Instead:
  1. Generate about 2 s with only the start pinned.
  2. Capture the model's own key poses (gather, full extension) as full-body keys.
  3. Move those keys to the wanted frames, pin idle on the last frame, and generate again.
  - Field note `2026-12-16-short-pinned-section-barely-moves`.
- Pin poses taken from an existing clip need `AnimPoseEvaluationOptions.optional_skeletal_mesh` set to the
  character's mesh. Without it, limbs fail as "out of reach".
- Export with `start_at_origin = false` when the clip must line up with an idle that stands at the origin.
- After export, add by hand only the montage data: notifies (release, contact, show/hide a held prop) and curves.

## After generation: fix and check before showing anyone

Check every item on every generated clip. Each one has reached a reviewer at least once.

| # | Symptom in game | Cause | Fix |
|---|---|---|---|
| 1 | Hands open flat, fingers stick out of the weapon grip during the move; idle grips fine. | SOMA has no finger joints, so the retargeted clip has every finger bone at the reference pose (0° from ref on every frame). | Copy the finger **rotations** frame by frame from a pack clip with the same grip; keep the translations (snippet below). A hand whose fingers change with an event (bow-string release, a throw) needs keys timed to that event in the new clip, not a copy. |
| 2 | A held weapon spins or flips for a few frames. | The wrist (`hand_*` local) turns up to ~175° in 5–6 frames while the forearm stays calm. | Measure the per-frame local step of `hand_*`, then replace the bad window. Field note `2026-12-16-generated-clip-wrist-flip`. |
| 3 | A prop (arrow, spell orb) is in the wrong place or doubled for a moment. | The model knows no props; notify times were copied from the old clip. | Retime the show/hide notifies against the new clip and the spawn time. Check at slomo 0.1–0.2. |
| 4 | A foot or root jumps at the montage seam. | `start_at_origin` or the root track differs from idle. | Compare the first and last frames with idle in component space, export again, check the loop seam. |

How to check: dump every frame (AnimPose API, local and component space) of the new clip, the old clip and idle. Then
take game frames at slomo 0.1–0.2 from three sides, before and after, put them on one sheet and look at it yourself.
Numbers find the frame; the pictures decide whether it is fixed.

### Snippet: copy finger rotations from a reference clip (editor Python)

`AnimationLibrary.get_bone_pose_for_frame` (`Editor/AnimationBlueprintLibrary/Public/AnimationBlueprintLibrary.h`) and
`IAnimationDataController::SetBoneTrackKeys` (`Runtime/Engine/Classes/Animation/AnimData/IAnimationDataController.h`)
are the APIs used. The reference clip is only read.

```python
import unreal
AL = unreal.AnimationLibrary
CHAINS = ["thumb_01", "thumb_02", "thumb_03"] + [f"{f}_{s}" for f in ("index", "middle", "ring", "pinky")
                                                 for s in ("metacarpal", "01", "02", "03")]

def keys(seq, bone):
    return [AL.get_bone_pose_for_frame(seq, bone, i, False) for i in range(AL.get_num_frames(seq) + 1)]

def copy_finger_rotations(target, reference, side="l"):
    assert AL.get_num_frames(target) == AL.get_num_frames(reference)  # retime first if they differ
    ctrl = target.controller
    ctrl.open_bracket(unreal.Text("Fingers from reference"), False)
    for bone in (c + "_" + side for c in CHAINS):
        old, ref = keys(target, bone), keys(reference, bone)
        ctrl.set_bone_track_keys(bone, [t.translation for t in old], [t.rotation for t in ref],
                                 [t.scale3d for t in old], False)
    ctrl.close_bracket(False)
    unreal.EditorAssetLibrary.save_loaded_asset(target, False)
```

Verify after the save: read the keys back and compare with the reference (expect 0.000°). Also check that
translations are unchanged and that the loop seam (frame 0 against the last frame) has no jump.
