## Blender — Headless Command Line Interface

**IMPORTANT. THIS DOCUMENT PROVIDES CRUCIAL BLENDER INSTRUCTIONS. ALWAYS READ THIS ENTIRE DOCUMENT TO THE END OF FILE**

This document covers **driving Blender entirely from the command line, with no GUI**.

**The default workflow is Unity → Blender → Unity.** Unity is the project director; the FBX files live in the
Unity project; Blender does maintenance on them and they go straight back — see **§8**, which covers both
editing a model **in place** (Unity GUID and importer settings preserved, every scene reference survives) and
producing a **new model** (new GUID, importer settings reset).

**But that is the default, not a limit.** Blender here is a general-purpose headless tool: rendering,
geometry, procedural generation with Geometry Nodes, materials and baking, animation, simulation, format
conversion, batch processing — on files anywhere on disk, in or out of a Unity project. If it can be
expressed in `bpy`, it is in scope (**§8.4**). That includes modelling a game asset from scratch from reference
images, as a standard build or measured against them in a parity build (**§8.4b**), and built with professional
hard-surface techniques (**§8.4d**, and the
`bt-blender` skill).

### YOU drive Blender. The user does not.

**No GUI step in this document is ever handed back to the user.** Blender headless is the full application —
`bpy` in `--background` is the *same* API the GUI calls — so anything a modeller could do by clicking, you do
by scripting it:

| You can, entirely headless | Where |
|---|---|
| **Create models from nothing** — lofted sections, lathes, tubes, subdivision cages, modifiers, booleans, curves, procedural Geometry Nodes | §5, §8.4, §8.4d |
| Repair and prepare meshes — cleanup, decimate, LODs, normals, origins, scale, naming | §5 |
| UV unwrap, pack, and bake maps (AO, normal, curvature, lighting) | §8.4 |
| Rig, skin, re-weight, transfer weights, normalize influences, fix vertex groups | §4 |
| Retarget, bake, trim and split animation | §5, §8.4 |
| Author materials and node trees; bake them to textures | §8.4 |
| Simulate cloth, rigidbodies and particles, then bake to geometry/animation | §8.4 |
| Convert and batch-process FBX / glTF / GLB / OBJ / USD / Alembic in any direction | §3, §5, §8.4 |
| **Render** with Cycles/EEVEE — turntables, thumbnails, look-dev frames you then open and judge | §8.4 |
| Model from reference images: a standard build read from traced outlines and checked on an overlay sheet, or a parity build measured against them at stations: width, height and thickness along the part, view by view — with an asset brief first, a world-scale silhouette gate and a review render at the asset's in-game pixel height | §8.4b |
| Research the professional technique when unsure, or when a flaw survives a fix round, and rebuild with it | §8.4c |
| **Build professional hard-surface forms** — lofted rounded sections, subdivision cages with calibrated holding loops, radius-true bevels, clean booleans, smooth shading with sharp design lines only | §8.4d |
| **Work in any asset domain** with tested recipes and helpers — hard surface, vehicles, modular environments and terrain, characters and creatures, rigging and animation, sculpting and retopology, UVs and PBR bakes, Geometry Nodes scatter and instancing, procedural variants, engine export, art style | §8.4e |
| Bake textures cleanly, with the checklist, the artefact table and PBR value sanity checks | §8.4a |
| Round-trip a model in place inside a Unity project, GUID and importer settings intact | §8 |

**"There is no model for that" is not a blocker — build one.** Model it in Blender, or generate the textures
it needs with the generation MCP servers (`web-kie-servers.md`), then bring it into Unity and compose the
level. Placeholder geometry you authored beats a question that stops the job.

**You can see your own output.** Render a frame or a turntable, open the PNG, judge it, and iterate — the same
closed loop as `unity command screenshot` on the Unity side. Decide for yourself whether the asset is right.

> **Yes, Blender is fully headless.** `blender --background --python script.py` is a first-class, long-stable
> workflow — considerably better supported than Unity's equivalent. Every command, operator and snippet in this
> document was executed headless against Blender 5.3.0; measured results are inline.

**Verified against:** Blender **5.3.0** (macOS arm64, build `02f0899d78e3`, 2026-11-10, bundled Python 3.13.13).
Headless startup, including a short introspection script, measured at **~0.9 s**.

> **Changes since 5.1** (each measured on 5.3.0 against what this document recorded on 5.1.2):
> - `-E BLENDER_EEVEE_NEXT` is now accepted as an alias and renders with EEVEE; on 5.1.2 it was silently ignored.
>   An unknown `-E` value prints `Error: engine not found`, renders nothing and exits 1 (§8.4a).
> - glTF export options were renamed: `export_image_add_webp` → `export_image_add_compressed_images` (with
>   `export_compressed_images_type` `WEBP` / `KTX2`), and `at_collection_center` → `collection_center_mode` (§7.1).
> - Geometry Nodes modifier inputs are set through `mod.properties.inputs`; the old `mod["Socket_1"] = …` now
>   raises `TypeError` (§7.1).
> - New: `bpy.ops.wm.spz_import` (Gaussian splats), the LoopTools operators built in (`mesh.relax_edge_loops`,
>   `mesh.space_edge_loops_evenly`), `mesh.primitive_quad_sphere_add`, `constraints.new(type, name=…)`, and the
>   `gpu` module needing `gpu.init()` in `--background` (§7.1).
> - The `bpy` wheel line is `5.3.*` (CPython 3.13, §1).
> - Re-verified unchanged: the exit-code trap (§2), the FBX/glTF operators (§3), §4.2 `reweight.py`, the §4.4–4.6
>   operators and enums, the §5 snippets and the §7 introspection.
> - Corrected while re-verifying: Unity axes for rigs and for files that came out of Unity (`bake_space_transform`,
>   §8.2a), and `ignore_leaf_bones`, which drops real end bones (§8.2a).

---

## 0. The mental model

| | Blender | Unity + Babylon Toolkit |
|---|---|---|
| Role | Anything `bpy` can do — most often fixing/preparing **assets**: meshes, skinning, materials, animation | Compose **scenes/levels**, add interactive components, export interactive glTF |
| Headless | `--background` (mature, no workarounds needed) | `-batchmode -nographics` + the bootstrap in `unity-exporter-cli.md` §4B |
| Scripting | `bpy` Python API — the *same* API the GUI uses | C# via `unity command eval` |
| Typical input | `.blend`, `.fbx`, `.glb`, `.obj`, `.usd` | a Unity project |
| Typical output | a repaired `.fbx` / `.glb` / `.blend` | `.gltf` / `.glb` game level or asset container |

**The default pipeline:** a model **already in the Unity project** → **Blender headless** (maintenance) →
back into the Unity project → compose the level → Babylon Toolkit export → BabylonJS.

Blender can equally be pointed at any file on disk with output anywhere — a downloaded asset, a scratch
`.blend`, a folder of FBXs, straight to `.glb` for the web (§8.4).

Two important properties:

- **No licence of any kind.** Blender is GPL. There is no seat, no activation, no `license.json`, nothing to
  gate features — unlike the Toolkit's Pro gate (`unity-exporter-cli.md` §0).
- **The API is not a reduced "batch" API.** `bpy` in `--background` is the same API the GUI runs. What differs
  is *context*: some operators need an explicit context, and anything that depends on a window/screen is
  unavailable (see §6).

---

## 1. Install

### Check first

```bash
# macOS
/Applications/Blender.app/Contents/MacOS/Blender --version
# Linux / Windows (if on PATH)
"$BLENDER" --version
```

### Where the executable lives

| Platform | Path |
|---|---|
| macOS | `/Applications/Blender.app/Contents/MacOS/Blender` |
| Windows | `C:\Program Files\Blender Foundation\Blender <ver>\blender.exe` |
| Linux (tar.xz) | `<extracted>/blender` |
| Linux (snap/apt/flatpak) | `blender` on `PATH` |

> **macOS: the `.app` is not the binary.** `open -a Blender` will not accept `--background`. You must call the
> executable inside the bundle. Name it once and use `"$BLENDER"` in every command:
> ```bash
> BLENDER=/Applications/Blender.app/Contents/MacOS/Blender   # macOS; Windows/Linux keep their install path
> ```

### Install methods

| Platform | Command |
|---|---|
| macOS | `brew install --cask blender`, or the `.dmg` from blender.org |
| Windows | `winget install BlenderFoundation.Blender`, or `choco install blender` |
| Linux | `sudo snap install blender --classic`, `sudo apt install blender`, or the official `tar.xz` (**preferred** — distro packages lag badly) |
| Docker/CI | official `tar.xz` extracted into the image — no display server needed |

**Pick a specific version rather than "latest".** Add-on operator names and enum values do change between
major versions (§7 has a real example). Pin the version in CI.

### Option B — `bpy` as a pip module (no Blender app at all)

Blender publishes itself to PyPI as a Python module — ideal for CI containers:

```bash
python3 -m pip install "bpy==5.3.*"   # the line this document was verified on; the 5.3.0 wheels are CPython 3.13 only
python3 -c "import bpy; print(bpy.app.version_string)"
```

Then write plain Python instead of `blender --background --python`:

```python
import bpy
bpy.ops.wm.open_mainfile(filepath="asset.blend")
# ... same bpy API as everything below ...
bpy.ops.wm.save_as_mainfile(filepath="out.blend")
```

> **Caveats:** the wheel is pinned to one exact CPython minor version (3.13 today), it is a large download,
> and a few GUI-adjacent modules are absent. For most agent work the real binary is simpler and matches what
> artists run. Use `bpy` when you cannot install an application into the image.

---

## 2. The command line

```bash
blender [blender-args] [file.blend] [more-args] -- [your script's argv]
```

### The flags that matter for headless work

| Flag | Does |
|---|---|
| `-b`, `--background` | **Run with no GUI.** The core flag |
| `-P <file>`, `--python <file>` | Run a Python script file |
| `--python-expr "<code>"` | Run an inline expression — may be a complete multi-line script |
| `--python-exit-code <n>` | **Exit with `<n>` if the script raises.** `0` disables. Without this a crashed script still exits 0 |
| `--factory-startup` | Ignore user prefs, startup file and enabled add-ons — **use in CI for reproducibility** |
| `--addons a,b,c` | Enable extra add-ons (comma separated, no spaces) |
| `--python-use-system-env` | Allow `PYTHONPATH` etc. (isolated by default) |
| `--python-use-user-env` | Allow the user's `site-packages` |
| `-y` / `-Y` | Enable / disable automatic script execution (**disabled by default**) |
| `--offline-mode` / `--online-mode` | Force network policy, overriding preferences |
| `--log "<match>"`, `--debug` | Diagnostics |
| `--` | **Everything after this is ignored by Blender** and handed to your script via `sys.argv` |
| `-t <n>`, `--threads <n>` | Thread count; `0` = auto |

### The canonical invocation

```bash
"$BLENDER" --background --factory-startup --python-exit-code 1 \
        --python /path/to/script.py -- arg1 arg2
```

**Use all four every time.** `--factory-startup` stops a user's prefs from changing behaviour;
`--python-exit-code 1` is what makes failures detectable at all.

**`--factory-startup` still loads the default scene.** On 5.3.0 a script starts with `Camera`, `Cube` and `Light`
already in `bpy.data.objects` (measured). A script that builds or imports a model must start from an empty file,
or the Cube is exported with it and spoils every measurement:

```python
bpy.ops.wm.read_factory_settings(use_empty=True)   # first line of any build/import script
```

### Reading your own arguments

```python
import sys
argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
```

*Verified: `-- hello world` → `['hello', 'world']`.*

### Exit codes — the trap

**A Python exception does not fail the process by default.** Blender prints the traceback and exits `0`.
Always pass `--python-exit-code`:

```bash
"$BLENDER" -b --factory-startup --python-exit-code 1 --python fix.py -- in.fbx out.fbx
echo "exit=$?"      # non-zero only because of --python-exit-code
```

*Verified on 5.3.0:* a script that only raises exits **0** without the flag and **1** with it.

### Opening a file

```bash
"$BLENDER" -b asset.blend --factory-startup --python-exit-code 1 --python script.py
```

…or open it *inside* the script, which is more explicit. `open_mainfile` opens `.blend` files only; use the
import operators for FBX/glTF (§3):

```python
bpy.ops.wm.open_mainfile(filepath="asset.blend")
```

---

## 3. Import / export — what this build actually has

Enumerate rather than assume; operator names moved in 5.x:

```python
print(sorted(n for n in dir(bpy.ops.import_scene) if not n.startswith('_')))
print(sorted(n for n in dir(bpy.ops.export_scene) if not n.startswith('_')))
print(sorted(n for n in dir(bpy.ops.wm) if 'import' in n or 'export' in n))
```

*Verified on 5.3.0:*

