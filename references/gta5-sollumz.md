# GTA V assets from Blender (Sollumz)

Facts every GTA V model needs, whether it is a vehicle, a prop or an MLO. Props and the build-from-code audits: then
`fivem-prop-workflow`. Vehicles: then `fivem-vehicle-workflow`
(Rockstar's vehicle conventions, CodeWalker dump tools). Interiors: use `rivo-mlo` (if installed) for personal work and
the manual [fivem-mlo-workflow](https://github.com/cuppacodes/fivem-mlo-workflow). Rockstar's way is the
default; check a vanilla asset instead of guessing.

Match texture resolution to a vanilla asset of the same kind. Pack the atlas by part shape, share mirrored halves,
and leave as little empty space as possible.

## Sollumz export

- A texture's in-game name comes from `image.filepath` (basename, lowercased), not the image datablock name. For a
  render-target or shared texture, create an image and set `filepath_raw = "//<name>.dds"`, then untick `embedded`.
- Sollumz flips V on import and export: Blender v = 1 - GTA v.
- New shader materials: `from bl_ext.user_default.sollumz.ydr.shader_materials import create_shader`;
  `create_shader("vehicle_dash_emissive.sps")`.
- New bones (extras, extra indicators) need the template's bone flags copied (RotX/Y/Z etc.) and a vertex group per
  part named exactly after its bone.
- Blender 4+/5 keeps vertex group *names* on the mesh, not the object. `mesh.copy()` carries them: a part split off the
  chassis keeps `chassis` as group 0 holding every weight, so rename that group to the part's bone (adding the bone's
  group leaves it empty and the part stays on chassis, where turnOffBones can't hide it). Giving an object a fresh
  mesh (`o.data = new`, or a new LOD mesh) drops the groups: add the bone's group again for every LOD mesh.
- Writing CodeWalker XML yourself: the LOD lists are `DrawableModelsHigh`, `DrawableModelsMedium`, `DrawableModelsLow` and
  `DrawableModelsVeryLow`. A wrong name (`DrawableModelsMed`) is dropped without an error. Convert back with `bin2xml` and
  count the LODs. The bounding box and sphere must cover every LOD.
- A mesh used only by name (e.g. mod LODs kept in a custom prop) has no users and is purged on save: `use_fake_user`.
- Sollumz exports per-corner loop normals, but it triangulates the evaluated mesh with `bmesh.ops.triangulate` first,
  and custom normals on quads and ngons are re-read against the new triangles: corners come out several degrees off,
  some flipped. In game this reads as blotchy, dirty-looking paint and dented glass; Blender previews never show it.
  Before export, triangulate every LOD mesh yourself and set each corner's normal again from its (original face,
  vertex) pair; then compare the exported XML normals with Blender's corner normals.
- File memory: FiveM's 16 MiB limit is on the RSC7 resource sizes, not the size on disk. Read them from the header:
  bytes 8-11 (virtual) and 12-15 (physical) are packed page flags; size =
  `(b27 + 2*b26 + 4*b25 + 8*b24 + 16*bits17-23 + 32*bits11-16 + 64*bits7-10 + 128*bits5-6 + 256*b4) * (0x200 << (f & 0xF))`.

## Textures

- One texture dictionary per asset (`<name>.ytd`, or a shared `X_txd.ytd` for an MLO): archetypes / `txdName` name
  it, and Sollumz materials set `texture_properties.embedded = False`. Embedding nothing in the drawable keeps it small
  and lets several models share textures.
- Every Blender material that maps to its own texture set adds a set to the ytd (about 0.5 MiB at vehicle sizes):
  reuse an existing material for tiny parts.
- Reuse vanilla textures where they fit (copy the `<Item>` blocks and dds from exported vanilla ytd XML).

## Previews

- Sollumz shader materials render pink in Blender: preview the model before the Sollumz conversion, or swap in a
  Principled material (diffuse image + alpha) for the picture only.
- Magenta = a texture the drawable doesn't embed; the game takes it from the archetype's txd or a parent txd. Load the
  dds into the empty image for previews only.
- Black (not magenta) props: for a texture missing beside the xml, the CodeWalker XML import makes a GENERATED black
  image at full size, so a `size[0] == 0` test misses it. Re-point images whose `source == "GENERATED"` too
  (`img.source = "FILE"; img.filepath = dds; img.reload()`). Most furniture with a shared ytd hits this.
- Interior preview camera: stand in a room corner (then a wall middle) at least 0.6 m from every prop's footprint,
  inside the room outline (chamfers), with no tall prop in the first 2.5 m of the view line.
- Cutout / cloth / foliage shaders render black in EEVEE; foliage stays dark even after a swap (GTA tints it in game).
- Back-face culling (`material.use_backface_culling = True` on every material) shows single-sided shells the way the
  game does.

## Gen9 (GTA V Enhanced)

- Two routes. **Sollumz 2.8+** (checked on 2.9.1) imports and exports gen8 and gen9 binaries directly (via
  the optional PyMateria, Windows only), YMAP included; only YCD and YNV still go through CodeWalker XML. Pick format and
  version in the export settings: the default is all four, split into `gen8/` and `gen9/` folders. Then still verify as
  below. **Classic:** export CodeWalker XML from Sollumz,
  convert XML to gen8 binaries (CodeWalker, or `mapscan xml2bin` from the [FiveM prop workflow](../../fivem-prop-workflow/SKILL.md)), then
  `AlchemistCli -f <in> <out>` to gen9 (Enhanced wants ydr v159). Retry a failed file once with `--relaxed`. Gen9 files
  go in `stream_enhanced/`.
- Editing a file that is already gen9: `mapscan bin2xml` reads it, edit the XML, `mapscan xml2bin` writes gen8, then
  `AlchemistCli -f --fail-on-error <in> <out>` to gen9. AlchemistCli converts forward only: the build checked in Dec 2026
  has no `--reverse` or `--dry-run`.
- Small edits to a finished gen9 file (swap textures in a ytd, rescale UVs) need no Blender: run Blender's own
  `<version>/python/bin/python.exe` with Sollumz's `site-packages` (the one holding `szio` and `pymateria`) and Blender's
  (numpy) on `PYTHONPATH`. In 5.3 Sollumz's is `extensions/.user/user_default/sollumz/lib/python3.13/site-packages` in
  the Blender user folder. `szio.gta5.assets.try_load_asset(path, return_target=True)`, edit
  `models[lod][i].geometries[j].vertex_buffer["TexCoord0"]` or `textures[name].data`, `save_asset(asset, [target], dir, name)`.
  Load the result again and compare it with what you saved. On a door this zeroes the
  collision's inertia (`fivem-prop-workflow`, Symptoms). Fix the source too, or the next export undoes it.
- A plain colour on a 2 m UV tile hides a texture size that is too big: a dirty or patterned version of it comes out flat.
- Before shipping: reopen the converted gen9 binaries (`mapscan bin2xml`, or Sollumz) and check transforms, texture refs,
  indices and extents. An old CodeWalker release loads gen8 only and shows a gen9 file as empty.
- Two exports of the same scene never match byte for byte (size can differ too): compare the reopened contents, not hashes.
- Enhanced crashed on models with more than 127 geometries (found in builds; no public doc), and community reports put
  a crash at 128 materials per drawable: assert both per model in the build.
- FiveM warns on any streamed file over 16 MiB of physical or virtual memory (yft and ytd alike).

## Running Blender for GTA builds

Sollumz is an add-on, so headless builds must not use `--factory-startup`. The other launch rules are in
[SKILL.md](../SKILL.md), *How to drive it*.
