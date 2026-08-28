# MAGNIFIC 3D SCENES — PRACTICAL SURFACE STUDY — 2026-08-28

**Status:** fresh external research; NOT an `OPERATIONAL_RULE`  
**Scope:** current Magnific 3D Scenes surface as a candidate Banan ENVIRONMENT spatial-control scaffold

## Question
What does current Magnific `3D Scenes` actually provide, what happens after uploading a location image, and how should Banan test it before adopting it into the production contour?

## Exact-surface boundary
Current official Magnific documentation presents `3D Scenes` as a separate 3D tool at `magnific.com/pikaso/tools/3d-scenes` / the 3D tools menu. Current Spaces documentation does not document it as an ordinary Spaces node.

Therefore do not assume that a 3D Scenes scene is a normal Spaces node, port, or persistent reference object unless the exact account UI demonstrates that behavior.

If the user reaches 3D Scenes from a Space or sees an embedded/current integration not documented publicly, treat that as exact-account UI evidence and record it separately.

## Verified documented location-generation workflow
Official current Magnific flow:
1. choose a location source: preset, uploaded image, or Google Street View `Place`;
2. optionally add a subject;
3. click `Generate 3D scene`;
4. the image is reconstructed as a navigable 3D environment;
5. use `Compose` to build/navigate the scene;
6. use `Shoot` to position the camera, set FoV/zoom/aspect ratio, optionally add an HQ render prompt, choose Standard or High Quality, then Capture.

Source: https://www.magnific.com/ai/docs/3d-scenes  
Checked: 2026-08-28.

## Two materially different creation paths now observed
The current UI also exposes a right-side Magnific AI assistant able to call scene-building tools.

User execution on 2026-08-28 showed this path:

`attached reference image -> AI assistant -> explicit scene-tool calls -> primitive geometry / virtual-set blockout`

The assistant explicitly reported that it built geometry only and did not use the source image as a visible image plane. The resulting scene contained explicit objects/groups for floor, shell, columns, markings and cameras and was visually very coarse.

This is **not equivalent** to the documented location-generation path:

`Location: Image -> Generate 3D scene -> generated navigable world`

Do not use quality observed from the agentic geometry/blockout path as evidence about Marble image-to-world reconstruction quality. See `OBS-20260828-017`.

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
- cinematic settings including focal distance/aperture persist between Compose/Shoot according to current docs.

The docs do not currently enumerate every forward/back/left/right movement shortcut. Do not promote community-reported bindings as official UI facts without exact-account confirmation.

## Standard vs HQ
Official Magnific docs:
- `Standard` = near-instant viewport capture for composition/angle iteration; no AI credits;
- `High Quality` = AI-rendered production capture; AI credits apply;
- the same scene/world state persists between captures.

World Labs' May 2026 Magnific integration case study states:
- Marble supplies the spatial foundation as a navigable world;
- High Quality captures are processed through `Nano Banana Pro`.

Sources:
- https://www.magnific.com/ai/docs/3d-scenes
- https://www.worldlabs.ai/case-studies/magnific

## Product intent: control layer, not necessarily final viewport fidelity
World Labs describes the motivating problem as **control**, not basic image generation: prompt-based generators reinterpret each shot, whereas creators need to decide camera position, object placement and spatial relationships directly. Their Magnific case study explicitly frames 3D Scenes as a virtual studio where the spatial world persists and HQ is a separate AI rendering stage.

World Labs also describes 3D more generally as a shared interface between humans and AI — analogous to source/code for a spatial result. Their `3D as code` material explicitly discusses coarse 3D as a control/conditioning layer whose purpose is to make camera, layout and spatial edits explicit before downstream rendering.

Sources:
- https://www.worldlabs.ai/case-studies/magnific
- https://www.worldlabs.ai/blog/3d-as-code

**Banan inference:** a visually crude explicit-geometry blockout can still have practical value if it reliably communicates camera pose, scale, object placement and occlusion structure to the final renderer. Viewport beauty is therefore not the correct primary QC for that path. This is an `INFERENCE`, not a guarantee that Magnific actually preserves those controls well enough in HQ.

## People, animals and environment content
3D Scenes itself is not defined as an “empty-space-only” product: Magnific supports environment categories including Nature, Urban and Architecture, and objects/characters can be added as separate scene elements.

However, World Labs' current Marble image-input guidance explicitly says that **human and animal characters are not well supported by the world model yet** and recommends avoiding them in source images. Magnific's Street View path automatically removes people from panoramas. This supports an environment-first interpretation: persistent place/world first; important subjects added separately when possible.

Vegetation/natural environments are not excluded. Marble examples and Magnific templates include beach, desert, winter landscape and nature content. Static trees/terrain can therefore belong to ENVIRONMENT, but fine foliage/branches remain a harder representation problem than planar architecture, especially under large viewpoint changes. No current official source guarantees exact botanical reconstruction from one photograph.

Sources:
- https://docs.worldlabs.ai/marble/create/prompt-guides/image-prompt
- https://www.magnific.com/ai/docs/3d-scenes

## Fidelity boundary
A persistent navigable world is not the same as factual reconstruction of all unseen geometry.

World Labs explicitly notes that single-image world generation interprets the image creatively and may expand beyond what is visible. Multi-image, panorama and video inputs exist specifically because they provide more spatial evidence. The Marble documentation says characters are weak inputs and recommends clear depth, floor/wall/ground planes, good lighting and multiple spatial elements.

Therefore:
- source-visible structure is evidence;
- unseen reconstruction is generated hypothesis;
- a coarse virtual-set geometry can be useful as control without being visual truth;
- a photorealistic-looking generated world can still be spatially wrong.

Sources:
- https://docs.worldlabs.ai/marble/create/prompt-guides/image-prompt
- https://docs.worldlabs.ai/

## Banan implication
3D Scenes should now be evaluated as two distinct candidate mechanisms:

### A. Generated-world scaffold
`Location image/multi-view/pano -> generated navigable world -> camera -> capture`

Primary question: does the generated world preserve enough of the real environment under useful camera movement?

### B. Explicit virtual-set / blockout scaffold
`reference image + scene instructions -> coarse explicit 3D geometry -> camera/layout -> HQ AI render`

Primary question: can a deliberately simplified spatial representation transmit camera, scale, placement and occlusion constraints to Nano Banana Pro strongly enough that the HQ result reconstructs the desired real environment from the original visual evidence?

Branch B is especially relevant to Banan because it matches the project's minimum-sufficient representation doctrine: the 3D layer need not reproduce photographic appearance if its only job is to make spatial intent unambiguous.

Neither branch is accepted yet.

## Current practical recommendation
Do not judge the current coarse garage blockout by viewport photorealism alone and do not mistake it for successful image-to-world reconstruction.

The next highest-value test is **same camera, same coarse scene, HQ capture with the original garage image supplied/referenced if the HQ surface allows it**, then inspect whether Nano Banana Pro reconstructs photographic appearance while respecting the blockout's camera and topology. In parallel or afterward, separately test the documented `Location: Image -> Generate 3D scene` path if the current UI exposes it, so the two mechanisms are not conflated.

If HQ merely renders the crude block geometry more beautifully, branch B is low-value for Banan. If HQ uses the blockout as spatial conditioning while recovering the original location's photographic truth, then the user's proposed interpretation — 3D as a communication/control language for the renderer — is strongly supported.

## Status
`3D Scenes` remains a **candidate spatial-control scaffold**, not an accepted permanent Banan runtime component.
