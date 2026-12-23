# HoloRay — RayTK-style raymarching for Resolume

Started 2026-12-23 (Joshua: "the ultimate glsl raymarching shader transformer…
recreating raytk basically for resolume" + "make the ui and controls and presets
super easy to attain and control and dial in").

## What RayTK actually is (docs: t3kt.github.io/raytk, github.com/t3kt/raytk)
- Every operator (ROP) is a typed GLSL function definition: return type
  (`Sdf` / `float` / `vec4` / `Ray` / `Light`), coordinate type
  (`vec3` / `vec2` / `float`), plus context + exposed variables.
- 17 categories: Camera, Combine, Convert, Custom, Field, Filter, Function,
  Light, Material, Output, Pattern, Post, Sdf, Sdf2d, Time, Utility, Volume.
- Regular ROPs output a definition table describing themselves + inputs.
  The Output ROP (`raymarchRender3d`) collects the network, generates ONE
  shader + uniforms, runs it in a GLSL TOP. Scene fn is called per march
  step, camera fn per pixel, light/material fns on surface hit.
- License CC BY 4.0 — architecture can be learned from; public copy stays in
  Joshua's own terms (standing rule, no "X meets Y").

## The Resolume translation (the actual design decision)
Resolume has no network editor and FFGL params are a flat list, so 1:1 inside
Resolume is impossible. Split it:
1. **Studio** (authoring + compiler): chain/node UI, live preview, presets,
   macros. Lives standalone first; later a HoloMapper Studio node family.
2. **Runtime** (in Resolume): the compiled single shader.
   - Export A: ISF `.fs` — native Resolume, named knobs, clip texture input.
   - Export B: HoloMultiLoader pack (`image.glsl`) — uniform-float knob
     harvesting, buffers/feedback available, iChannel1 = clip.
   - Export C (later): FFGL plugin that hot-loads a scene file and exposes
     harvested knobs — only worth it if ISF/loader limits bite.
3. **Transformer both ways**: graph → GLSL (done v0), and pasted Shadertoy /
   raw GLSL → a Custom operator node with harvested uniforms (v2), so any
   existing shader becomes a node in the chain.

## UI law (Joshua, 2026-12-23)
Presets one tap. Six macro dials (FORM / WARP / FUSION / COLOR / CAMERA /
GLOW) move whole parameter families — that's how you "dial in" live.
Fine controls exist but folded into sections, one open at a time, with
−/+ steppers and tap-value-to-reset. Randomize + Mutate + 4 save slots.
Never a wall of 23 sliders again (v0-lab-bench.html kept as the anti-example).

## v0 shipped (index.html, this folder)
- Operators: 10 SDFs (sphere, box, boxFrame, torus, cylinder, capsule,
  octahedron, gyroid, mandelbulb, plane), 8 filters (twist, bend, rotate,
  mirror, repeat, onion, displace), 5 combines (union, smoothUnion,
  subtract, smoothSubtract, intersect), basicMat + clip-texture material,
  orbit lookAt camera, point light, soft shadow, AO, glow/fog.
- Two SDF branches, each with its own filter chain, combined, materialised.
- 6 presets, 6 macros, randomize/mutate, 4 localStorage slots.
- Exports ISF + loader GLSL from the same compiler; 23 named knobs.
- Verified: JS syntax, 400 shape/filter/combine combos generate clean GLSL,
  ISF header JSON parses (24 inputs). NOT render-verified: sandbox Chromium
  is policy-blocked on this VM; Joshua's phone/Resolume is the proof.

## Roadmap tiers
- **v1 operators**: fields (wave/noise/voronoi driving displacement + color),
  assignColor/assignUV, radialClone/gridClone as first-class, elongate,
  knife, rounding, multiLight, modularMat pieces (diffuse/spec/fresnel/AO
  as separate contributors), background operator, post (bloom-ish glow pass
  via loader buffers).
- **v2 transformer**: paste GLSL/Shadertoy → Custom SDF/field/material node,
  uniform harvesting, coordinate/time/texture convention rewriting,
  hg_sdf + iq primitive library import.
- **v3 graph**: true node editor (multi-branch trees, shared subgraphs,
  variables like RayTK's exposed vars), scene file format (.hray JSON),
  HoloMapper Studio integration, FFGL hot-load runtime if needed.
- **Performance**: step budget per operator, bounding-sphere early-outs,
  render-scale knob, quality presets (live / pretty) as one tap.

## v0.2 (2026-12-23, his asks)
- 🎲 Shape 2 only: re-rolls branch B (shape/warp/size/offset or gate spacing
  in travel, hue) without touching the rest of the look.
- Camera modes: Orbit / Tunnel / Box Travel, segmented control under preview.
  Tunnel: Shape A's z=0 slice extruded as a shell = tube profile; Shape B
  repeats down the corridor as gates/ribs (GateGap knob). Box Travel: square
  profile forced, Shape B = frame ribs. Headlight shading, banked camera.
- Turning modes: Straight / Sway / Spiral / Hard Turns (value-noise path,
  corridor bends, camera follows + banks). TravelSpeed/TurnAmt/GateGap are
  exported knobs; CAMERA macro drives speed + turn amount. 3 travel presets.
  Full randomize now sometimes lands in travel mode.

## Live
- https://joshuagwatts.github.io/holoray/ (repo joshuagwatts/holoray, public,
  published 2026-12-23 at Joshua's tap; Pages build verified, live bytes
  md5-identical to local index.html). Push updates with gh_push.py
  --repo joshuagwatts/holoray --branch main --root ~/workspace/holoray
  --add index.html --add SPEC.md, then verify build + live md5 before
  handing him the link.

## v0.3 (2026-12-23, his feedback: camera slamming through Shape 2)
- Gate aperture: smooth-subtracted cylinder down the corridor axis carved
  out of every gate (`Aperture` knob, FUSION macro drives it) — camera
  threads the center of any gate shape. Shape-2 dice in travel now picks
  gate-friendly shapes and always sets a flyable aperture/size/spacing.
- Presets sorted + grouped (Orbit / Travel) with rail labels, tuned values,
  + Ring gates and Blob gates travel presets. 11 presets total.

## Version links (Joshua, 2026-12-23: "make version links as we make this
## better so we keep old versions")
- Root https://joshuagwatts.github.io/holoray/ = latest.
- Frozen archives: /v0.1/ (macros+presets, orbit only), /v0.2/ (tunnel/box
  travel + turning + Shape-2 dice), /v0.3/ (gate aperture, sorted presets).
- Release process: bump version badge + nav in index.html, copy index.html
  to vX.Y/index.html, push root + new version dir + SPEC.md, verify Pages
  build and md5 of root AND the new version URL before handing links.
  Old version folders are never edited after release.

## v0.4 (2026-12-23, his feedback: "the box can be everything")
- Box Travel redefined: discrete rooms repeating down the path, room = ANY
  Shape A shell (sphere/octahedron/gyroid/mandelbulb/box...) with doorway
  carved through, Shape B = sculpture inside each room. GateGap = room
  spacing (smaller = merged chambers, larger = floating rooms). Tunnel
  remains the continuous extruded tube — the two modes are now distinct.
- 🎲 Shape 1 only dice added (room/profile re-roll). + Sphere rooms,
  Octahedron rooms, Bulb caves presets. Frozen at /v0.4/.

## v0.5 (2026-12-23, his ask: remember/store his slot looks)
- Slots are localStorage on his phone (per-origin, carry across versions);
  Muse cannot read them directly. Bridge: "Share this look" copies a
  #look=<base64url state+vals+macros> link that loads that exact look;
  "Copy my slots" copies all 4 slots as one JSON paste; Restore accepts
  that paste back. When Joshua pastes slots/links in chat, bake them into
  the app as named presets (his looks) + store the JSON in the repo
  (looks.json) so they survive phone/browser changes. Frozen at /v0.5/.