| Format | Import | Export |
|---|---|---|
| **FBX** | `bpy.ops.wm.fbx_import` (native, new in 5.x) **or** `bpy.ops.import_scene.fbx` (add-on) | `bpy.ops.export_scene.fbx` |
| **glTF / GLB** | `bpy.ops.import_scene.gltf` | `bpy.ops.export_scene.gltf` |
| OBJ | `bpy.ops.wm.obj_import` | `bpy.ops.wm.obj_export` |
| STL | `bpy.ops.wm.stl_import` | `bpy.ops.wm.stl_export` |
| PLY | `bpy.ops.wm.ply_import` | `bpy.ops.wm.ply_export` |
| USD | `bpy.ops.wm.usd_import` | `bpy.ops.wm.usd_export` |
| Alembic | `bpy.ops.wm.alembic_import` | `bpy.ops.wm.alembic_export` |
| SPZ (Gaussian splats, new in 5.3) | `bpy.ops.wm.spz_import` | — |
| `.blend` | `bpy.ops.wm.open_mainfile` | `bpy.ops.wm.save_as_mainfile` |

`bpy.ops.wm` on 5.3.0 also lists `otio_import` / `otio_export` (OpenTimelineIO), the Grease Pencil SVG/PDF
operators and `collection_export_all`. The glTF exporter's 5.3 option renames are in §7.1.

> **Blender 5.x has two FBX importers.** The native `bpy.ops.wm.fbx_import` is faster; the legacy
> `bpy.ops.import_scene.fbx` has more options and is what most existing scripts use. They take **different
> keyword arguments** — do not swap one for the other without checking. `import_scene.fbx` is verified working
> in this document.

```python
bpy.ops.export_scene.fbx(filepath=out, use_selection=False, add_leaf_bones=False)
bpy.ops.export_scene.gltf(filepath=out, export_format='GLB')
```

`add_leaf_bones=False` matters for a Unity/Toolkit round trip — leaf bones show up as extra junk bones.

---

## 4. Skin weights headless — the main event

**All of this is verified working in `--background`.** Weight *painting* in the GUI sense is a brush over a
viewport, which does not exist headless — but every operation that painting produces is available as data
manipulation or an operator, which is what you actually want for automation because it is deterministic.

### 4.1 The four ways to (re)build weights

| Approach | API | Use when |
|---|---|---|
| **Automatic weights** | `bpy.ops.object.parent_set(type='ARMATURE_AUTO')` | Rebuilding skinning from scratch against an armature — the closest thing to "re-paint this model" |
| **Direct assignment** | `vgroup.add(indices, weight, 'REPLACE'/'ADD'/'SUBTRACT')` | Precise, scriptable edits. **No operator context needed — most reliable headless** |
| **Weight transfer** | `bpy.ops.object.data_transfer(data_type='VGROUP_WEIGHTS', …)` | Copying good weights onto a retopo/LOD/variant mesh |
| **Cleanup operators** | `vertex_group_clean`, `vertex_group_limit_total`, `vertex_group_normalize_all`, `vertex_group_mirror` | Making weights engine-legal (see §4.4) |

### 4.2 Re-paint an FBX or .blend — verified end to end

Saved as `reweight.py`:

```python
import bpy, sys, os

argv = sys.argv[sys.argv.index("--") + 1:]
src, dst = argv[0], argv[1]
only = argv[2] if len(argv) > 2 else None      # optional: re-paint just this mesh name

# --- load (any supported format) ---
bpy.ops.wm.read_factory_settings(use_empty=True)
ext = os.path.splitext(src)[1].lower()
if   ext == ".blend": bpy.ops.wm.open_mainfile(filepath=src)
elif ext == ".fbx":   bpy.ops.import_scene.fbx(filepath=src)
elif ext in (".glb", ".gltf"): bpy.ops.import_scene.gltf(filepath=src)
else: raise SystemExit("unsupported input: " + ext)

arm = next((o for o in bpy.data.objects if o.type == 'ARMATURE'), None)
if arm is None: raise SystemExit("no armature found - nothing to skin to")
meshes = [o for o in bpy.data.objects if o.type == 'MESH' and (only is None or o.name == only)]
if not meshes: raise SystemExit("no mesh to re-paint" + (f" named {only}" if only else ""))

def world_bounds(o):
    pts = [o.matrix_world @ v.co for v in o.data.vertices]
    if not pts: return [0.0] * 6
    return [min(p[i] for p in pts) for i in range(3)] + [max(p[i] for p in pts) for i in range(3)]

def run(op, obj, **kw):
    # Operators never raise when cancelled - they return {'CANCELLED'}. Check every one.
    with bpy.context.temp_override(active_object=obj, object=obj, selected_objects=[obj], selected_editable_objects=[obj]):
        result = op(**kw)
    if 'FINISHED' not in result: raise SystemExit(f"{op.idname()} was cancelled on {obj.name}")

for mesh in meshes:
    before = world_bounds(mesh)
    # --- RE-PAINT: drop weights AND the old skin, detach keeping the world transform ---
    for g in list(mesh.vertex_groups): mesh.vertex_groups.remove(g)
    for m in [m for m in mesh.modifiers if m.type == 'ARMATURE']: mesh.modifiers.remove(m)
    run(bpy.ops.object.parent_clear, mesh, type='CLEAR_KEEP_TRANSFORM')
    bpy.ops.object.select_all(action='DESELECT')
    mesh.select_set(True); arm.select_set(True)
    bpy.context.view_layer.objects.active = arm      # armature must be ACTIVE
    if 'FINISHED' not in bpy.ops.object.parent_set(type='ARMATURE_AUTO', keep_transform=True):
        raise SystemExit(f"parent_set was cancelled on {mesh.name}")
    # --- make them engine-legal ---
    run(bpy.ops.object.vertex_group_clean, mesh, limit=0.01, group_select_mode='ALL')
    run(bpy.ops.object.vertex_group_limit_total, mesh, limit=4, group_select_mode='ALL')
    run(bpy.ops.object.vertex_group_normalize_all, mesh, lock_active=False)
    # --- verify BEFORE writing ---
    bad = sum(1 for v in mesh.data.vertices if abs(sum(g.weight for g in v.groups) - 1.0) > 1e-4)
    moved = max(abs(x - y) for x, y in zip(before, world_bounds(mesh)))
    print(f"{mesh.name}: groups={len(mesh.vertex_groups)} not-normalised={bad} bounds-shift={moved:.6f}")
    if bad: raise SystemExit(f"weights failed to normalise on {mesh.name}")
    if moved > 1e-4: raise SystemExit(f"world bounds changed on {mesh.name} - refusing to write")

# --- save (an unknown extension is an error, never a silent no-op) ---
e = os.path.splitext(dst)[1].lower()
if   e == ".blend": bpy.ops.wm.save_as_mainfile(filepath=dst)
elif e == ".fbx":   bpy.ops.export_scene.fbx(filepath=dst, add_leaf_bones=False)
elif e == ".glb":   bpy.ops.export_scene.gltf(filepath=dst, export_format='GLB')
elif e == ".gltf":  bpy.ops.export_scene.gltf(filepath=dst, export_format='GLTF_SEPARATE')
else: raise SystemExit("unsupported output: " + e)
if not os.path.exists(dst): raise SystemExit("nothing was written to " + dst)
print("wrote", dst)
```

```bash
"$BLENDER" -b --factory-startup --python-exit-code 1 --python reweight.py -- in.fbx out.glb
```

*Verified run (Blender 5.3.0):* the KayKit Adventurers `Knight.fbx` (9 meshes, 1 rig of 23 bones) — every mesh re-painted onto 23 groups, every `bounds-shift=0.000000`, 0 vertices failed to normalise; written to `.glb`, `.fbx` and `.blend` in ~1.1 s each, and the re-imported GLB carries an Armature modifier and 23 groups on all 9 meshes. (The importer also adds an `Icosphere` in a `glTF_not_exported` collection: its bone-display shape, not part of the model.) The previous version of this script re-painted only the first mesh and rotated it 90° by re-parenting it without clearing the old parent; the `parent_clear(CLEAR_KEEP_TRANSFORM)` + removed Armature modifier + bounds check are what prevent that.

### 4.3 Direct weight editing — no operator, no context

The most reliable headless primitive. Nothing about it needs a window:

```python
vg  = mesh.vertex_groups["Bone_Upper"]          # or mesh.vertex_groups.new(name="Bone_Upper")
idx = [v.index for v in mesh.data.vertices if v.co.z > 0.5]
vg.add(idx, 1.0, 'REPLACE')                     # also 'ADD', 'SUBTRACT'
vg.remove([v.index for v in mesh.data.vertices if v.co.z < -0.9])

# read a single weight (raises if the vertex is not in the group)
try:    w = vg.weight(vertex_index)
except RuntimeError: w = 0.0
```

Falloff by distance — a scripted equivalent of a soft brush:

```python
import mathutils
centre, radius = mathutils.Vector((0,0,0.5)), 0.4
for v in mesh.data.vertices:
    d = (v.co - centre).length
    if d < radius:
        vg.add([v.index], 1.0 - (d / radius), 'REPLACE')   # linear falloff
```

### 4.4 Making weights engine-legal for BabylonJS

glTF and most runtimes cap influences at **4 per vertex** and expect normalised weights.

| Operator | Effect |
|---|---|
| `bpy.ops.object.vertex_group_clean(limit=0.01, group_select_mode='ALL')` | Drop near-zero weights that waste influence slots |
| `bpy.ops.object.vertex_group_limit_total(limit=4, group_select_mode='ALL')` | Cap influences per vertex at 4 |
| `bpy.ops.object.vertex_group_normalize_all(lock_active=False)` | Make each vertex sum to 1.0 |
| `bpy.ops.object.vertex_group_mirror(use_topology=False)` | Mirror `.L` ↔ `.R` groups |
| `bpy.ops.object.vertex_group_smooth(factor=0.5, repeat=1)` | Smooth harsh transitions |

**Order matters:** `clean` → `limit_total` → `normalize_all`. Normalising first then limiting leaves the sums
wrong again.

Always verify before writing the file:

```python
bad  = sum(1 for v in mesh.data.vertices if abs(sum(g.weight for g in v.groups) - 1.0) > 1e-4)
over = sum(1 for v in mesh.data.vertices if len(v.groups) > 4)
assert bad == 0 and over == 0, f"not engine-legal: {bad} unnormalised, {over} over-influenced"
```

### 4.5 Weight transfer between meshes

For retopo, LODs, or outfit variants:

```python
bpy.ops.object.select_all(action='DESELECT')
dst.select_set(True)
src.select_set(True)
bpy.context.view_layer.objects.active = src        # ACTIVE = SOURCE
bpy.ops.object.data_transfer(
    data_type='VGROUP_WEIGHTS',
    vert_mapping='POLYINTERP_NEAREST',
    layers_select_src='ALL',
    layers_select_dst='NAME')
```

> **Gotcha, hit and verified.** `use_reverse_transfer=True` **swaps which enum set each argument is validated
> against**, so a correct-looking call fails with
> `enum "ALL" not found in ('ACTIVE','NAME','INDEX')`. Prefer the forward form above — active object is the
> **source**, selected objects are destinations.

Enum values on 5.3.0 (introspected, not remembered; unchanged from 5.1.2, and the `use_reverse_transfer` error
above still reproduces):

| Property | Values |
|---|---|
| `data_type` | `VGROUP_WEIGHTS`, `COLOR_VERTEX`, `COLOR_CORNER`, `UV`, `CUSTOM_NORMAL`, `SHARP_EDGE`, `SEAM`, `CREASE`, `BEVEL_WEIGHT_VERT/EDGE`, `SMOOTH`, `FREESTYLE_EDGE/FACE` |
| `vert_mapping` | `TOPOLOGY`, `NEAREST`, `EDGE_NEAREST`, `EDGEINTERP_NEAREST`, `POLY_NEAREST`, `POLYINTERP_NEAREST`, `POLYINTERP_VNORPROJ` |
| `layers_select_src` | `ACTIVE`, `ALL`, `BONE_SELECT`, `BONE_DEFORM` |
| `layers_select_dst` | `ACTIVE`, `NAME`, `INDEX` |
| `mix_mode` | `REPLACE`, `ABOVE_THRESHOLD`, `BELOW_THRESHOLD`, `MIX`, `ADD`, `SUB`, `MUL` |

Use `POLYINTERP_NEAREST` for differing topology, `TOPOLOGY` only when vertex counts match exactly.

### 4.6 Inspecting weights (report before you change anything)

```python
def report(o):
    per_group, over = {}, 0
    for v in o.data.vertices:
        if len(v.groups) > 4: over += 1
        for g in v.groups:
            n = o.vertex_groups[g.group].name
            per_group.setdefault(n, []).append(g.weight)
    for n, w in sorted(per_group.items()):
        print(f"  {n:24} verts={len(w):5} min={min(w):.3f} max={max(w):.3f} avg={sum(w)/len(w):.3f}")
    print(f"  vertices with >4 influences: {over}")
report(mesh)
```

*Verified on 5.3.0:* the §4.3 direct edits, the §4.4 operators and checks, the §4.5 forward transfer
(`FINISHED`, 3 of 3 groups copied onto a stripped copy of a KayKit body mesh) and this report all ran unchanged.

---

## 5. Other headless asset work

