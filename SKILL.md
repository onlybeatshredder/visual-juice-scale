---
name: visual-juice-scale
description: Score and upgrade any game, UI, website, or 3D scene on a 0-100 Visual Juice Scale built from 25 named techniques (HDRI lighting, soft shadows, ambient occlusion, PBR materials, normal mapping, procedural noise, subsurface scattering, decals, GPU instancing, vertex animation, Gerstner waves, caustics, planar reflections, GPU particles, tone mapping, color grading, global illumination, Fresnel rim light, emissive bloom, volumetric fog, depth of field, camera damping, squash and stretch, coyote time, hit stop). Use whenever the user asks to 10x/100x/1000x UI or game graphics, make something look better, add polish/juice, or judge how good something looks. Source video credited in README.
---

# Visual Juice Scale

25 techniques, 4 points each, 100 points total. Score what is actually visible in a screenshot or on device, never what the code claims. Then add the highest-value missing techniques until the target tier is hit, and re-shoot proof.

## The scale

| Score | Tier | What it looks like |
|---|---|---|
| 0-24 | Flat prototype | Default lighting, flat colors, hard shadows, stiff camera. Reads as a test scene. |
| 25-49 | Basic | Some lighting and materials, still obviously AI/default. |
| 50-69 | Polished | Deliberate light, materials, and post. Looks like a real product screenshot. |
| 70-84 | Juicy | Atmosphere, motion, and feel layered in. People screenshot it unprompted. |
| 85-100 | AAA-feel | Every category working together, tuned, nothing default left visible. |

Multiplier mapping (user language): **10x = 70+**, **100x = 85+**, **1000x = 95+** with proof screenshots at fixed angles, mobile portrait, and reduced-motion where relevant.

## Scoring each technique (0-4)

- **0** absent or default
- **1** present but untuned / barely visible
- **2** visible and working
- **3** tuned to the scene, clearly lifts it
- **4** signature quality, a reason the shot looks expensive

Score from evidence: screenshot, video, or live device. A technique in code that does not read on screen scores 1 at most.

## The 25, by category

### Light & Shadow (28 pts)
1. **HDRI lighting** — image-based environment light sets mood instantly. Prompt: "add HDRI lighting matched to [mood]". Godot: WorldEnvironment sky + ambient. Three.js: PMREM from an HDRI/room environment. UI equivalent: ambient gradient light source behind the layout.
2. **Soft shadows** — blurred, natural shadow edges, never hard CG edges. Godot: shadow blur / directional shadow softness. UI: layered soft drop shadows, one direction only.
3. **Ambient occlusion** — darkening in crevices and contact points. Bake into textures for mobile. UI: inner shadow / contact shadow under cards and buttons.
4. **Global illumination** — bounced light tints neighbors (red wall, red glow). Godot: SDFGI/SSIL on desktop, baked lightmaps or fake bounce lights on mobile. UI: color bleed from hero elements into surroundings.
5. **Fresnel rim light** — thin bright edge outline, separates character/object from background, strongest at night. Shader fresnel term. UI: 1px edge highlight on cards/buttons.
6. **Emissive bloom** — glow around light-emitting things. "Bloom" alone is often enough wording. Threshold it so only emissives bloom. UI: restrained glow on primary CTA / active states.
7. **Volumetric fog** — visible light volume: beams, ground mist, god rays. Godot: volumetric fog (desktop), layered transparent planes/fog + particles on mobile. UI: depth haze layers between foreground and background.

### Materials & Surface (20 pts)
8. **PBR materials** — roughness/metalness/normal maps beyond flat color. Leather is not shiny, metal is. Every material gets a roughness decision.
9. **Normal mapping** — fake bump detail (rock, sand, brushed metal) that reacts to light, zero extra geometry.
10. **Procedural noise** — break up every large flat surface: varied shades, blended textures, grain. Flat color fields are the #1 AI look. UI: subtle grain/noise overlay, never pure flat fills.
11. **Subsurface scattering** — light through leaves, skin, wax, frosted glass. Godot: SSS on materials (desktop), backlight fake on mobile. UI: translucency / frosted glass done with restraint.
12. **Decals** — projected marks: wear, traces in sand, bullet hits, stickers, labels. Cheap story detail. UI: badges, stamps, wear marks that tell a story.

