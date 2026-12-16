---
symptom: a weapon held in the off hand spins or flips for a few frames in a Kimodo-generated attack clip, then comes back
engine: "5.9.0"
status: observed
date: 2026-12-16
source: "measurement: AnimPose dump of a 1.0 s generated bow-fire clip, per-frame local hand_l step; in-game probe at slomo 0.2"
---
The generated clip turned the off-hand wrist (`hand_l` local) by 25/116/66/... degrees per frame over frames 2–8, up to
175° from frame 0, while the forearm moved at most 8° per frame. In game this showed as ~3500°/s: the bow turned over
in every auto-attack cycle. A pack clip of the same action stayed within 23°. The montage blend and the IK layer were
checked too and did not cause it.

Fix (on the generated clip only): find the window where the local step exceeds ~10°/frame. Replace the rotation keys
inside it with `slerp(K[a], K[b], s) * (slerp(P[a], P[b], s)^-1 * P[i])`, where K is the generated clip, P is a pack
clip of the same action (read only), a and b are the good frames around the window, and s = (i-a)/(b-a). Write them
with `controller.set_bone_track_keys` inside `open_bracket` / `close_bracket`. Result: step ≤ 6°/frame, bow upright
in game frames. Check component space as well: forearm twist can still tilt the hand, ~40° here, which was acceptable.