```python
# --- Transform / scale fixes (FBX unit mismatches) ---
obj.scale = (0.01, 0.01, 0.01)
with bpy.context.temp_override(object=obj, active_object=obj, selected_objects=[obj]):
    assert 'FINISHED' in bpy.ops.object.transform_apply(location=False, rotation=True, scale=True), 'transform_apply was cancelled'

# --- Mesh cleanup: weld (merge by distance) WITHOUT losing the shading ---
# Apply scale first: the distance is in the mesh's own units. Then give every face corner its old
# normal back - the merge keeps faces and their corners in order, so it is a straight copy.
import bmesh
saved = [tuple(c.vector) for c in mesh.data.corner_normals]
faces = len(mesh.data.polygons)
bm = bmesh.new(); bm.from_mesh(mesh.data)
bmesh.ops.remove_doubles(bm, verts=bm.verts, dist=1e-4)
bm.to_mesh(mesh.data); bm.free()
assert len(mesh.data.polygons) == faces, 'weld removed faces - the saved corner normals no longer line up'
mesh.data.normals_split_custom_set(saved)

# --- Decimate for an LOD, then put the source's custom normals back ---
src = mesh.copy(); src.data = mesh.data.copy(); bpy.context.scene.collection.objects.link(src)
m = mesh.modifiers.new("Decimate", 'DECIMATE'); m.ratio = 0.5
dt = mesh.modifiers.new("KeepNormals", 'DATA_TRANSFER'); dt.object = src
dt.use_loop_data = True; dt.data_types_loops = {'CUSTOM_NORMAL'}; dt.loop_mapping = 'NEAREST_POLYNOR'
with bpy.context.temp_override(object=mesh, active_object=mesh, selected_objects=[mesh]):
    for name in (m.name, dt.name):
        assert 'FINISHED' in bpy.ops.object.modifier_apply(modifier=name), 'modifier_apply was cancelled'
bpy.data.objects.remove(src)

# --- Measure on evaluated world-space vertices, never bound_box or dimensions ---
dg = bpy.context.evaluated_depsgraph_get(); ev = mesh.evaluated_get(dg); me = ev.to_mesh()
pts = [ev.matrix_world @ v.co for v in me.vertices]; ev.to_mesh_clear()
size = [max(p[i] for p in pts) - min(p[i] for p in pts) for i in range(3)]

# --- Recalculate normals ---
bpy.context.view_layer.objects.active = mesh
with bpy.context.temp_override(object=mesh, active_object=mesh, selected_objects=[mesh]):
    assert 'FINISHED' in bpy.ops.object.mode_set(mode='EDIT'), 'mode_set was cancelled'
    assert 'FINISHED' in bpy.ops.mesh.select_all(action='SELECT'), 'select_all was cancelled'
    assert 'FINISHED' in bpy.ops.mesh.normals_make_consistent(inside=False), 'normals_make_consistent was cancelled'
    assert 'FINISHED' in bpy.ops.object.mode_set(mode='OBJECT'), 'mode_set was cancelled'

# --- Animation: list actions ---
for a in bpy.data.actions:
    print(a.name, a.frame_range)

# --- Format conversion one-liner ---
# blender -b in.fbx is NOT valid; import inside the script instead.
```

*Verified on 5.3.0* (the KayKit glTF streetlight and the re-painted `Knight_Body`, both with split vertices and
custom normals):

| Step | Plain | With the recipe above |
|---|---|---|
| Weld at 0.1 mm | streetlight 190 → 93 verts, 333 of 528 face corners now > 5° off their source normal (max 66°); `Knight_Body` 2548 of 3864 (max 161°) | 0 corners off, max 0.0° |
| Decimate COLLAPSE 0.5 | `has_custom_normals` stays `True`, but the values are scrambled: median 12.3° off the source on a bevelled, weighted-normal cylinder, 23.2° on `Knight_Body` | Data Transfer brings the median back to 0.0° |
| Measure a rotated sphere (r = 1 m) | `bound_box` corners give a 3.35 × 3.35 × 2.73 m span, `dimensions` 2 × 2 × 2 | Evaluated world vertices: 1.995 × 1.995 × 1.996 m, the truth |

`bound_box` is the *local* box, so a rotated object's world box is too big, and `o.data.vertices` ignores
modifiers. Every size, station and gate in this document is measured on evaluated world-space vertices.
Keep the weld's face-count assertion: run in the wrong order (scaled to 1/100 first, then welded at 0.1 mm) the
same body mesh lost faces, and the assertion stopped the script before it wrote broken normals.

**Batch a whole folder:**

```bash
for f in assets/*.fbx; do
  "$BLENDER" -b --factory-startup --python-exit-code 1 --python reweight.py \
    -- "$f" "out/$(basename "${f%.fbx}").glb" || echo "FAILED: $f"
done
```

---

## 6. Headless gotchas

| Gotcha | Detail |
|---|---|
| **Exceptions exit 0** | Always pass `--python-exit-code 1`, or CI will treat a crash as success |
| **Operators need context** | Many `bpy.ops` read `bpy.context`. Select objects and set `view_layer.objects.active` first, or use `with bpy.context.temp_override(...)` |
| **Prefer data over operators** | `vgroup.add(...)`, `mesh.data.vertices[...]` need no context and never fail on it. Reach for operators only when there is no data equivalent |
| **`--factory-startup` changes behaviour** | It disables non-default add-ons. If a script needs one, add `--addons <name>` |
| **Auto-exec is off by default** | Drivers and startup scripts embedded in a `.blend` do not run unless you pass `-y` |
| **macOS `.app` is not the binary** | `open -a Blender` cannot take `--background` |
| **Operator names/enums move between versions** | Pin the version; introspect with `get_rna_type().properties[...].enum_items` rather than trusting memory |
| **Modes are global** | `bpy.ops.object.mode_set(mode='OBJECT')` before switching objects, or operators fail confusingly |
| **No viewport-dependent ops** | Brush painting, viewport render, screen operators are unavailable. Every *result* is reachable through data or non-viewport operators |
| **`bpy.context.active_object` can be `None`** | After `read_factory_settings(use_empty=True)` nothing is active |
| **`--factory-startup` keeps the default Cube** | `Camera`, `Cube` and `Light` are loaded (5.3.0). Start build and import scripts with `read_factory_settings(use_empty=True)` (§2) |
| **`bound_box` and `dimensions` lie** | They are local and ignore rotation and, for `o.data`, modifiers. Measure evaluated world-space vertices (§5) |
| **Weld and decimate break custom normals** | Restore them as in §5; both measured on 5.3.0 |
| **A partial context override cancels quietly** | `shade_smooth_by_angle` with only `object=` returned `{'CANCELLED'}` and marked 0 edges; with the full override below it returned `{'FINISHED'}` and marked 64 of 96 edges sharp on a 32-sided cylinder |
| **Look nodes up by `type`, not name** | `next(n for n in nt.nodes if n.type == 'BSDF_PRINCIPLED')` — display names are translated in non-English UIs and renamed by users |
| **A script argument that starts with `-`** | `argparse` (Python 3.13) accepts `--offset -0.28`, but rejects `--offset -0.28,0,1` with `expected one argument`. Write `--offset=-0.28,0,1` |

Operators do not raise when they are cancelled — they return {'CANCELLED'} and the script carries on. Check the return value of every bpy.ops call.

**Context override pattern** for an operator that insists on one:

```python
with bpy.context.temp_override(object=mesh, active_object=mesh, selected_objects=[mesh],
                               selected_editable_objects=[mesh]):
    bpy.ops.object.vertex_group_normalize_all(lock_active=False)
```

### 6.1 Modelling, bake and export traps (re-verified on 5.3.0)

Each was rebuilt from scratch on Blender 5.3.0 and measured. The domain references (§8.4e) carry the full
recipes; this table is the short list.

| Trap | Measured on 5.3.0 | Do this |
|---|---|---|
| `bmesh.ops.inset_individual` without normals | Without `normal_update()` first, it does nothing (ring area 0). Without `use_even_offset`, a 0.3 inset gave 0.212 per side; with both, 0.300 | `bm.normal_update()`, then `use_even_offset=True` |
| Bump node `Distance` default 0.001 | A noise bump baked to a nearly flat normal map: red channel std 0.0035 (under one 8-bit step); `Distance` 0.01 gave std 0.034 | Set `Distance` to the real relief depth in metres before a bake |
| `mesh.materials.clear()` | Face material indices `[0, 1, 2, 0, 1, 2]` all became 0 | Replace slots in place (`mesh.materials[i] = new`) |
| UV pack margin is per island side | `margin` 8 / 256 left 16 px between islands and 8 px to the border | Pass the bake padding; the gutter comes out at twice it |
| glTF KTX2 always writes a PNG fallback | KTX2 export wrote `.ktx2` 20,122 B **and** `.png` 197,818 B even with `export_compressed_images_fallback=False`: GLB 219,520 B vs 199,200 B PNG only; WebP 42,864 B | `export_image_format='WEBP'` for size; KTX2 through the Toolkit or a glTF post-process |
| Alpha mode comes from the render method and the alpha wiring | `DITHERED` and `BLENDED` with alpha < 1 both export `alphaMode` `BLEND`; alpha 1 exports `OPAQUE`; alpha through a Round or Greater Than node exports `MASK` | Wire a clip through Round / Greater Than for cut-outs; keep alpha 1 on opaque materials |
| A new material is double-sided in glTF | `use_backface_culling` defaults to False, so `doubleSided: true` is written; True removes it | Set `use_backface_culling = True` on closed meshes |
| Decimate `ratio` counts triangles | Ratio 0.5 on a 32 x 32 UV sphere: 992 triangles (0.500), but 713 faces (0.696 of the faces) | Budget LODs in triangles (`len(mesh.loop_triangles)`) |
| An object created in a script is not exported until the view layer updates | Exported straight after linking: FBX 4,060 B / GLB 132 B, 0 meshes on re-import; after `view_layer.update()`: 11,276 B / 1,408 B, the mesh present | `bpy.context.view_layer.update()` before selecting and exporting |
| `matrix_world` is stale after setting `location` | Translation still (0, 0, 0) after `obj.location = …`; a child read 1 m off; a re-origin built on it moved geometry 3 m | `view_layer.update()` before reading `matrix_world` |
| QuadriFlow limits | Refuses small meshes: a 2 mm blob remeshed, 1 mm and a 1.75 cm biped returned `CANCELLED` (the edge-length scale, not the face count). Symmetry leaves the seam open (116, 224 and 144 open edges in three runs). Only `mode='FACES'` honours its target: `RATIO` and `EDGE` fell back to the default 4,000-face target (3,450 faces); `FACES` 800 gave 735 | Scale small parts up to about 1.8 m and back; weld the seam after a symmetric run; pass `mode='FACES'` with `target_faces` |
| Rigify generation | `pose.rigify_generate` under `temp_override` raised `AssertionError`; called plainly it finished (222 bones, 35 deform). A `read_factory_settings` after enabling the add-on broke generation for the rest of the process | Enable Rigify once per process, call the operator without an override, build the deform-only game skeleton from it |
| Sculpt operators crash headless | `sculpt.mesh_filter` exited with SIGSEGV (139) | Multires + Displace modifiers (worked: 7,938 vertices) instead of sculpt operators |
| Bone-heat weighting fails on size and gaps | Plain heat on a 1.75 m body: up to 6 influences, 194 vertices over 4; at 1.75 cm every one of 13,014 vertices unweighted; a floating box left 8 unweighted | Bind at human scale through a proxy, fill unweighted vertices, limit to 4 and normalise (bt-blender `rigging_tools.bind_auto`) |
| One action on several objects shares one slot | Six objects assigned one action plainly share one slot and one F-curve set; the glTF wrote 6 channels, all with the last object's motion | Give each object its own slot (`rigging_tools.use_action`) before keying |
| glTF `ACTIONS` mode exports every action | It wrote `[AuthoringScratch, Run, Walk]`, scratch included; `NLA_TRACKS` wrote only the stashed `[Walk, Run]` | Stash clips on NLA tracks, export with `export_animation_mode='NLA_TRACKS'` |
| The glTF importer leaves the first frame applied | An imported object sat at its frame-1 value (1, 0, 1) instead of its rest (1, 0, 0) | Reset to the rest pose before measuring (`rigging_tools.gltf_rest`) |
| FBX take count follows the action options | All-actions wrote 6 takes for 3 objects x 2 actions; NLA strips with the stashed tracks muted wrote 0, unmuted 6; `bake_anim_use_all_actions=False, bake_anim_use_nla_strips=False` wrote 1 scene take | For one clip per file use the scene take; for rigs, all actions on the armature only |

One trap reported elsewhere did not reproduce and is left out: QuadriFlow gave identical results in 15 runs of
the same input (no non-determinism with a fixed seed).

---

## 7. Verify the API before you rely on it

Names and enums change between Blender majors. Introspect, do not guess:

```python
# does this operator exist in this build?
print(hasattr(bpy.ops.object, "vertex_group_limit_total"))

# what enum values does this argument actually accept?
rna = bpy.ops.object.data_transfer.get_rna_type()
print([e.identifier for e in rna.properties["vert_mapping"].enum_items])

# full signature and docstring
print(bpy.ops.object.data_transfer.__doc__)
```

*This is how the §4.5 enum table was produced — and how the `use_reverse_transfer` gotcha was found.*

### 7.1 Blender 5.x API changes — what code from memory gets wrong

