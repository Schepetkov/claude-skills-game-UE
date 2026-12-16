---
symptom: after enabling Kimodo / AnimGenOffline the cooked Linux dedicated server (or Wasm client) crashes while loading AnimBPs; the editor works fine
engine: "5.9.0"
status: observed
date: 2026-12-16
source: Engine/Plugins/Experimental/MovieSceneAnimMixer/Source/MovieSceneAnimMixerEditor/Private/MovieSceneAnimMixerEditorModule.cpp (GetSequencerMixerTargetRequiredExtensions adds UAnimBlueprintExtension_SequencerMixerTarget); AnimGenOffline.uplugin depends on MovieSceneAnimMixer
---
`AnimGenOffline` (required by `Kimodo`) depends on `MovieSceneAnimMixer`. That plugin's editor module adds
`UAnimBlueprintExtension_SequencerMixerTarget` to the Anim Blueprints it compiles, so the extension ends up in the
cooked AnimBPs. The server and browser targets lack the matching runtime data, and the Linux server hit an array-index
assert while loading two unrelated AnimBPs (a player and a creature).

Fix: keep both plugins out of the `.uproject`. Enable them for a generation session, export the AnimSequence (it does
not depend on the plugins), remove them, then cook. To reproduce: enable both, cook a Linux server and load any map
with a skeletal character.
