---
symptom: a Kimodo section of 0.6–1.2 s with idle pinned at both ends generates almost no motion (the arm barely lifts)
engine: "5.9.0"
status: observed
date: 2026-12-16
source: "measurement: two projects (a spell cast 1.2 s / 0.6 s, a bow shot 1.0 s), generated motion compared with the prompt"
---
With both ends pinned to idle and only a prompt in between, the model keeps the short section close to the pinned
poses. What worked:
1. Generate about 2 s with only the start pinned.
2. Pick the model's own key poses from the best variation (e.g. gather and full extension) and capture them as
   **full-body** keys. Effector-only keys that need a body turn fail as "out of reach".
3. Move the keys to the wanted frames, pin idle on the last frame and generate again.

Also seen:
- A section of N frames exports N+1 keys (30 frames is 1.0 s).
- `start_at_origin = true` left the clip ~4 cm off the idle pose; export with false.
- Pin poses read from an existing clip need `AnimPoseEvaluationOptions.optional_skeletal_mesh` set to the
  character's mesh.