Old tutorials and model memory are mostly Blender 3.x–4.0. Every row below was checked on 5.3.0 by
introspection (`bl_rna` properties and enums, operator existence) and, where marked *ran*, by running it. Rows
that did not verify were dropped.

| Old (fails or misleads on 5.3.0) | Use on 5.3.0 |
|---|---|
| `mesh.use_auto_smooth`, `mesh.auto_smooth_angle`, `mesh.calc_normals_split()` | Gone. Smooth by angle with `bpy.ops.object.shade_smooth_by_angle(angle=…, keep_sharp_edges=…)` (full context override, §6) or the Smooth by Angle modifier (`bpy.ops.object.shade_auto_smooth`); read normals from `mesh.corner_normals` (`mesh.normals_domain` says which domain) |
| Custom normals need Auto Smooth | `mesh.normals_split_custom_set(...)` works directly; `mesh.has_custom_normals` reports it (*ran*) |
| `edge.bevel_weight`, `edge.crease` | Gone from `MeshEdge`. Use the edge attributes `bevel_weight_edge` and `crease_edge` (`bm.edges.layers.float.new('bevel_weight_edge')`); the Bevel modifier's `edge_weight` defaults to `bevel_weight_edge` and `limit_method='WEIGHT'` reads it (*ran*: 6 → 14 faces with 4 weighted edges). `edge.use_edge_sharp` still works (it wraps `sharp_edge`) |
| `mesh.face_maps` | Gone. Use a boolean face attribute |
| Boolean `solver='FAST'` | `FLOAT`; the enum is `FLOAT`, `EXACT`, `MANIFOLD` (see §8.4d for MANIFOLD's silent failure) |
| `node_group.inputs.new(...)` / `.outputs.new(...)` | `node_group.interface.new_socket(name, in_out='INPUT', socket_type='NodeSocketFloat')` |
| `mod["Socket_1"] = 0.25` on a Geometry Nodes modifier | Raises `TypeError` on 5.3.0. Use `getattr(mod.properties.inputs, socket.identifier).value = 0.25`; its `type` is `VALUE` / `ATTRIBUTE` (*ran*) |
| `scene.node_tree` (compositor) | Gone; use `scene.compositing_node_group` (5.3 adds a stack, `scene.compositor_effects`) |
| `material.use_nodes = True`, `world.use_nodes = True` | Unnecessary: `bpy.data.materials.new()` already has a Principled BSDF and Material Output. Setting it warns "expected to be removed in Blender 6.0" (*ran*) |
| Principled inputs `Specular`, `Emission`, `Clearcoat`, `Subsurface`, `Transmission`, `Sheen` | `Specular IOR Level`, `Emission Color`, `Coat Weight`, `Subsurface Weight`, `Transmission Weight`, `Sheen Weight` (`Thin Wall` and `Diffuse Roughness` also exist) |
| `CompositorNodeMixRGB` | Gone (the shader-side `ShaderNodeMix` remains) |
| Engine `BLENDER_EEVEE_NEXT` in Python | `scene.render.engine` accepts only `BLENDER_EEVEE` (the CLI `-E` still takes the old name, §8.4a) |
| `material.blend_method`, `material.shadow_method` | `blend_method` is deprecated ("use `surface_render_method`": `DITHERED` / `BLENDED`); `shadow_method` is gone |
| `scene.eevee.use_gtao` | Gone |
| `image_settings.file_format = 'FFMPEG'` alone | Set `image_settings.media_type` (`IMAGE`, `MULTI_LAYER_IMAGE`, `VIDEO`) first |
| `action.fcurves`, `fcurves.new(...)` | Actions are layered and slotted; `Action.fcurves` is gone. Use `bpy_extras.anim_utils.action_get_channelbag_for_slot(action, slot)` (or `action_ensure_channelbag_for_slot`) and its `.fcurves` (*ran*) |
| Assigning `animation_data.action` is enough | Also check `animation_data.action_slot`; assigning an action whose slot fits picks it automatically (*ran*: slot `OBEmpty`) |
| `armature.layers`, `bone.select` | Bone collections (`armature.collections`); selection lives on `pose_bone.select` / edit bones |
| `con = obj.constraints.new(type); con.name = n` | `obj.constraints.new(type, name=n)` (5.3) |
| glTF `export_image_add_webp`, `export_image_webp_fallback` | `export_image_add_compressed_images=True`, `export_compressed_images_type='WEBP'` or `'KTX2'`, `export_compressed_images_fallback` (5.3). `export_image_format` is `AUTO` / `JPEG` / `WEBP` / `NONE`; `export_meshopt_compression_enable` and `export_draco_mesh_compression_enable` exist |
| glTF `at_collection_center` | `collection_center_mode`: `WORLD_ORIGIN`, `CENTER_MASS`, `OBJECT_POSITION`, `INSTANCE_OFFSET` (5.3) |
| The LoopTools add-on | Built in: `bpy.ops.mesh.relax_edge_loops`, `bpy.ops.mesh.space_edge_loops_evenly` (5.3) |
| — | New `bpy.ops.mesh.primitive_quad_sphere_add(segments=…, method=…)` (5.3) |
| `gpu` drawing straight away in `--background` | Call `gpu.init()` first: before it, `GPUOffScreen` raised "GPU functions for drawing requires the gpu module to be initialized"; after it, it worked (*ran*) |
| Weight Paint auto-normalize off by default | `tool_settings.use_auto_normalize` defaults to `True` on 5.3.0 |
| User `site-packages` on `sys.path` | Not loaded (the user site was absent from `sys.path`); pass `--python-use-user-env` when a script needs it |

Rows started from the migration notes in EL4CTEO/blender-skills (MIT, © 2026 EL4CTEO), rewritten and
re-verified here.

---

## 8. The Unity ↔ Blender round trip — the default workflow

**Unity is the project director.** The FBX files live in the Unity project, Blender does maintenance on them,
and they go straight back. Blender is not a separate pipeline stage with a hand-off — it is a tool you point
at files that already belong to Unity.

> **This is the default, not a limit.** See §8.4 — you can prompt for anything Blender can do.

### 8.1 Two modes, and they behave very differently

Decide this first, because the consequences are not symmetrical:

| | **Edit in place** (overwrite the FBX) | **Create a new model** (write a new path) |
|---|---|---|
| Unity GUID | ✅ **preserved** | ❌ new GUID |
| Existing scene / prefab references | ✅ **all survive and pick up the change** | ➖ untouched; the new asset is referenced by nothing |
| Importer settings — rig, avatar, clips, scale | ✅ **preserved** (the `.meta` is never touched) | ❌ **reset to defaults** — must be re-applied |
| Sub-assets (meshes, materials, clips) | ✅ re-linked | new set |
| Risk | ⚠️ destructive — **back up first** | none to existing assets |
| Use for | fixing/maintaining an asset already in scenes | variants, LODs, derived or experimental models |

**Verified, both directions:**

```
IN PLACE   before: GUID=ab9c00de936e54d2f9a10efc9e10097a  rig=Generic  subassets=12
           after : GUID=ab9c00de936e54d2f9a10efc9e10097a  rig=Generic  subassets=12   <- identical

NEW FILE   original: guid=ab9c00de…  scale=0.42  importCameras=False   <- artist-configured
           new     : guid=acf572d2…  scale=1     importCameras=True    <- DEFAULTS, not inherited
```

That second line is the trap: a new model silently loses every importer setting on the source.

### 8.2 In-place maintenance (the common case)

Unity may stay running throughout — it re-imports on refresh.

```bash
PROJ=/path/to/UnityProject
FBX="$PROJ/Assets/Models/character.fbx"

cp "$FBX" "$FBX~"                     # ALWAYS - the write is destructive

"$BLENDER" -b --factory-startup --python-exit-code 1         --python reweight.py -- "$FBX" "$FBX"      # same path in and out

unity command bt_refresh --project-path "$PROJ"
```

(Unity ignores files whose names end in `~`; a backup with any other name inside `Assets/` is imported and ends up committed.)

**Look at the result in a browser.** Re-export the level, then load it off the Toolkit development web server
(`unity-exporter-cli.md` §12) — that is how you verify a Blender edit actually survived the round trip:

```bash
open "http://localhost:8888/index.html"                      # the default scene
open "http://localhost:8888/index.html?scene=Level01.gltf"    # one specific scene, by file name
curl -sS -o /dev/null -w "%{http_code}\n" "http://localhost:8888/scenes/Level01.gltf"   # the raw asset
```

Confirm the GUID really did survive:

```bash
unity command eval 'string p="Assets/Models/character.fbx";
var i=(UnityEditor.ModelImporter)UnityEditor.AssetImporter.GetAtPath(p);
return UnityEditor.AssetDatabase.AssetPathToGUID(p) + " rig=" + i.animationType + " scale=" + i.globalScale;'   --project-path "$PROJ"
```

> **Never delete-then-recreate the FBX.** Removing the file removes its `.meta`, which destroys the GUID and
> breaks every scene and prefab that referenced it. Overwrite the bytes; leave the `.meta` alone.

### 8.2a Unity axis and scale

Unity is Y-up, left-handed and metre-scaled; Blender is Z-up. Export every FBX that goes back into a Unity
project with this preset, and choose `bake_space_transform` by the table below:

```python
bpy.ops.export_scene.fbx(filepath=dst, axis_forward='-Z', axis_up='Y',
                         apply_scale_options='FBX_SCALE_UNITS',
                         bake_space_transform=BAKE,      # True or False - see the table
                         add_leaf_bones=False)
```

| What you export | `bake_space_transform` | Root nodes Unity reads (measured on 5.3.0) |
|---|---|---|
| A **static mesh authored in Blender** (object rotation has no 90° X) | **`True`** | 0° — baked into the vertices. Unbaked it is the classic −90° X |
| **Anything with an armature or animation** | **`False`** | Baking is broken for rigs: the skinned meshes were baked to 0° but the armature node kept −90° X, so the rig's roots disagree. Blender's own tooltip says "known to be broken with armatures/animations" |
| **An FBX that came out of the Unity project**, static or rigged (in-place round trip; the import put the axis conversion into the objects as rotation X = +90°) | **`False`** | Identical to the source file (0° on every root node). Baked, every mesh node gained a +90° X rotation the source did not have |

How this was measured: a rigged, animated FBX (KayKit `Rig_Medium_MovementBasic.fbx`, 6 skinned meshes, 23
bones, the `Running_A` clip) was imported, exported with the preset both ways, and re-imported. Against the source,
evaluated world-space vertices at frames 1, 7, 13, 19 and 25 differed by at most 0.8 µm (36 µm at frame 13, the
same for both), bone rest heads by 0.19 µm, pose heads by 17 µm and pose rotations by 0°, **with and without
baking**. A Blender-authored rig (3 bones, skinned cylinder, bone keys, also with object-level keys on the
armature) gave the same: ≤ 0.7 µm and 0° both ways. So baking never moves geometry on re-import. What it changes
is the node transforms written into the file, which is what Unity turns into GameObject transforms, and the §8.1
"identical" check compares world transforms. Those are the root rotations in the table.

**A Blender-authored rig that must arrive in Unity at 0°.** With bake off, its root comes in at −90° X. If the
armature's rotation is identity and it has **no object-level animation**, put the axis conversion into the object
before exporting:

```python
# Measured: armature and mesh root nodes 0 deg, world-space vertices and poses within 0.7 um and 0 deg.
kids = [o for o in bpy.data.objects if o.parent == arm]
arm.rotation_euler = (math.radians(-90), 0, 0)
with bpy.context.temp_override(object=arm, active_object=arm, selected_objects=[arm] + kids,
                               selected_editable_objects=[arm] + kids):
    assert 'FINISHED' in bpy.ops.object.transform_apply(location=False, rotation=True, scale=False)
arm.rotation_euler = (math.radians(90), 0, 0)
# then export with bake_space_transform=False
```

With object-level keys on the armature the trick fails: the keys overwrite the rotation and the re-import was
2.1 m off. Leave such rigs at −90° X, or use Unity's own importer setting for axis conversion (Bake Axis
Conversion; not measured here).

**Check the file before it overwrites anything in the project.** Compare the root nodes of what you wrote with
the source, read straight from the FBX with the parser that ships with Blender's FBX add-on:

```python
from io_scene_fbx import parse_fbx          # bundled with Blender

def fbx_root_transforms(path):
    """{root node name: (Lcl Rotation, Lcl Scaling)} - what Unity reads for each top-level GameObject."""
    root, _ = parse_fbx.parse(path)
    objects = next(e for e in root.elems if e.id == b'Objects')
    links = next(e for e in root.elems if e.id == b'Connections')
    at_root = {c.props[1] for c in links.elems if c.props[0] == b'OO' and c.props[2] == 0}
    out = {}
    for m in objects.elems:
        if m.id != b'Model' or m.props[0] not in at_root: continue
        p70 = next(e for e in m.elems if e.id == b'Properties70')
        v = {p.props[0].decode(): tuple(round(float(x), 3) + 0.0 for x in p.props[4:]) for p in p70.elems}
        out[m.props[1].split(b'\x00')[0].decode()] = (v.get('Lcl Rotation', (0.0, 0.0, 0.0)),
                                                       v.get('Lcl Scaling', (1.0, 1.0, 1.0)))
    return out

if fbx_root_transforms(backup) != fbx_root_transforms(written):
    raise SystemExit("root transforms changed - Unity would move these GameObjects")
```