### World & Water (24 pts)
13. **GPU instancing** — thousands of copies (grass, trees, rocks, crowd) at near-zero cost. Godot MultiMesh, Three.js InstancedMesh. UI: repeated pattern systems, not hand-placed copies.
14. **Vertex animation** — shader wind sway on grass/trees/cloth, no bones. UI: gentle idle micro-motion on hero elements (respect reduced-motion).
15. **Gerstner waves** — real ocean wave shape with sharp crests, plus foam. Not sine-wave water.
16. **Caustics** — dancing light patterns under water. Ponds and pools over open ocean. Animated texture projection is the cheap route.
17. **Planar reflections** — mirror water/floors. Tune transparency; reflections at full strength look fake. UI: glass sheen sweep on cards.
18. **GPU particles** — fireflies, dust, embers, rain, sparks. Ambient particles are the cheapest "alive" signal there is. UI: ambient particle field behind hero, sparse.

### Post & Camera (16 pts)
19. **Tone mapping** — filmic curve (ACES/AgX) so stacked effects do not blow out or oversaturate. Set this before judging any color.
20. **Color grading** — final look: contrast, saturation, split toning. Build a settings panel/sliders and tune by eye on the target device. UI: one deliberate palette grade across the whole surface.
21. **Depth of field** — background blur keeps focus on subject, distance reads stronger. Cutscenes and hero shots; sparing in gameplay. UI: blur-behind focus states, modal backdrops.
22. **Camera damping** — follow with a small delay/spring, never rigid lock. UI equivalent: spring easing on every transition, no linear motion anywhere.

### Feel (12 pts)
23. **Squash and stretch** — deformation on top of animation: jumps, landings, button presses. UI: press scale 0.97 with spring back.
24. **Coyote time** — grace window after leaving a ledge (platformers). UI equivalent: forgiving hit targets, undo windows, input buffering. Forgiveness reads as quality.
25. **Hit stop** — brief time slowdown on impact. UI equivalent: impact pause + haptic/shake on big actions, 40-80ms, never longer.

Bonus, not scored: **secondary motion** — small physics follow-through on parts (hats, antennae, scarf tails, card tilt lag).

## How to run a pass

1. **Score first.** Screenshot the current state (desktop + mobile portrait). Score all 25, total it, name the tier. No score, no upgrade claim.
2. **Pick by value, not order.** Biggest visible lift per hour first. Usual order: tone mapping, HDRI/environment light, soft shadows, procedural noise on flat surfaces, ambient occlusion, bloom, fog/atmosphere, particles, color grade, camera damping, feel trio.
3. **Name techniques explicitly** in prompts and code comments. "Make it look better" produces defaults; "add volumetric fog, Fresnel rim light, and ACES tone mapping" produces the techniques.
4. **Tune on the target device.** A grade that sings on desktop can crush on a phone. Reduced-motion: decorative animation off, core experience never gated.
5. **Re-score from new screenshots** at the same angles. Report before/after score and tier. If it did not move, say so.
6. **Performance guard:** instancing and baked AO are free wins; volumetric fog, planar reflections, DOF, and real GI are the expensive four. On mobile web, fake them (planes, baked, gradient) before shipping them real.

## Anti-patterns (instant score killers)

- Pure flat color fields with no noise, gradient, or texture
- Hard-edged default shadows, or shadows pointing inconsistent directions
- Bloom on everything instead of emissives only
- Oversaturated color with no tone mapping under it
- Rigid camera, linear easing, instant state changes
- One technique at 4 while its category sits at 0 (glow with no light design reads as a filter, not craft)
