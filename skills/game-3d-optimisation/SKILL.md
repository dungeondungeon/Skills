---
name: game-3d-optimisation
description: Find and fix what makes a 3D game slow - big fights that chug, frame hitches, too many draw calls, heavy AI or physics - by measuring first, then applying proven fixes (shared materials, pools, MultiMesh, warm-up, update-rate LOD, physics tick and engine). Use when the user says a game "chugs", "stutters", "hitches", "drops frames", wants 60 FPS, or asks for a speed or optimisation pass. Written from a Godot 4 project (Forward+, Vulkan) but the method holds for any engine. Not for 2D UI apps or web pages.
---

# 3D game optimisation

Lessons from the TF2 SS speed passes (Nov 2026: 60 FPS minimum in big fights, Godot 4.7, GTX 1070 Ti).

## 1. Measure before you change anything
- **Set the budget**: 60 FPS = 16.67 ms a frame. Judge the median AND the slow frames (95th percentile, worst frame).
  An average hides hitches; a single 50 ms frame is felt even when the average is 1 ms.
- **Measure in a real window** at the player's resolution, VSync off, `max_fps = 0`. Headless runs cannot time the GPU.
- **Warm up first** (100+ frames), then sample a fixed number of frames. Same seed, same camera, same enemy count every run.
- **Nothing else running**: no other game instance, test run or agent while timing. Numbers swing ±10% between runs anyway;
  only trust a change that beats that.
- **Split the frame into parts**: physics scripts, physics engine, frame scripts, drawing, plus draw calls, objects,
  triangles (main view AND shadows), node count. Do not add engine monitors to GPU time; they overlap.
- **Bisect**: build switches into the profile scene (hide meshes, disable shapes, pause one system, only N fighters).
  "Pause infantry physics: 42 ms -> 18 ms" found the real cost in one run.
- Keep a small throwaway bench scene for a single system (quiet / heavy / after phases); delete it before committing.

## 2. Usual suspects, in the order they paid off
1. **Simulation scripts per actor** (often the biggest part). Look for work repeated every tick by every actor:
   - files or resources loaded in a hot path -> cache them once (a `load()` per shot or per think is a real cost);
   - the same query asked by many actors -> share the answer (squad level, once a frame);
   - **update-rate LOD**: far or off-screen actors think at half or quarter rate; keep near ones at full rate.
2. **Physics tick rate**: 120 -> 60 ticks a second halves physics script cost. Then check the feel (movement, wall
   climb timings) and fix what changed; timers written in ticks may need converting.
3. **Physics engine**: Jolt cut a 33-fighter fight from 28.7 to 16.2 ms of physics in Godot. It changes feel, so it is
   the owner's call after a feel test; never switch it silently. Same for the render thread model (`thread_model=2`).
   Also cap physics steps per frame (Godot `max_physics_steps_per_frame` 2): a slow frame then slows the game a moment
   instead of running 3-4 catch-up steps that make the next frame slow too. Also a feel change: tell the owner.
   **Many small triangles where bodies touch** (tree roots, low caps at boot and hip height) were a third of a heavy
   frame: every triangle near a moving body is tested each step. Swap those parts for capsules and spheres (fit them
   to the mesh and keep triangles where the fit is off), and keep the exact triangle body switched off just for
   the navmesh bake, so enemy routes stay identical (compare a hash of the baked navmesh before and after).
   Result: 1230 -> 240 us per body step; with Jolt and the step cap, a heavy fight went 27.8 -> 6.9 ms median.
4. **Draw calls** (also count SHADOW draws; they were nearly 2x the main view):
   - draws only merge when mesh AND material are the same resource -> share one material per look ("fighters share paint"),
     never `duplicate()` a material per actor just to tint it; use instance uniforms or vertex colour instead;
   - every material parameter write uploads to the GPU -> do not animate per-object material params every frame;
   - small things (effects, debris, grass, bits) -> `cast_shadow = OFF`;
   - chunk size is a trade-off: chunks too small = too many draws; too big = no culling. Measure both ways
     (foliage: 48 m patches were worse than 80 m; ~96 m terrain patches saved a little GPU).
5. **Effects that make nodes per event** (tracers, trails, impacts): a node + material + tween per bullet means hundreds
   of nodes and uploads a second. Replace with:
   - **a pool per level**: fixed slots reused oldest-first, kept on the level so it goes when the level does;
   - **cull before spawning**: too far, off-screen, back of a wall -> skip; cap how many get the full show per frame
     (the player's own shots always do);
   - **MultiMesh for many identical small things** (one draw for all beams): fade on the GPU with a time uniform plus
     per-instance custom data, so a beam costs nothing after it is written. Godot details: buffer stride 20
     (12 transform floats row by row with the origin at the end of each row, 4 colour, 4 custom); instance colour is
     raw so convert sRGB to linear on the CPU; set `custom_aabb` so bounds are never recomputed; squash dead instances
     to a point in the vertex shader.
6. **First-use hitches**: the first time each material/effect is drawn the GPU prepares it (54 ms in one frame).
   Fix: **draw every look once at level start**, tiny or fully faded just in front of the camera, for one frame. The same
   for the first enemy of each type (building rigs/models took 250 ms) -> build one of each kind while the level loads,
   then free it, so caches are warm.

## 3. Rules that keep the fix safe
- Keep gameplay the same: same enemy density, same combat rules, same damage. Speed passes change cost, not the game.
- Every tuning number goes in a data file with a comment, not scattered in code.
- After each change: rerun the profile AND the relevant tests (movement, weapons, net). Report before/after numbers.
- Feel-affecting switches (physics engine, tick rate, threading) need the owner's test; offer, do not decide.
- Write down what you measured (median, 95th, worst, draws) in the commit message or a notes file, so the next pass
  starts from numbers, not guesses.

## 4. Godot gotchas met on the way
- `current_scene` is the level when levels load with `change_scene_to_file`; put per-level pools there.
- Adding a child while the parent is still setting up its children fails silently -> check `is_inside_tree()` and retry
  later, or `call_deferred`.
- A new `class_name` needs an editor rescan; preload by path instead in a shared checkout.
- Do not run a headless import while the editor is open (they race on the import cache).