*Verified on 5.3.0:* matches for the unbaked round trips of the rig above and of a static KayKit prop from Unity's
`fbx(unity)` folder; mismatches (`(90.0, 0.0, 0.0)` on each mesh) for the baked ones.

| Symptom in Unity | Cause |
|---|---|
| Model rotated −90° on X | Axis settings (`axis_forward` / `axis_up` / `bake_space_transform` by the table above) |
| Child meshes rotated +90° on X after an in-place edit | `bake_space_transform=True` on a file that came from Unity |
| Model 100× too big or too small | Scale settings (`apply_scale_options`) |

**Leaf bones.** `add_leaf_bones=False` on export stops Blender appending a `<bone>_end` bone to every chain.
On import, `ignore_leaf_bones=True` removes the last bone of **every** chain, whether or not it is a leaf marker:
on KayKit `Knight.fbx` (no `_end` bones) it dropped the real bones `toes.l`, `toes.r`, `handslot.l` and
`handslot.r`, and 314 vertices weighted to the toes lost their bone. Use it only when the file really has
`_end` bones (a Blender export made with leaf bones: 28 bones imported, 23 with `ignore_leaf_bones=True`,
the five `_end` bones gone):

```python
bpy.ops.import_scene.fbx(filepath=src)
arm = next((o for o in bpy.data.objects if o.type == 'ARMATURE'), None)
if arm and any(b.name.endswith('_end') for b in arm.data.bones):      # leaf markers present: re-import without them
    bpy.ops.wm.read_factory_settings(use_empty=True)
    bpy.ops.import_scene.fbx(filepath=src, ignore_leaf_bones=True)
```

The §8.1 "identical" check also compares **world transforms** and **sub-asset names**: a mesh or clip renamed
to `….001` by Blender breaks Unity references even though the GUID is the same.

### 8.3 Creating a new model — and carrying settings across

Write to a new path, then **copy the importer settings you care about**, because Unity will not:

```bash
"$BLENDER" -b --factory-startup --python-exit-code 1         --python variant.py -- "$PROJ/Assets/Models/character.fbx"                               "$PROJ/Assets/Models/character_LOD1.fbx"
unity command bt_refresh --project-path "$PROJ"
```

```csharp
// Copy the source model's import configuration onto the new asset.
var src = (UnityEditor.ModelImporter)UnityEditor.AssetImporter.GetAtPath("Assets/Models/character.fbx");
var dst = (UnityEditor.ModelImporter)UnityEditor.AssetImporter.GetAtPath("Assets/Models/character_LOD1.fbx");
dst.globalScale        = src.globalScale;
dst.animationType      = src.animationType;
dst.importCameras      = src.importCameras;
dst.importLights       = src.importLights;
dst.importNormals      = src.importNormals;
dst.importBlendShapes  = src.importBlendShapes;
dst.materialImportMode = src.materialImportMode;
if (src.animationType == UnityEditor.ModelImporterAnimationType.Human)
    dst.sourceAvatar = src.sourceAvatar;      // share the rig's avatar
dst.SaveAndReimport();
return "copied";
```

> `UnityEditor.EditorUtility.CopySerialized(src, dst)` copies everything at once, but also copies fields you
> may not want on a derived asset. Prefer naming the properties.

### 8.4 Blender is general purpose — do not stop at models

The round trip above is the *default* workflow, not the boundary of what to use Blender for. Anything
expressible in `bpy` is in scope, headless, and a legitimate thing to be asked for:

| Area | Examples |
|---|---|
| **Rendering** | Cycles/EEVEE stills and animation, turntables, thumbnail and preview generation, `-E`, `-o`, `-f`, `-a` |
| **Geometry** | Booleans, remesh, decimate/LODs, UV unwrap, bake normal/AO/lightmaps, `bmesh` surgery |
| **Procedural** | Geometry Nodes, modifier stacks, scattering, procedural level pieces or props |
| **Materials** | Build/edit node trees, bake PBR maps, texture atlasing, image processing |
| **Animation** | Retarget, bake, trim/split actions, NLA, constraints, simulate then bake |
| **Simulation** | Cloth, softbody, rigid body, particles — bake to keyframes or Alembic |
| **Physics prep** | Convex hulls and collision proxies for the Toolkit's physics components |
| **Data / batch** | Convert whole folders between FBX/glTF/OBJ/USD/Alembic, audit and report on scene contents |
| **Import/export** | Any format in §3, in either direction |

Files do **not** have to live in a Unity project. Blender works on anything on disk — a downloaded asset, a
scratch `.blend`, a folder of FBXs — and the output can go anywhere: a Unity project, a web `public/` folder,
or straight to `.glb` for BabylonJS.

The method is always the same: **introspect the API (§7), write a script, run it with the four canonical flags
(§2), verify before writing.**

### 8.4a Rendering and baking — traps, checklist and sanity values

**The traps** (each re-measured on 5.3.0):

- `-o` must come before `-f` (arguments run in order): `-f 1 -o out_` rendered to `/tmp/0001.png`.
- Valid `-E` values are `BLENDER_EEVEE`, `BLENDER_WORKBENCH` and `CYCLES`. `BLENDER_EEVEE_NEXT` is accepted as an
  alias and renders with EEVEE (5.1.2 ignored it); an unknown name prints `Error: engine not found`, renders
  nothing and exits 1.
- `-- --cycles-device CPU` works headless on a Mac; `METAL` rendered too.
- Baking needs `CYCLES`: under EEVEE, `bpy.ops.object.bake` raises "Current render engine does not support
  baking".
- Baking needs an Image Texture node in the material. With none, `bake` returns `{'CANCELLED'}` without raising.
  With a single image node it was baked into even when another node was active; make the target the active node
  whenever a material has more than one.
- A bake lives only in memory until `img.save()` (or `img.save_render`); nothing is on disk before it.
- **Bake base colour through an Emission override, never the DIFFUSE colour pass.** Base colour (0.2, 0.4, 0.6):
  DIFFUSE + COLOR baked (0.193, 0.385, 0.578), 3.5 % dark from the Principled specular layer, and **black** at
  metallic 1. Rewiring the colour into an Emission shader on the output and baking `EMIT` gave (0.2, 0.4, 0.6)
  exactly, for both. Restore the material's output link afterwards.
- **A packed linear float bake ships too dark in glTF.** A float image of linear 0.2, `img.pack()`ed, was written
  into the GLB as PNG byte 51, which an engine reads as sRGB, so linear **0.033**: six times too dark. Unpacked,
  or saved to a PNG or EXR file first, the same image exported as byte 124 (0.2, correct). Save bakes to files, or
  convert to 8-bit sRGB before you pack (measured: byte 124 even when packed):

  ```python
  def to_srgb8(float_img):
      """8-bit sRGB copy of a linear float image, for the glTF base colour slot."""
      px = np.array(float_img.pixels[:], dtype=np.float32).reshape(-1, 4)
      lin = np.clip(px[:, :3], 0.0, 1.0)
      enc = np.where(lin <= 0.0031308, 12.92 * lin, 1.055 * lin ** (1 / 2.4) - 0.055)
      out = bpy.data.images.new(float_img.name + "_sRGB", *float_img.size, alpha=True, float_buffer=False)
      out.colorspace_settings.name = 'sRGB'
      out.pixels.foreach_set(np.concatenate([enc, px[:, 3:]], axis=1).ravel())
      return out
  ```

  Non-colour maps (roughness, metallic, normal) are data and export as they are.
- **`uv.lightmap_pack(PREF_MARGIN_DIV=…)` clamps silently to 0.001–1.0.** 2.0 and 8.0 both returned
  `{'FINISHED'}` with UVs identical to 1.0. Pass a value inside the range. (Unity generates lightmap UVs for
  levels anyway.)
- **Selected-to-active bakes default to a 0 m cage extrusion.** A low sphere baked from a displaced high sphere
  with the default extrusion came out mean RGB (128, 128, 66), broken; with `cage_extrusion=0.05`,
  `max_ray_distance=0.1` it was (128, 128, 255).

**Before a high-to-low bake** (most bad bakes come from skipping one of these):

1. The low poly is unwrapped with no overlapping islands (offset stacked or mirrored islands by one whole UV
   tile), its scale is applied, and islands have padding for the margin (default 16 px, `ADJACENT_FACES`).
2. Every hard edge on the low poly is a UV seam, and no hard edge runs inside an island.
3. The low poly is triangulated the way the engine will triangulate it, or you export the triangulated mesh.
4. The high poly encloses the low closely. Floating details may hover above the surface, but within the ray
   distance.
5. Bake each part separately, or move the parts apart for the bake, so neighbours do not project onto each other.
6. The target image node is in every material slot of the low poly.
7. `cage_extrusion` is larger than the furthest the high poly sticks out; `max_ray_distance` about twice that.
   Use a cage object (an inflated copy of the low with the same topology, `use_cage=True`) where one extrusion
   cannot fit: concave corners, thin parts.

**Bake artefacts:**

| You see | Usually because | Do |
|---|---|---|
| Wavy lines along cylinders | Too few sides on the low poly; smooth-shading gradient | More segments, or a cage |
| Details lean or skew | Rays follow averaged low-poly normals | Hard edge plus seam there, a cage, or bake the floater on its own |
| Black or missing patches | Rays miss, or hit back faces | Raise the extrusion, fix flipped normals, check the high covers the low |
| Seams in the engine | Margin too small, hard edge inside an island, tangent mismatch | Margin ≥ 16 px at 2K, seams on hard edges, MikkTSpace tangents |
| Another part's detail printed on this one | Parts too close | Explode the parts, or bake per pair |
| Lighting looks inverted on the green channel | Normal-map convention | Blender bakes +Y (OpenGL, `normal_g='POS_Y'`), which glTF, BabylonJS and Unity use; flip green only for a DirectX target |
| Banding on smooth gradients | 8-bit target | Bake into a float image, then convert with dithering |

**PBR value sanity** (check a texture set with numpy: `px = np.array(img.pixels[:]).reshape(-1, 4)`):

| Check | Expect | If not |
|---|---|---|
| Dielectric base colour, mean | sRGB 50–200; no pure 0 or 255 areas | Values are lit or crushed, not albedo |
| Metal base colour (metallic 1) | sRGB ≥ about 180 | The metallic mask is wrong: dirt and paint are dielectric |
| Roughness, standard deviation | ≥ 0.02 | Uniform roughness reads as plastic; add variation |
| Normal map, mean | ≈ (128, 128, 255) — measured on a correct bake | Blue below about 200: wrong colour space, failed rays, or a height map |
| Colour spaces | Base colour and emission sRGB; roughness, metallic, AO and normal Non-Color | Fix the image's `colorspace_settings.name` |

Metal F0 (base colour at metallic 1), linear → sRGB 8-bit: iron 0.56, 0.57, 0.58 → 197, 199, 200; aluminium
0.913, 0.922, 0.924 → 245, 246, 246; silver 0.972, 0.960, 0.915 → 252, 250, 245; gold 1.0, 0.766, 0.336 → 255,
227, 157; copper 0.955, 0.638, 0.538 → 250, 209, 194; chromium 0.55, 0.556, 0.554 → 196, 197, 196. Socket
`default_value`s take the linear numbers; textures and colour pickers the sRGB ones.

Packing: glTF (and so BabylonJS) uses ORM: R = occlusion, G = roughness, B = metallic. Unity URP Lit uses
R = metallic and A = smoothness (1 − roughness), with occlusion in its own map.

The checklist, artefact rows and sanity checks are adapted from EL4CTEO/blender-skills (MIT, © 2026 EL4CTEO),
rewritten, with the measured rows re-verified on 5.3.0.

### 8.4b Modelling from reference images — measure, never eyeball

**Two tiers. Pick one before you start, and do not drift between them.**

| | Standard build (the default) | Parity build |
|---|---|---|
| When | any model built from references, unless parity is asked for | the user asks for parity with the references (`/bt-blender build … --parity`, "match it exactly", "1:1"), a spec or plan whose proof is parity, every `bt-gauntlet` job |
| The references are | a guide: the asset reads as the reference, at the right size | the acceptance test |
| Steps of this section | a short brief (step 0), the scale (step 1), registered views and traced outlines (steps 3–4, outlines only), the whole silhouette first, the overlay sheet (step 6) after the primary masses and at the end, the game-size review (step 10) | every step, on every pass |
| Stops | when it reads right, or after two correction passes, reporting what still differs | when no station is WRONG and every gate passes |

A standard build still never types sizes off a picture: widths, heights and lengths are read from the traced
outlines. What it leaves out is the measuring loop: the view-agreement gate (step 2), the blueprint file, design
curves and trace stamps, the parts-coverage check, stations and corner radii (step 5), the world-scale gate, and the
evidence and grade-and-iterate loop (steps 7–9). The `bt-blender` skill's `SKILL.md` is the standard workflow; its
`references/parity.md` is the parity workflow. **The rest of this section describes the parity build.**

