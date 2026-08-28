# EXP-20260828-011 — 3D SCENES SINGLE-IMAGE SPATIAL SCAFFOLD

**Status:** PLAN — NOT RESULT

## Question
Does current Magnific `3D Scenes`, starting from one environment reference, provide a spatial scaffold useful enough for Banan camera control before subject integration?

## Important path split
Current UI evidence shows two different mechanisms that must not be conflated:

A. **Generated-world path**  
`Location: Image -> Generate 3D scene -> navigable generated world`

B. **Explicit blockout path**  
`reference image -> Magnific AI assistant -> scene-tool calls -> coarse explicit 3D geometry`

`OBS-20260828-017` is an observation of path B only. Its poor viewport appearance is not a result for path A.

This experiment is now split into `A` and `B` subfamilies. Compare them only after each has been evaluated on its own terms.

## Hypotheses
### A — generated-world scaffold
A single-image generated world may preserve enough stable location structure for modest camera movement and FoV control, with fidelity degrading as the camera reveals source-unconstrained geometry.

### B — explicit blockout scaffold
A coarse scene does not need photographic viewport fidelity if its geometry can communicate camera pose, scale, placement and occlusion structure to the HQ renderer, which then reconstructs photographic appearance from authoritative environment evidence.

## Exact surface/model
- Magnific `3D Scenes`, current account UI on 2026-08-28;
- current documented location-generation path where available;
- current agentic scene-building assistant path as directly observed;
- Standard and HQ are separate stages;
- World Labs case study reports Nano Banana Pro in HQ rendering.

## Fixed source
- user's parking-garage environment reference image;
- no CHARACTER/PRODUCT yet;
- same target camera across compared Standard/HQ captures where practical.

# Subexperiment A — generated world
## Independent variable
Camera operation inside one generated world:
1. rotation;
2. lateral translation;
3. forward/back translation;
4. FoV change.

## Output
- `A-S0` source-like camera;
- `A-S1` modest rotation;
- `A-S2` modest lateral translation;
- `A-S3` modest forward/back translation;
- `A-S4` FoV-only change.

## QC
- source-visible landmark identity;
- topology/spatial relationships;
- material stability;
- real parallax/occlusion response;
- newly revealed geometry quality;
- camera repeatability.

# Subexperiment B — explicit blockout as renderer control
## Fixed state
Use the currently built coarse garage blockout or a corrected minimal version of it.

## Primary test
Choose one useful camera in the coarse 3D scene and capture/render the exact same camera through HQ.

If the HQ interface allows the original garage image to be supplied/referenced, use it as authoritative appearance/environment evidence. Do not ask HQ to invent a different garage.

## Question
Does HQ:
1. preserve the blockout's camera position/orientation/FoV and major topology;
2. recover photographic appearance from the source evidence;
3. avoid reproducing crude primitive geometry literally;
4. keep the same location identity/material language;
5. produce a result useful as a target empty environment view?

## Success criterion for B
The blockout may look visually poor in the viewport and still pass if it functions as a low-cost spatial control representation and the HQ result is photographically credible while retaining intended spatial constraints.

It fails if HQ either:
- beautifies the crude block geometry without recovering location truth; or
- ignores the 3D camera/topology and freely redesigns the scene.

## Failure categories
- `F1` geometry/topology mutation;
- `F2` landmark identity drift;
- `F3` material/location drift;
- `F4` fake translation / no useful parallax;
- `F5` severe 3D artifacts;
- `F6` unusable invented geometry;
- `F7` camera control too coarse/unstable;
- `F8` HQ literalizes crude blockout instead of reconstructing source appearance;
- `F9` HQ ignores blockout spatial constraints.

## Results
### Path B current observation
A first assistant-built garage blockout exists and is visibly crude. This is recorded as `OBS-20260828-017`; it is **input state / observation**, not experiment success or failure.

### Controlled results
`PENDING USER EXECUTION`.

## Decision gate
- If B succeeds, retain explicit 3D blockout as a high-value minimum-sufficient camera/spatial control candidate for Banan.
- If B fails but A succeeds, retain generated-world scaffold only.
- If both fail materially, compare direct Change Camera / Nano Banana reference-native synthesis instead of forcing a 3D layer.

No path is promoted before controlled results.
