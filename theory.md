# Theory: blender-skills

This repository is a pack of 28 agent skills and 45 command-line tools that let an AI coding agent do Blender production work and measure the result. A skill here is a folder with a short `SKILL.md` guide, optional reference pages and Python scripts that run inside Blender. This describes version 2.1.1, commit `164b01d` (16 December 2026).

## The core idea

An agent cannot see a mesh, and Blender's console output is a poor way to tell it what happened. Blender can finish without a crash and still produce a flipped normal, a blank bake or an export with missing objects. The code turns each production step into a small function that returns facts as JSON, then keeps three questions separate:

1. Did the tool run? This is `ok`.
2. Is the asset acceptable? This is `pass`.
3. Does it look right? No number answers this, so a tool renders review images instead.

The prose handles judgement: which tool to choose, how to read a finding, and when a reported defect is intentional. The scripts handle repeatable measurement and editing.

## How it works

**The runner.** `skills/blender-core/scripts/run_in_blender.py` runs under ordinary system Python. `catalog` finds the tools in installed sibling skills, `find_blender` locates the executable, and `main` starts Blender in background mode with factory settings. Blender prints a lot of noise, so tools put their result on one line that starts with `@@JSON@@`. `_forward` extracts those lines as they arrive and keeps the last 15 lines of other output for diagnosing a crash.

Its exit codes are the public contract: 0 means it ran, 1 means execution failed (including bad arguments to the tool itself), 2 means the runner's own request was invalid or Blender could not be started, and 3 means `--require-pass` was given but the last result did not contain `pass: true`.

**The shared helper.** `shared/_bpyx.py` is copied by `tools/sync_shared.py` into every skill that has Blender scripts, so each skill still works when installed alone. A tool defines `run(**kwargs) -> dict` and passes it to `cli`, which parses arguments, calls `run`, optionally saves the scene, and emits the JSON. The same `run` can be imported directly in a live Blender session through a bridge such as MCP (Model Context Protocol).

**One real path.** `tools/smoke_agent.py` packs the npm package, installs it into a temporary folder with spaces in its name, and takes a cube through a delivery:

1. `uv_pack` marks seams on sharp edges, unwraps, and saves `uv.blend`.
2. `build_pbr_material` opens that file in a new Blender process, adds a ceramic material and saves the next checkpoint.
3. `camera_frame` and `composite` each do the same with their own checkpoint.
4. `qa_check` must pass on the final scene, and `render_batch` must write a PNG of the requested size.
5. `export_asset` writes a GLB. `check_export` measures the source mesh, resets its process to an empty scene, imports the GLB and compares the two.
6. The last call sets a budget of 10 triangles for a 12-triangle cube and expects exit code 3. This proves that the gate can reject.

Stages communicate only through saved files and JSON records.

## What to learn from it

**Separate execution from acceptance.** A checker that finds problems has worked correctly, so it returns `ok: true, pass: false`. The agent then knows whether to fix its command or the asset. The rule sits in the final lines of `_forward`:

```python
    if code or failed:
        return 1
    # ... a script that emitted no result also returns 1
    if args.require_pass and (not last or last.get("pass") is not True):
        return 3
    return 0
```

A script that emits nothing is a failure, and a missing `pass` never counts as success.

**Make incomplete checks fail.** `qa_check.py` skips its z-fighting (overlapping coplanar faces) and floating-part tests above `--max-tris`. `_result` computes `"pass": not errors and not skipped`, so a partial inspection cannot become a green light.

**Let the parser describe itself.** `SkillParser.describe` in `_bpyx.py` turns the real argument parser into JSON, including defaults, choices and the Python keyword name of each flag. The guides can therefore say "ask the tool" instead of repeating options that go stale. Argument errors are also returned as JSON with usage text.

**Test the delivery, not the exporter's word.** `check_export.py` re-imports the file. Given `--source-objects`, it compares triangle, skinned-mesh and morph-target counts and world size. With `--frames` it also compares vertex positions on sampled frames. Exporters may split or reorder vertices, so by default it measures nearest distances in both directions. `--track-vertices` adds a stricter mode that fixes the vertex pairing on the first frame. The guide gives the reason: swapped bone weights can pass a rest-pose check.

**Use severity profiles.** In `qa_check.py`, `PROFILES` maps each measurement to error, warning or ignore for `game`, `render`, `print` and `roblox`. Open edges are ignored for a game prop but are an error for a 3D print.

**Prove ownership before replacing anything.** Generators must be safe to run twice in an artist's scene. A name prefix is weak evidence, because an artist may use the same name or duplicate a generated object. The helper records the tool and the name together:

```python
def owns(block, tool):
    """A renamed or duplicated block, or linked library data, is no longer ours to replace."""
    return (block is not None and not block.id_data.library
            and block.get("_bas_created_by") == f"{tool}:{block.name}")
```