In a parity build, whatever the references are (front, side, top, three-quarter views, photos, concept sheets, a
blueprint), **measure the model against the references at stations; never judge the shape by eye.** This applies
inside or outside any review loop. A render that "looks about right" and a
whole-silhouette overlap score both hide the commonest failure: a part that is in the right place but 10–15 % too
fat, thin, tall or long. Station numbers catch it.

**Model ON the references, never from numbers typed off them** (both tiers). The mandatory order of a parity build
is: brief (step 0) → scale and
view agreement (steps 1–2) → **blueprint and trace before any geometry** (steps 3–4) → a blockout of the WHOLE
silhouette laid on the traced curves → construction → stations plus the **overlay sheet on every pass** (steps
5–8). Builders who typed shapes as number tables, measured local stations and only looked at close-up crops got the
overall shape wrong round after round, and left whole regions of the asset (side flanks) unbuilt. The `bt-blender`
skill makes each step a tool with a gate: `blueprint`, `trace`, `coverage-check`, `overlay-sheet`, and the trace
gate that `world-gate` and `measure-stations` run (the stamp, and `trace-adherence`: the geometry measured against
the traces).

0. **Fill in the asset brief before modelling anything.** Write it next to the work (`brief.md`) and keep it
   current; a fresh session reads it instead of re-deriving it:
   - **Dimensions:** length × width × height in metres, each marked *measured* (from which view) or *inferred*.
   - **Scale reference:** the one known dimension that sets every view's scale (step 1).
   - **Views:** each reference, whether it is orthographic or perspective, and what it can and cannot show.
   - **Parts:** the 3–8 primary masses, which is attached to or overlaps which, and the build order.
   - **Form language per part, read from the highlights:** a highlight that sweeps continuously over the part
     means a rolled surface (estimate the radius); an abrupt brightness step between flat areas means a facet; a
     thin bright line means a small bevel on a hard edge. Write "rounded, ~4 cm shoulder radius" or "faceted,
     crisp edges", never just "hard surface": the technique follows from this (§8.4d).
   - **Defining features:** what must be right for the asset to read as itself.
   - **Budgets:** triangles, materials, texture size, and the asset's height in pixels on screen in the game.
   - **Inferred:** everything no view shows, with the assumption made.
1. **Set the scale once.** Pick a dimension you know in metres and can see in the references (a wheelbase, a
   height, a door width). Every view's pixels-per-metre comes from it. Write it down; never re-estimate it per round.
2. **Check that the views agree before fitting anything.** Measure each shared dimension (height in the front and
   side views, length in the side and top views, width in the front and top views) with each view's own scale.
   Orthographic sheets, especially generated ones, rarely agree exactly. Any axis that differs by more than 3 %
   is decided now, once, with the reason recorded in the brief (step 9 grades against that decision):

   ```python
   def views_disagree(extents, tolerance=0.03):
       """extents: {view: {axis: metres}}, each measured with that view's own scale.
       Returns every axis two views give differently by more than `tolerance`."""
       out, views = [], list(extents)
       for i, a in enumerate(views):
           for b in views[i + 1:]:
               for axis in sorted(set(extents[a]) & set(extents[b])):
                   x, y = extents[a][axis], extents[b][axis]
                   if abs(x - y) / max(x, y) > tolerance:
                       out.append(f"{axis}: {a} {x:.3f} m vs {b} {y:.3f} m ({abs(x - y) / max(x, y):.1%})")
       return out
   # front height 0.80 vs side 0.86 -> 'height: front 0.800 m vs side 0.860 m (7.0%)'
   ```
3. **Set the references up as a blueprint, and match a camera to every view: mandatory before any geometry.** Each
   straight view goes in as an image plane in its own view plane at its real scale and position (from its
   pixels-per-metre and origin pixel), behind the subject, at low opacity, visible only in its own axis-aligned
   view, with a wire box at the known dimensions: `bt-blender blueprint --spec refs/spec.json --out blueprint.blend`
   (a build script appends it with `construction_kit.load_blueprint`). Use an orthographic camera for a straight
   front, side or top view. For a three-quarter view or a photo, solve the camera from known points or the
   silhouette. Render your model from that camera at the reference's resolution and framing, and render a
   flat-colour mask of the part you are measuring.
4. **Trace the reference's edges on the full-resolution image, and build on the traces.** Use a threshold, alpha,
   or edge detection with a hand-checked result, never a downscaled thumbnail. For a photo, cut the subject out to
   an alpha matte first. `bt-blender trace --spec refs/spec.json --out refs/traces.json [--curves curves.json]`
   writes every view's outline in pixels and world metres, plus the design lines you pick (top line, shoulder line,
   plan edge), paired across views into 3D curves. The blockout, loft stations and cage lines are read from those
   curves (`construction_kit.load_traces`), never typed, and the parts built on them are stamped
   (`construction_kit.stamp_traces(parts, path, curves_used=traces.accessed_curves)`); a spec's
   `"require_traces"` makes `world-gate` and `measure-stations` fail any unstamped part, and any stamped part whose
   geometry leaves the traced outlines or the curves its `"trace_adherence"` lists (`bt-blender trace-adherence`).
   The stamp is written only by the build code from the traces it read; a gate refusal is never answered by
   stamping: fix the build. Block out the WHOLE silhouette on the traces before any detail. When the asset is built as
   parts, draw each part's region on the whole-asset references and pass `bt-blender coverage-check` first, so no
   region of any view belongs to no part.
   A cut-out matte also gives a turned part's **width profile** directly: per pixel row, the longest filled run is
   the body's width at that height (handles and gaps fall away), and the half-widths are a lathe profile for
   `profile_spin` (§8.4d):

   ```python
   def core_width_profile(mask, m_per_px, ground_row):
       """Per pixel row: width of the longest filled run -> [(height m, half-width m), ...]."""
       out = []
       for row in range(mask.shape[0]):
           cols = numpy.flatnonzero(mask[row])
           if cols.size == 0: continue
           run = max(numpy.split(cols, numpy.flatnonzero(numpy.diff(cols) > 1) + 1), key=len)
           out.append(((ground_row - row) * m_per_px, (run[-1] - run[0] + 1) * m_per_px / 2))
       return out
   ```

   *Verified on 5.3.0:* the side matte of a lathed test part, rendered at 2 mm/px, gave half-widths of 0.1600,
   0.1000 and 0.0700 m at three heights whose true radii are 0.16, 0.10 and 0.07 m.
5. **Measure at stations along the part.** Use about 8–12 per view, evenly spaced, plus one at every feature
   boundary (where a section changes, a lip starts, an opening sits):
   - width in the front and top views;
   - height and thickness in the side view;
   - depth wherever a view shows it.

   For each station record the reference value, ours, and the delta in pixels, metres and percent.
   **Measure form as well as size.** Widths and heights cannot tell a square column from a rounded one of the same
   size. At two or three stations per part also measure the cross-section's corner radii (where a top surface rolls
   into a side), and compare how the shading behaves: a continuous highlight sweeping over a roll, or flat facets
   meeting at hard edges. A rounded reference modelled blocky is WRONG however well its widths match. Match the
   modelling technique to the form language: hard-surface faceting for genuinely faceted shapes, and for rounded,
   flowing forms a subdivision cage with support loops (applied to the budget), multi-segment bevels, or rounded
   sections with smooth shading. §8.4d says how to build each and which to pick, and sizes the radius from this
   measurement. A smooth cage with no design lines is the opposite failure (a blob): rounded panels are a sparse
   quad cage laid on the named design lines with a sharpness per line, checked by zebra (§8.4d, `design_line_cage`).

   ```python
   # Width of a boolean mask (rows × columns) at a set of station rows, in pixels.
   import numpy

   def widths_at_stations(mask, station_rows):
       widths = []
       for row in station_rows:
           columns = numpy.flatnonzero(mask[row])
           widths.append(int(columns[-1] - columns[0] + 1) if columns.size else 0)
       return widths

   # Run the same rows through the reference mask and the render mask, divide by that view's
   # pixels-per-metre for metres, and grade each station by the percent delta.
   ```
6. **Gate the silhouette at world scale.** Stations compare sizes; this gate checks *placement and scale* too.
   Render the model's silhouette from an orthographic camera placed over the reference matte's exact world
   window: the scale from step 1, the matte's axis column at a known world X, its ground row at a known world Z.
   Do not crop or re-centre either mask before comparing. A comparison that aligns the two silhouettes by their
   bounding boxes cannot see a model that is too short, too small or off its axis:

   ```python
   def ortho_mask(width_px, height_px, m_per_px, centre_x, ground_z, ground_row, path):
       """Silhouette from an ortho camera covering EXACTLY the reference matte's world window
       (side view: image x = world X, image y = world Z). Returns a boolean mask, rows top-down."""
       sc = bpy.context.scene
       sc.render.engine = 'BLENDER_WORKBENCH'; sc.render.film_transparent = True
       sc.render.resolution_x, sc.render.resolution_y, sc.render.resolution_percentage = width_px, height_px, 100
       cam = bpy.data.objects.get("GateCam") or bpy.data.objects.new("GateCam", bpy.data.cameras.new("GateCam"))
       if cam.name not in sc.collection.objects: sc.collection.objects.link(cam)
       cam.data.type = 'ORTHO'; cam.data.ortho_scale = max(width_px, height_px) * m_per_px
       top_z = ground_z + ground_row * m_per_px                       # world Z of image row 0
       cam.location = (centre_x, -50.0, top_z - height_px * m_per_px / 2)
       cam.rotation_euler = (math.radians(90), 0, 0)                  # looking along +Y at the X-Z plane
       sc.camera = cam; sc.render.filepath = path
       bpy.ops.render.render(write_still=True)
       img = bpy.data.images.load(path, check_existing=False)
       alpha = numpy.array(img.pixels[:]).reshape(height_px, width_px, 4)[::-1, :, 3]
       bpy.data.images.remove(img)
       return alpha > 0.5

   def iou(a, b): return (a & b).sum() / max((a | b).sum(), 1)
   ```

   *Verified on 5.3.0* (a 0.45 m lathed part at 2 mm/px; reference mask 225 px tall, as expected):

   | Model | World-registered IoU | Bounding-box-aligned IoU |
   |---|---|---|
   | Correct | 1.000 | 1.000 |
   | 3 cm off its axis | **0.772** | 1.000 — blind to it |
   | 10 % too small | **0.805** | 0.992 — nearly blind |

   IoU is a gate on placement and overall scale, reported alongside the stations; it never replaces them (a part
   can be 10–15 % too fat and still score well).

   **Check the whole shape in every view on one sheet, every pass**, before any station or detail work:
   `bt-blender overlay-sheet --spec refs/spec.json --model asset.blend --out sheet.png` (or `--pair
   name=reference.png,capture.png` for captures from locked game cameras, perspective included). Each view shows
   both outlines, the reference-only (missing) and model-only (extra) regions shaded, IoU, and the largest missing
   region's bounding box and area, so an unbuilt region shows as a big blob instead of hiding outside a close-up
   crop.
7. **Write the evidence.** Save a `stations.json` with every station and its grade, plus one image per view with
   the station lines drawn across both the reference and the render, and the gate's IoU per view. Anyone
   re-checking the model, including you next session, reads these numbers instead of re-judging pictures.
8. **Grade and iterate, in a fixed order.**

   | Grade | Delta |
   |---|---|
   | **MATCH** | ≤ 3 %, or ≤ 1 cm |
   | **CLOSE** | ≤ 6 % |
   | **WRONG** | > 6 % |

   The shape is not done while any station is WRONG. Fix the station with the largest delta first: it is usually
   a whole section that is the wrong size, not a local dent.

   Fix review findings in this order, and do not judge a later category while an earlier one still fails:
   **camera → silhouette → blockiness and form → materials → lighting → features → micro-detail.** A wrong camera
   makes every other measurement wrong; a wrong silhouette makes form work wasted; lighting never compensates for
   geometry; small details come last because they move when the forms under them change.
9. **When two references disagree** (step 2 found it), grade that dimension against the split you decided and
   recorded, never against either view alone.
10. **Review at the size the player sees.** Render the asset so it is as many pixels tall as it is on screen in the
    game, at its usual camera distance. Proportion and readability are judged at that size; a detail that is not
    visible there is micro-detail (step 8). Close-ups are for the stations, not for this judgement:

    ```python
    def review_at_game_height(obj, game_px, path, frame_px=256):
        """Render obj so it is game_px tall in a frame_px frame - the size the player actually sees."""
        pts = world_vertices(obj)                         # §8.4d
        m_per_px = numpy.ptp(pts[:, 2]) / game_px
        centre_x = (pts[:, 0].max() + pts[:, 0].min()) / 2
        return ortho_mask(frame_px, frame_px, m_per_px, centre_x, pts[:, 2].min(), (frame_px + game_px) // 2, path)
    ```

    *Verified on 5.3.0:* asked for 48 px, the part measured 48 px tall in the render. For the look itself, render
    the same framing with the game's materials and lighting (EEVEE or Workbench studio light) instead of the mask,
    and check it again later in the game's own camera.

### 8.4c Unsure, or a flaw survived a fix — research the professional technique

