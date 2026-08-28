# MAGNIFIC 3D SCENES — PRACTICAL SURFACE STUDY — 2026-08-28

**Status:** fresh external research; NOT an `OPERATIONAL_RULE`  
**Scope:** current Magnific 3D Scenes surface as a candidate Banan ENVIRONMENT spatial-control scaffold

## Question
What does current Magnific `3D Scenes` actually provide, what happens after uploading a location image, and how should Banan test it before adopting it into the production contour?

## Exact-surface boundary
Current official Magnific documentation presents `3D Scenes` as a separate 3D tool at `magnific.com/pikaso/tools/3d-scenes` / the 3D tools menu. Current Spaces documentation does not document it as an ordinary Spaces node.

Therefore do not assume that a 3D Scenes scene is a normal Spaces node, port, or persistent reference object unless the exact account UI demonstrates that behavior.

If the user reaches 3D Scenes from a Space or sees an embedded/current integration not documented publicly, treat that as exact-account UI evidence and record it separately.

## Verified workflow
Official current Magnific flow:
1. choose a location source: preset, uploaded image, or Google Street View `Place`;
2. optionally add a subject;
3. click `Generate 3D scene`;
4. the image is reconstructed as a navigable 3D environment;
5. use `Compose` to build/navigate the scene;
6. use `Shoot` to position the camera, set FoV/zoom/aspect ratio, optionally add an HQ render prompt, choose Standard or High Quality, then Capture.

Source: https://www.magnific.com/ai/docs/3d-scenes  
Checked: 2026-08-28.

## Camera/control facts
Official controls include:
- free camera position in the 3D environment;
- lateral pan: `Space + left click`;
- camera rotation: `Alt + left click`;
- zoom: mouse wheel;
- move up: `E`;
- move down: `Q`;
- FoV control;
- aspect ratio control;
- cinematic settings including focal distance/aperture persist across Compose/Shoot according to current docs.

The docs do not currently enumerate every forward/back/left/right movement shortcut. Do not promote community-reported WASD bindings as official UI facts without exact-account confirmation.

## Standard vs HQ
Official Magnific docs:
- `Standard` = near-instant viewport capture, intended for composition/angle iteration, no AI credits;
- `High Quality` = AI-rendered production capture, AI credits apply;
- the same generated 3D environment persists between captures.

World Labs' May 2026 Magnific integration case study adds an important implementation fact:
- the environment foundation is generated with World Labs `Marble` as a navigable 3DGS world;
- High Quality captures are processed through `Nano Banana Pro`.

Sources:
- https://www.magnific.com/ai/docs/3d-scenes
- https://www.worldlabs.ai/case-studies/magnific

Evidence class:
- Magnific workflow/capture controls: `EXTERNAL_FACT`, official exact Magnific tool surface;
- Marble/3DGS + HQ Nano Banana Pro implementation: `EXTERNAL_FACT`, primary technology-partner case study describing Magnific integration.

## Fidelity boundary
A persistent navigable world is not the same as factual reconstruction of all unseen geometry.

From one source image, unseen/occluded areas remain underconstrained. The 3D reconstruction is a **derived spatial representation**, not new factual ENVIRONMENT truth.

Official Magnific guidance for weak/blurry reconstructions:
- use higher-resolution, well-lit source imagery;
- if a single image is insufficient, try additional references.

The public docs do not currently specify a fixed optimal environment-reference count for Banan.

## Banan implication
3D Scenes is unusually well matched to Banan's spatial-control need because it separates:
- persistent scene/world state;
- camera position/orientation;
- FoV/framing;
- final AI rendering.

But adoption requires two independent checks:
1. **spatial scaffold fidelity:** does the generated world preserve the real location under useful camera movement?
2. **render fidelity:** when HQ/Nano Banana Pro renders the selected camera, does it preserve the scaffold's architecture/material relationships or reinterpret them materially?

A visually attractive HQ image does not pass if it breaks location truth.

## Current practical recommendation
For the user's first uploaded test image:
- do not add a subject yet;
- do not use HQ yet;
- generate the scene and test the empty environment in Standard first;
- branch camera tests from the same generated world;
- compare small rotation, lateral translation, forward/back translation and FoV changes as distinct operations;
- only after the scaffold is acceptable, capture the exact same camera in Standard and HQ to measure what the Nano Banana Pro render pass changes.

## Status
`3D Scenes` remains a **candidate spatial scaffold**, not an accepted permanent Banan runtime component.