Material layers go further, for example in `smart_material.py` and `surface_weather.py`. `layer_materials` copies materials used by unselected objects. The layer stores the original connections as JSON on the material, `check_layer_links` refuses to proceed if someone has rewired them, and `remove_layer` restores them.

**Borrow state and give it back.** Context managers such as `revealed`, `keep_selection`, `keep_settings` and `cycles_device` change the scene for one operation and restore it even after an error. `revealed` addresses a quiet failure: selecting a hidden object does nothing, so hidden LODs (lower-detail versions) would vanish from an export whose report still listed them. `export_asset.run` builds its report from what was actually selected.

**Encode production knowledge where it runs.** Several scripts hold lessons that are easy to miss:

- `_uv_stats` and `uv_pack` treat UV space practically: overlap is estimated on a 128 by 128 grid, and padding is given in pixels at the target resolution.
- `qa_check.run` measures the signed volume of each part from a point on that part. Measuring from the world origin made tiny distant parts look inside out through rounding.
- `bake_maps._isolated` hides unrelated objects during occlusion bakes, because a floor or collision proxy would darken the map.
- `loop_check` tests rotation speed across the loop seam as well as the pose, since matching first and last poses can still hitch. It does not test sliding speed.
- `PRESETS` in `export_asset.py` stores the scale, axis and bone settings for each engine.

**Lint the documentation like code.** `tools/validate_skills.py` checks token budgets, links, script names, counts, versions and helper copies. `tools/trigger_check.py` scores 73 sample requests against the skill descriptions and requires the right skill in the top two. Both passed when I ran them, along with the 26 host-side unit tests.

**Test preservation and rejection.** `tests/run_all.py` gives every Blender test a fresh empty scene, and `tests/fixtures.py` builds most meshes in code. `tests/test_preservation.py` surrounds tools with colliding names, shared materials and invalid inputs, then checks that artist data is unchanged. CI runs the Blender suite on 5.2.3, 5.2.5, 5.3.0 and 5.3.1. I did not run that suite, as Blender is not installed here.

## Traps and limits

- `--save` depends on `ok`, not `pass`. In `cli`, a rejected check with `--save` still writes the file. A saved file is not an approved file.
- Omitting `--objects` falls back to the selection, then to everything visible (`objects` in `_bpyx.py`). Pass exact names.
- Many `run` functions accept `**_`, so a misspelled keyword in a live call is silently ignored. The command line rejects unknown flags.
- `qa_check` can pass with warnings. UV overlap is only ever a warning, and `--no-uv` removes UV checks without adding an entry to `skipped`.
- `check_export` and `batch_process` replace the open scene, so they refuse to run in a live session.
- A background process never sees unsaved edits.
- Path conversion between WSL and Windows covers a fixed list of flags in `convert_rest_paths`. Paths inside JSON or raw expressions are not converted, and a new path flag must be added there.
- A successful Blender re-import does not prove engine behaviour. The guides leave collisions, root motion and compression support to a test in the target engine.
- The trigger check only counts shared words, so it does not show how a real agent chooses.
- CI sets `BAS_SKIP_GPU=1`, which skips tests marked `requires_gpu`.

## How to use it in your own work

Take the contract first. Any heavy application with a scripting interface can use the same pieces: a host-side runner, one marked result line, `ok` separate from `pass`, and a dedicated exit code for rejection.

For a game asset pipeline, use a chain of `qa_check`, `export_asset` and `check_export`, with a new checkpoint after each edit. Set your own profile and budgets. Have a person or a vision-capable model inspect the `review_shots` sheet, then import the file into the actual engine.

For video, apply the same delivery rule. Decode the rendered file and check its size, frame count, cut points and loop seam rather than trusting the render command.

For an agent skill library, keep the entry guide short, load references only when needed, and generate or lint every repeated fact. Add a test in which each gate must fail.

This approach suits repeatable jobs with measurable requirements. It is a poor fit for exploratory sculpting or art direction, where a live session is faster and the measurements say little. For one quick edit, a few lines of `bpy` (Blender's Python API) are cheaper.

## Where to start reading

1. `skills/blender-core/SKILL.md`: the agent's view, with routing and handoff rules.
2. `skills/blender-core/scripts/run_in_blender.py`: the process boundary and exit codes, especially `_forward`.
3. `shared/_bpyx.py`: the tool contract, ownership tags and state restoration.
4. `tools/smoke_agent.py`: a complete delivery in one readable function, `exercise`.
5. `skills/blender-asset-qa/scripts/qa_check.py`: how visual defects become measurements.
6. `skills/blender-export-pipelines/scripts/export_asset.py`: engine presets and honest reporting.
7. `skills/blender-export-pipelines/scripts/check_export.py`: independent verification, including motion.
8. `tests/test_preservation.py`: what being safe in someone else's scene means in practice.
9. `tools/validate_skills.py`: how the guides are kept true.
10. `skills/blender-core/references/api-changes-5x.md`: Blender API changes that commonly break older code.