Modelling has well-established professional techniques for almost every shape problem: blueprint and
reference-plane setup, subdivision hard-surface modelling with support loops, bevel- and weighted-normal shading,
boolean-then-clean workflows, lofting along curves, edge-flow rules for curved panels, and retopology over a sculpt.
Do not invent your own when you are unsure which one fits. §8.4d holds the standard answers (a loft of rounded
sections, a subdivision cage with holding loops, a radius-sized bevel, SDF inflate, a lathe, a tube) and when to
pick each; research when none of them fits, or when the one you picked failed a fix round. Describe the shape's
form language accurately when researching: a "faceted" brief returns faceting techniques, so call a rounded form
rounded.

- **In doubt before you start**, for example "how is a tapered nose cone with recessed lamp pods normally
  modelled?": research it first. Run a thorough web search across several professional sources (the Blender
  manual, Polycount wiki, 80.lv and ArtStation breakdowns, technical-artist write-ups, GDC talks), then pick the
  technique they use.
- **A flaw that survives one fix round**, for example the same shape still WRONG at a station (§8.4b) or the same
  shading artefact after a fix: stop tweaking. Research how professional Blender and Unity technical artists solve
  that exact problem. Write the findings with their sources to `research/<part>-<topic>.md`, then **rebuild the part
  with that technique** instead of adjusting the old one. Record which technique you used and why.
- Research informs, the references decide: the technique is adopted only if the station measurements (§8.4b) then
  show the shape matching.
- **In a standard build** (§8.4b) the `bt-blender` domain reference for the asset is the first source: use its
  recipe. Search the web only when it has no recipe for the form, or when the same flaw is still there after a
  correction pass, and record the adopted technique in one line of the asset brief. The research note and the
  ledger are for parity builds and gauntlets.

### 8.4d Hard-surface construction kit — professional forms for game assets

The commonest failure of a scripted model is **primitive soup**: boxes, cylinders and spheres stacked into
roughly the right silhouette, then bevelled. It reads as a toy however well it measures. Professionals build each
form with the technique its form language calls for (§8.4b step 0), at the sizes the stations measured, and
finish it with a short, ordered modifier stack. The full, tested module is the `bt-blender` skill's
`scripts/blender/construction_kit.py` (`skills-repository.md`); the excerpts below are minimal versions of its
functions, each run on 5.3.0.

**The rule: no new primitives after the blockout.** Primitives may block out proportions, and the blockout is
never the deliverable. Once its stations pass, every part is rebuilt with one of the techniques below, or refined
in edit mode so that the geometry follows the references. A primitive added after that point is a blocky part,
and a review grades it as a WRONG form.

**Pick the technique by the form:**

| The form | Build it with | Why |
|---|---|---|
| A sweep of similar sections between known outlines: a nose cone, fuselage, hull, body shell, duct | **Loft of rounded sections** (`rounded_section` + `loft`), one station at every place the form changes | The outlines are exact at every station (no shrinkage), every corner radius is a number you can check, and the density is under direct control |
| A blend, a hole, a branch, a three-way junction: a pod meeting a body, a cheek, an intake | **Subdivision cage** (`subdivision_cage`) with holding loops, then applied | Sections do not line up there; a light quad cage blends them smoothly |
| A boxy part with rounded edges: a housing, a lid, a bracket | **Multi-segment bevel** on the design edges (`bevel_edges`) | Flats stay flat, rounds have the measured radius |
| A moulded, organic-but-manufactured part seen mainly from one side: a grip, a cast shell | **SDF inflate** from the side mask (`sdf_inflate`, optional) | Width and roundness vary smoothly along the part; the dense result is decimated, or used as a shrinkwrap or bake target for a quad mesh |
| A turned part: a wheel, rim, knob, bottle, nozzle, lamp body | **Lathe** a traced profile (`profile_spin`) | One profile, exact everywhere around |
| A rod, rail, strut, cable, handle | **Tube along a traced centre line** (`curve_tube`) | Smooth path through the traced points, no bent boxes |

**Loft of rounded sections.** A section is a rounded trapezoid with *absolute* corner radii, so the radius
measured in §8.4b step 5 goes straight in. Width comes from the top view, height from the side view, radii from
the front view. Join consecutive sections straight; a smoothing curve between stations bulges past them.

```python
def rounded_section(width, height, r_top, r_bottom, segments=5):
    """Closed outline (x, z) of a rounded rectangle, centred on x = 0, bottom at z = 0. Radii in metres."""
    w = width / 2.0
    corners = [((w - r_bottom, r_bottom), r_bottom, -90), ((w - r_top, height - r_top), r_top, 0),
               ((-w + r_top, height - r_top), r_top, 90), ((-w + r_bottom, r_bottom), r_bottom, 180)]
    return [(cx + r * math.cos(math.radians(a0 + 90.0 * i / segments)),
             cz + r * math.sin(math.radians(a0 + 90.0 * i / segments)))
            for (cx, cz), r, a0 in corners for i in range(segments + 1)]

def loft(name, stations, cap_ends=True):
    """stations: [(y, outline), ...], every outline with the same point count."""
    bm = bmesh.new()
    rings = [[bm.verts.new((x, y, z)) for x, z in outline] for y, outline in stations]
    for a, b in zip(rings, rings[1:]):
        n = len(a)
        for i in range(n):
            bm.faces.new((a[i], a[(i + 1) % n], b[(i + 1) % n], b[i]))
    if cap_ends:
        bm.faces.new(list(reversed(rings[0]))); bm.faces.new(rings[-1])
    bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
    me = bpy.data.meshes.new(name); bm.to_mesh(me); bm.free()
    obj = bpy.data.objects.new(name, me); bpy.context.scene.collection.objects.link(obj)
    return obj
```

*Verified on 5.3.0:* three stations of 0.60 × 0.40, 0.50 × 0.36 and 0.30 × 0.25 m measured exactly those widths
and heights on the evaluated mesh, with 0 non-manifold edges; a circle fitted to a 0.12 m corner returned 0.1200.
The kit's `rounded_section` adds a `keystone` (bottom width ÷ top width) and keeps every section's start point
aligned so any two sections loft together.

How many corner segments: the silhouette error of a chord across an arc is the sagitta
s = r · (1 − cos(θ / 2)), with θ = 90° ÷ segments. For r = 0.06 m, 5 segments give 0.74 mm. Keep s under one
pixel at the closest view the game has (§8.4b step 10).

**Subdivision cage: holding loops set the radius, and a chamfer does not hold.** Catmull-Clark shrinks a cage
and rounds every corner unless loops hold it. Measured on a 1 m cube (subdivided on the limit surface; the same at
levels 1–3):

| Holding loops | Width after subdivision | Corner radius |
|---|---|---|
| None | 0.917 m (−8.3 %) | the whole face rolls |
| 1-segment Bevel modifier (a chamfer), width d | 0.996–0.999 m | **2.1–8.5 × d, not proportional** (d = 0.1 → 0.21 m; d = 0.01 → 0.085 m) |
| **2-segment Bevel modifier, `profile=1.0`** (a loop on each face, the corner edge kept), width d | **1.0000 m** | **0.57 × d** at every d tested (0.1, 0.05, 0.02, 0.01 m) |

So, for a measured radius r, put the holding loops at d ≈ r ÷ 0.57 with a square-profile bevel before the
subdivision. Re-measure the evaluated section afterwards; a cage with loops still shrinks a little elsewhere,
which the kit's `shrink_targets` corrects station by station.

```python
hold = cage.modifiers.new("HoldingLoops", 'BEVEL')
hold.limit_method = 'WEIGHT'            # only edges with bevel_weight_edge set
hold.width = radius / 0.57; hold.segments = 2; hold.profile = 1.0
sub = cage.modifiers.new("Subdivision", 'SUBSURF'); sub.levels = 1; sub.render_levels = 1
```

Creases are the cheaper alternative to loops; they are lost on export, which does not matter once the modifier
is applied in Blender. Blender's crease saturates at 0.6 (0.6, 0.7 and 0.8 gave the same nearly crisp edge on
5.3.0), so use 0.3–0.5 for a soft fold, 0.6 for a defined one and 1.0 for a crisp line; a crease on a line that
bends at every station wobbles in a zebra render, so shape curving folds with the cage or with loops. Rounded,
flowing panels start from their design lines, not from boxes: `design_line_cage` below, and the bt-blender
skill's `hard-surface.md` §3a.

**Bevels: finishing edges vs rolled form.** Small finishing bevels (edge breaks that catch a highlight): a
Bevel modifier limited by `ANGLE` (30°) or by `WEIGHT`, `use_clamp_overlap=True`, `harden_normals=True`,
`miter_outer='MITER_ARC'`, width about 0.5–2 % of the part's size and the same across the asset. **A rolled
shoulder is form, not an edge break: size it from the measured reference radius.** The Bevel modifier's width
*is* the radius on a square corner: widths 0.04 and 0.10 m with `profile=0.5` measured radii of 0.0400 and
0.1000 m, the box's overall size unchanged. Use 4–6 segments (from the sagitta rule) for a visible roll, 1–2 for
a machined chamfer.

**The modifier stack, in this order: Mirror → Boolean → Bevel → Weighted Normal.** A bevel before a boolean is
cut away by it, and Weighted Normal must see the final faces. Weighted Normal (`FACE_AREA`, weight 50,
`keep_sharp=True`) is **for genuinely faceted forms only**: it makes the big flat faces read flat and pushes the
shading into the bevels. On a rolled or curved surface it does the opposite and makes every facet visible, so
leave it off there, or restrict it to the flat panels with its vertex group. Both it and `harden_normals` need
smooth faces: with flat faces the stack bent 0 of 352 corner normals, with smooth faces 320 of 352.

```python
def recalc_normals(obj):
    bm = bmesh.new(); bm.from_mesh(obj.data)
    bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
    bm.to_mesh(obj.data); bm.free()

def evaluated_volume(obj):
    bm = bmesh.new(); bm.from_object(obj, bpy.context.evaluated_depsgraph_get())   # modifiers applied
    v = bm.calc_volume(signed=True); bm.free(); return v

def finish_hard_surface(part, cutters, bevel_width, faceted=True):
    """part: a half model, open on the X = 0 plane. cutters: a collection of closed cutter meshes."""
    mi = part.modifiers.new("Mirror", 'MIRROR')
    mi.use_axis = (True, False, False); mi.use_clip = True; mi.use_mirror_merge = True
    for c in cutters.objects: recalc_normals(c)                    # a flipped cutter face breaks MANIFOLD silently
    before = evaluated_volume(part)
    bo = part.modifiers.new("Cut", 'BOOLEAN')
    bo.operation = 'DIFFERENCE'; bo.operand_type = 'COLLECTION'; bo.collection = cutters   # all cutters, one cut
    bo.solver = 'MANIFOLD'
    after = evaluated_volume(part)
    if not 0.0 < after < before: raise RuntimeError(f"boolean did not cut: volume {before:.4f} -> {after:.4f}")
    bv = part.modifiers.new("Bevel", 'BEVEL')
    bv.limit_method = 'ANGLE'; bv.angle_limit = math.radians(30)   # or 'WEIGHT' for hand-picked edges
    bv.width = bevel_width; bv.segments = 3; bv.profile = 0.5
    bv.use_clamp_overlap = True; bv.harden_normals = True; bv.miter_outer = 'MITER_ARC'
    if faceted:                                                     # never on rolled / curved surfaces
        wn = part.modifiers.new("WeightedNormal", 'WEIGHTED_NORMAL')
        wn.mode = 'FACE_AREA'; wn.weight = 50; wn.keep_sharp = True
    part.data.polygons.foreach_set("use_smooth", [True] * len(part.data.polygons))   # both need smooth faces
    return before, after
```

*Verified on 5.3.0:* a half box open on the mirror plane with two cylinder cutters, one with a flipped face:
volume 2.0 → 1.9388 (two 16-sided holes), 342 evaluated faces. With the `recalc_normals` line removed the same
call raised `boolean did not cut: volume 2.0000 -> 0.0000`. Note the part's Mirror does not mirror the cutters:
give symmetric cutters their own Mirror modifier, or put the Boolean first when every cut is symmetric.

**Boolean hygiene:**
- **Merge the cutters and cut once.** Put every cutter in one collection and use a single Boolean with
  `operand_type='COLLECTION'` (one cut through three cylinders: 6 → 106 faces). A chain of Booleans is slower and
  leaves more slivers between cuts.
- **MANIFOLD fails silently on flipped faces.** The modifier reports nothing. With one flipped face on the
  cutter the target vanished (6 faces → 0, volume 0); with a fully inside-out cutter it added instead of cutting
  (volume 8.125 instead of 7.875). `EXACT` and `FLOAT` cut the same cutters correctly. Recalculate cutter normals
  and check the evaluated volume (above) whichever solver you use.
- Cutters are closed, have scale applied and overlap the target on every axis they cut through; afterwards
  `bmesh.ops.dissolve_limit` (about 1–2°) cleans coplanar slivers.

**Smooth shading, sharp only on design lines.** Rounded forms get smooth faces and no angle-based splitting;
only the edges that are crisp in the reference (a panel step, a cut rim, a lens outline) are marked sharp. Print
the count: zero sharp edges on a part with design cuts means the marking missed them.

