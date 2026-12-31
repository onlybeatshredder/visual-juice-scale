# Visual Juice Scale

A 0-100 scoring scale for game graphics and UI polish, built from 25 named techniques. Score what is visible in a screenshot, add the highest-value missing techniques, re-shoot, re-score.

**10x = 70+ · 100x = 85+ · 1000x = 95+**

| Score | Tier |
|---|---|
| 0-24 | Flat prototype |
| 25-49 | Basic |
| 50-69 | Polished |
| 70-84 | Juicy |
| 85-100 | AAA-feel |

Each technique scores 0-4: absent, present but untuned, visible and working, tuned to the scene, signature quality.

## The 25

**Light & Shadow:** HDRI lighting · soft shadows · ambient occlusion · global illumination · Fresnel rim light · emissive bloom · volumetric fog

**Materials & Surface:** PBR materials · normal mapping · procedural noise · subsurface scattering · decals

**World & Water:** GPU instancing · vertex animation · Gerstner waves · caustics · planar reflections · GPU particles

**Post & Camera:** tone mapping · color grading · depth of field · camera damping

**Feel:** squash and stretch · coyote time · hit stop

Full definitions, prompt wording, Godot/Three.js/UI equivalents, performance notes, and the pass workflow are in [SKILL.md](SKILL.md). It is written as an agent skill: drop it into your skills folder and your AI scores and upgrades against it whenever you ask for a design or graphics pass.

## Credit

The 25 techniques come from Stefan 3D AI's video [25 Words to Make Your AI Game Look Better](https://youtu.be/YKhldkWFodg). This repo turns his list into a scoring scale with UI equivalents and a verification workflow. Go watch the video, it is good.

Built by Beatshredder Digital. MIT license.
