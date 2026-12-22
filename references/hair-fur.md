# Hair and fur (Blender 5.2 and later)

## Pick the route

| Route | Use for | Catch |
|---|---|---|
| Native hair curves + Essentials node assets | A groom someone will comb, or that must follow a pose (Hair Dynamics) | Needs non-overlapping UVs |
| Curves generated from a script (`bpy.data.hair_curves`) | Matching a reference sheet region by region; rebuilds from code | Not bound to the surface, so it does not follow a rig |
| Cards, shells, painted texture | Games. GTA: `fivem-ped-workflow` (`ped_hair*`, `ped_fur`) | |

Particle hair is the old system. Do not start new work in it.

## Order of work

1. Sign off the silhouette. Apply scale (density counts the mesh's own area) and check UV overlap is 0.
2. Write down the regions and their flow direction from the reference: face, cheeks, ears, neck, body, tail, feet.
3. Guides: 2 points while setting directions, 3 for short fur, 8 for long, 15 for long human hair. Space them evenly.
4. Set Hair Curve Profile first, then Interpolate with a density mask (0 on mouth, eyes, bare soles).
5. Layers, each masked and A/B tested by toggling it: random trim, clumping at two sizes, frizz on about 20% of
   curves, strays on about 10%, a little curl at the tips.
6. Judge at full density, lit, and in 2 or 3 poses.

## Numbers to start from

| Item | Value |
|---|---|
| Long fur | 1,000,000 curves/m² at 0.2 mm radius, viewport amount 4%. Radius goes down as density goes up |
| Coverage check | density × π × radius²: about 0.1 to 0.3. Near 0.5 or above it renders as a solid mass |
| Randomness | Per curve, not per point |
| Trim Hair Curves | **Replace Length off** (the default turns every strand into 1 m), random offset about 5 mm |
| Clump | Guide distance 1 mm, guide mask 0.1; a second at 4 mm, 0.25, clump offset 5 mm |
| Strays | Noise, 5 mm, on 10% of curves |
| Shape inputs | 1 acts on the tip only, 0 the whole strand, negative the root. Negative frizz shape keeps clump and curl tips |

## Shading and review

- Cycles: Principled Hair BSDF. EEVEE: Principled BSDF with explicit colours (the hair BSDF renders dark there).
- Root darker than tip: Hair Info > Intercept drives a colour multiply (0.9 at the root to 1.4 at the tip made single
  locks readable on a grey coat). Hair Info > Random drives roughness 0.25 to 0.4.
- Compare to the reference on the reference's own backdrop and framing, side by side.
- Render once with the fur hidden too: holes, z-fighting and ragged paint hide under fur.

## Scripting Essentials assets headless (checked on 5.2.1)

```python
with bpy.context.temp_override(object=hair, active_object=hair, selected_objects=[hair]):
    bpy.ops.object.modifier_add_node_group(asset_library_type="ESSENTIALS", asset_library_identifier="",
        relative_asset_identifier="nodes/procedural_hair_node_assets.blend/NodeTree/Interpolate Hair Curves")
md = hair.modifiers.active
md.properties.inputs.Input_15.value = 20000.0        # density; md["Input_15"] raises TypeError
hair.update_tag()                                    # before reading the evaluated result, or it is stale
```

- Interpolate: `Input_15` density, `Input_14` density mask, `Input_17` viewport amount, `Input_16` seed. Read other ids
  from `md.node_group.interface.items_tree`.
- Background evaluation applies the viewport amount.
- `bpy.ops.object.curves_empty_hair_add()` sets surface, UV map and Hair Dynamics. After writing curve positions, run
  `bpy.ops.curves.snap_curves_to_surface(attach_mode="NEAREST")`.
- Curve sculpt brush strokes cannot be scripted. Write positions, or ask the person to comb.

## Generated-curve recipe (plush fursuit look, metres)

- Roots: area-weighted random points on the triangles. Flow, length and lift come from regions traced on the sheet.
- Radius 0.4 mm tapering to 12%. Body 200k curves/m², face 620k. Length 25 mm on the body, 8 to 15 mm on the face.
- Locks: about 22 strands per cell (KD-tree of random centres). Tips lean 45% toward the mean tip, each lock wanders 7%
  of its length, 4% of strands ignore their lock. More clump, wander or length reads feathery and spiky.
- Hero locks (forelock, cheek tufts): a guide spline with strands around it. Split each into about 6 tip directions or
  it reads as a rope. Keep per-strand noise at 1 mm or less or it reads frizzy. Many strands in a narrow lock read as a
  soft tuft; few strands spread wide read as wisps.
- Soft marking edges: jitter the colour lookup about 2 mm for strands only.
- Give the skin under the fur the same colours.

## Sources

Condensed from `scenario-blender-hair` in [scenario-labs/skills](https://github.com/scenario-labs/skills) (MIT), which
draws on talks by Daniel Bystedt (BCON23), Kerstin Schmidbauer (BCON25), Simon Thommes (Blender Studio) and Sara
Matsumoto (BCON24). Install that skill for tested hair-card and tube scripts and human parting lines. The
generated-curve recipe is our own.