```python
def shade_smooth(obj, design_line_edges=()):
    me = obj.data
    me.polygons.foreach_set("use_smooth", [True] * len(me.polygons))
    sharp = set(design_line_edges)
    me.edges.foreach_set("use_edge_sharp", [i in sharp for i in range(len(me.edges))])
    me.update()
    count = sum(e.use_edge_sharp for e in me.edges)
    print(f"{obj.name}: {count} sharp edges")
    return count
```

*Verified on 5.3.0:* marking one station ring of the loft above gave 24 sharp edges of 120. For a crisp element
that would force new loops across a large rounded panel (a lens, a lamp housing), model it as a separate mesh
seated a millimetre or two into the surface instead of cutting the panel.

**Measure what you built** with evaluated world-space vertices, never `bound_box` (§5):

```python
def world_vertices(obj):
    """Evaluated (modifiers applied) world-space vertex positions, as an (N, 3) numpy array."""
    dg = bpy.context.evaluated_depsgraph_get()
    ev = obj.evaluated_get(dg); me = ev.to_mesh()
    pts = numpy.array([tuple(ev.matrix_world @ v.co) for v in me.vertices])
    ev.to_mesh_clear()
    return pts
```

**The kit's API** (`bt-blender/scripts/blender/construction_kit.py`, `import construction_kit as kit`):

| Function | Does |
|---|---|
| `clear_default_scene()` | Empties the factory scene (§2's default Cube) |
| `rounded_section(width, height, corner_radius_top, corner_radius_bottom, segments=5, keystone=1.0)` | A rounded-trapezoid section with absolute radii |
| `translate_section(points, x=0.0, z=0.0)` | Moves a section, e.g. to set a station's floor height |
| `loft(name, stations, cap_ends=True, cap_style='quad')` | Lofts `(y, section)` stations straight, smooth-shaded; caps are quad grids with no pole (a fan only for an odd point count, or with `cap_style='fan'` on a loft never subdivided) |
| `profile_spin(name, profile_points, steps=32, axis='Z')` | Lathes `(radius, height)` points; a point on the axis is a pole of valence `steps`, so never subdivide a lathe (loft circular sections instead) |
| `curve_tube(name, points, radius, resolution=8, path_subdivisions=4, cap_ends=True, cap_style='quad')` | A tube through centre-line points; `radius` may be one per point (taper); quad caps for an even resolution |
| `design_line_cage(name, lines, row_names=None, creases=None, holding=None, fair_passes=0)` | A sparse quad cage between named design lines (`{name: (stations, 3) points}`), with a crease or holding-loop weight per line or station; returns the object and the edge indices of every line and station, plus `cage_audit` |
| `cage_audit(obj)` | Non-quads, poles (interior valence other than 4) with world positions, and the largest edge-length ratio along a loop: check before subdividing |
| `subdivision_cage(obj, levels=1, holding_loop_width=None, crease_edges=None, shrink_targets=None, holding_edges=None, station_axis='Y', max_iterations=4, tolerance_percent=0.5, holding_corner_radius=None, clamp_overlap=True)` | Creases already on the cage are honoured (`creased_edges` in the result); holding loops (2-segment, profile 1.0; `holding_corner_radius` sizes the loop as r / 0.57), creases, subdivision on the limit surface, and shrink correction that solves all stations together (subdivision is linear in the cage), normally converging in one round. Returns the loop width used, and a `holding_check` that reports (and warns) when the bevel's global Clamp Overlap shrank the loops: an 8 mm slab in the same object took 4 mm loops to 2.28 mm on every edge |
| `set_edge_values(obj, attribute, values)` | Writes `{edge index: 0..1}` into `bevel_weight_edge` or `crease_edge`, creating the attribute |
| `bevel_edges(obj, edge_indices_or_weight, width, segments, profile=0.5, harden_normals=True)` | A weight-limited bevel of the design edges |
| `shade_smooth(obj, design_line_edges=None, sharp_angle_degrees=None)` | Smooth faces, sharp design lines; returns the counts |
| `weld(obj, distance, keep_normals=True)` | Merge by distance, corner normals kept (§5) |
| `world_vertices(obj, evaluated=True)`, `section_points(...)`, `section_extent(...)` | Measuring on the evaluated world-space mesh |
| `sdf_inflate(name, mask, pixels_per_metre, width, corner_radius, exponent=2.5, …)` | Optional: a moulded part inflated from one side mask |
| `mirror(...)`, `apply_modifiers(obj)`, `smart_unwrap(...)` | Finishing helpers; `apply_modifiers` realises Geometry Nodes instances instead of dropping them |
| `boolean_cut(obj, cutters, solver='EXACT')`, `radial_array(obj, count, axis='X')`, `lod_chain(obj, ratios=(0.5, 0.25))` | Shared part operations the domain helpers reuse: a cut with normals recalculated on both sides and the volume reported, copies around the object origin, and `_LOD<n>` siblings with LOD0's normals transferred |

### 8.4e Domain references — where each kind of asset is covered

This guide stays the authority on the command line, the API and export mechanics. The `bt-blender` skill
carries one reference per asset domain (`<skill>/references/<file>`), each with tested recipes, measured
numbers and a verification checklist, built on the helper modules in `<skill>/scripts/blender/`. They do not
repeat this guide; load the one that matches the asset.

| Reference | Covers |
|---|---|
| `hard-surface.md` | Panels, cuts, sockets, grooves, holding-loop and bevel radii, Clamp Overlap, weighted normals, trims and decals; rounded surfacing from design lines (sharpness per line, poles, zebra) |
| `vehicles.md` | Stance, lofted shells, rounded bodywork as one cage per side, wings and endplates as sections, wheels and tyres, the pivot hierarchy engines animate, interiors, LODs |
| `environments.md` | Modular kits on a grid, tiling UV0 and lightmap UV, terrain tiles and seams, collision proxies |
| `characters-and-creatures.md` | Proportion charts, blockouts, deformation topology, hands and faces, modular parts, LODs |
| `rigging-and-animation.md` | Deform skeletons, engine-legal weights, clips and NLA, IK, retargeting, shape keys, mechanical rigs, FBX takes |
| `sculpting-and-retopology.md` | Headless detail (Multires, Displace), remesh, QuadriFlow, shrinkwrap, high-to-low bakes, seam proof |
| `uv-and-pbr-materials.md` | Seams, texel density, lightmap UVs, Principled materials, bakes, ORM and Unity channel packing |
| `geometry-nodes.md` | Scatter, sweeps, curve arrays, and shipping instances realised or as `EXT_mesh_gpu_instancing` |
| `procedural-generation.md` | Seeded rocks, buildings, trees and tracks, variation sets, game-ready LODs and colliders |
| `game-engine-export.md` | The FBX and glTF option tables, LOD and collider naming, validation, engine symptoms |
| `art-style-and-genre.md` | Shape language, proportion, palette-atlas low poly, value checks, reading at play size |

One more file is not a domain: `parity.md`, the parity build's workflow (§8.4b), loaded only for `--parity` or
the `measure` verb.

### 8.5 What Blender cannot do for the Toolkit

Blender produces geometry, skinning, materials and animation. It **cannot** add Babylon Toolkit
`extras.metadata.components` — Rigidbody, Animator, AudioSource, NavMeshAgent and the rest come from **Unity**,
and only under a Pro licence (`unity-exporter-cli.md` §0). That licence must come from a valid
`Assets/[Config]/license.json`: the two service-based grant paths (`ToolkitManager.HasActiveSubscription()`
and `CanvasToolsExporter.GenerateDeveloperLicense()`) exist in the API but **do not work yet**. A community
export still writes your Blender geometry and skinning perfectly — it just silently drops every component.

So:

- **Needs interactive components** → Blender fixes the model → Unity composes the scene → Toolkit exports.
- **Geometry / animation only** (a prop, a clip, a static mesh) → export `.glb` straight from Blender and skip
  Unity entirely.

**Conventions to preserve for BabylonJS:** ≤ 4 influences per vertex, weights normalised to 1.0, bone names
matching the Unity Avatar/Animator rig, and `add_leaf_bones=False` on FBX export.

## 9. Quick reference

```bash
# Executable
/Applications/Blender.app/Contents/MacOS/Blender      # macOS - the .app is NOT the binary
"$BLENDER" --version

# Canonical headless invocation - use all four flags
"$BLENDER" --background --factory-startup --python-exit-code 1 --python script.py -- arg1 arg2

# Inline, no file
"$BLENDER" -b --factory-startup --python-exit-code 1 --python-expr "import bpy; print(bpy.app.version_string)"

# Open a file first
"$BLENDER" -b asset.blend --factory-startup --python-exit-code 1 --python script.py

# Blender as a pip module instead of an app
python3 -m pip install "bpy==5.3.*"   # the verified line; CPython 3.13 wheels
```

```python
import bpy, sys
argv = sys.argv[sys.argv.index("--")+1:] if "--" in sys.argv else []
bpy.ops.wm.read_factory_settings(use_empty=True)       # --factory-startup still loads the default Cube

bpy.ops.wm.open_mainfile(filepath="a.blend")          # .blend
bpy.ops.import_scene.fbx(filepath="a.fbx")            # FBX  (or bpy.ops.wm.fbx_import)
bpy.ops.import_scene.gltf(filepath="a.glb")           # glTF

# re-paint skinning — full, verified version is §4.2 reweight.py; never re-parent without clearing first
ctx = dict(active_object=mesh, object=mesh, selected_objects=[mesh], selected_editable_objects=[mesh])
for g in list(mesh.vertex_groups): mesh.vertex_groups.remove(g)
for m in [m for m in mesh.modifiers if m.type == 'ARMATURE']: mesh.modifiers.remove(m)
with bpy.context.temp_override(**ctx):
    assert 'FINISHED' in bpy.ops.object.parent_clear(type='CLEAR_KEEP_TRANSFORM')
bpy.ops.object.select_all(action='DESELECT')
mesh.select_set(True); arm.select_set(True)
bpy.context.view_layer.objects.active = arm           # armature ACTIVE
assert 'FINISHED' in bpy.ops.object.parent_set(type='ARMATURE_AUTO', keep_transform=True)

# engine-legal, in this order — on the MESH
with bpy.context.temp_override(**ctx):
    assert 'FINISHED' in bpy.ops.object.vertex_group_clean(limit=0.01, group_select_mode='ALL')
    assert 'FINISHED' in bpy.ops.object.vertex_group_limit_total(limit=4, group_select_mode='ALL')
    assert 'FINISHED' in bpy.ops.object.vertex_group_normalize_all(lock_active=False)

# direct edit - no context needed, most reliable headless
mesh.vertex_groups["Bone"].add([0,1,2], 1.0, 'REPLACE')

bpy.ops.wm.save_as_mainfile(filepath="out.blend")
bpy.ops.export_scene.fbx(filepath="out.fbx", add_leaf_bones=False)
bpy.ops.export_scene.gltf(filepath="out.glb", export_format='GLB')

# back into Unity (8.2a): bake_space_transform only for static meshes authored in Blender;
# False for rigs, animation, and any file that came out of the Unity project
bpy.ops.export_scene.fbx(filepath="out.fbx", axis_forward='-Z', axis_up='Y',
                         apply_scale_options='FBX_SCALE_UNITS', bake_space_transform=False,
                         add_leaf_bones=False)
```

**Where the rest is:** Blender 5.x API renames → §7.1 · weld, decimate and measure without breaking normals →
§5 · render and bake traps, bake checklist, PBR sanity → §8.4a · modelling from references (brief, view check,
stations, world-scale gate, in-game-size review, fix order) → §8.4b · construction techniques (loft, subdivision
cage, bevel from radius, boolean hygiene, design-line shading) → §8.4d and the `bt-blender` skill ·
modelling, bake and export traps → §6.1 · one reference per asset domain → §8.4e.

**Round trip with a Unity project (§8):**

```bash
cp "$FBX" "$FBX~"                                      # in-place writes are destructive
"$BLENDER" -b --factory-startup --python-exit-code 1 --python fix.py -- "$FBX" "$FBX"
unity command bt_refresh --project-path "$PROJ"
# in place  -> GUID + importer settings preserved, all scene refs survive
# new path  -> new GUID, importer settings RESET - copy them across (8.3)

# preview the re-exported result (unity-exporter-cli.md §12)
http://localhost:8888/index.html                      # default scene
http://localhost:8888/index.html?scene=Level01.gltf   # a specific scene, by file name
http://localhost:8888/scenes/Level01.gltf             # the raw exported asset
```

**The rules that break naive attempts:**

1. `--python-exit-code 1`, or a crashed script silently "succeeds".
2. `--factory-startup`, or the user's prefs and add-ons change behaviour.
3. Select objects **and** set `view_layer.objects.active` before any operator — for
   `ARMATURE_AUTO` the **armature** must be active.
4. Prefer data manipulation (`vgroup.add`) over operators; it never fails on context.
5. `clean` → `limit_total` → `normalize_all`, in that order, then **verify** before writing.
6. Start build and import scripts with `read_factory_settings(use_empty=True)`, and measure on evaluated
   world-space vertices, never `bound_box`.
7. Never `bake_space_transform=True` on a rig, an animation, or a file that came out of Unity; check the root
   transforms against the source before overwriting (§8.2a).
