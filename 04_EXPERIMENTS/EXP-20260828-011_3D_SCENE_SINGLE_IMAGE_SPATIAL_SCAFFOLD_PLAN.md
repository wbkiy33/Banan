# EXP-20260828-011 — 3D SCENES SINGLE-IMAGE SPATIAL SCAFFOLD

**Status:** PLAN — NOT RESULT

## Question
Does current Magnific `3D Scenes`, starting from one uploaded environment image, produce a spatial scaffold that is useful enough for Banan camera control before subject integration?

## Hypothesis
A single-image 3D Scenes reconstruction will preserve enough stable location structure for modest camera movement and FoV control to be useful as a target-camera scaffold, but fidelity will degrade as the camera reveals geometry not constrained by the source image.

## Exact surface/model
- Magnific `3D Scenes`, current account UI on 2026-08-28;
- image-to-scene reconstruction backed by World Labs Marble/3DGS according to the World Labs Magnific case study;
- **Standard capture only for this first experiment**;
- no Nano Banana Pro HQ render in the baseline.

## Fixed inputs
- the user's already uploaded single test environment image;
- same generated 3D scene for all baseline captures;
- no subject/character/product;
- no added 3D objects;
- no HQ prompt;
- same aspect ratio unless aspect ratio itself is being inspected later.

## Independent variable
Camera operation inside the same reconstructed world.

Treat operations as separate subfamilies rather than vague “zoom/move” commands:
1. camera rotation;
2. lateral camera translation;
3. forward/back camera translation;
4. FoV change.

Do not combine several large changes in the first baseline.

## Controlled variables
- same reconstructed world;
- same source image;
- Standard quality;
- no environment edits;
- no scene-state changes;
- no subject integration;
- no sequential regeneration of the world.

## Output set
Minimum useful baseline:
- `S0` — initial/original-like camera view;
- `S1` — modest camera rotation from S0;
- `S2` — modest lateral camera translation from S0;
- `S3` — modest backward/forward camera translation from S0;
- `S4` — FoV-only change from S0 with camera position/orientation otherwise unchanged.

Optional after the modest set passes:
- one medium translation/rotation revealing materially new geometry.

## Predefined QC criteria
### Location identity
- source-visible architectural landmarks remain recognizably the same objects;
- major materials/colors do not arbitrarily change;
- stable layout relationships remain plausible and mutually compatible.

### Spatial control
- the requested physical operation is actually distinguishable;
- translation creates plausible parallax/occlusion change rather than only crop/pan;
- FoV change does not masquerade as camera translation;
- camera can be positioned repeatably enough for shot design.

### Novel-view reveal
- newly revealed areas do not force major contradictions with source-visible structure;
- note every invented/unstable region separately from source-supported regions.

### Efficiency
- operator actions are low enough that the scaffold is practically useful;
- Standard captures remain cheap enough for iterative blocking.

## Failure categories
- `F1` geometry/topology mutation;
- `F2` landmark identity drift;
- `F3` material drift;
- `F4` fake translation: crop/pan-like behavior without convincing parallax;
- `F5` severe holes/blur/splat artifacts;
- `F6` unusable newly revealed geometry;
- `F7` camera control too coarse/unstable for production blocking.

## Confounders to record
- source resolution;
- source lighting/exposure;
- source lens/distortion;
- amount of visible depth and occlusion;
- whether the source itself contains transient people/objects;
- any account/UI option not documented publicly;
- whether the initial reconstructed camera matches the original image closely.

## Results
`PENDING USER EXECUTION`.

Do not infer a result from vendor claims or visual plausibility alone.

## Interpretation gate
- If modest rotation/translation/FoV passes, retain 3D Scenes as a spatial-scaffold candidate and run a separate **Standard vs HQ at identical camera** test.
- If modest movement already breaks location truth materially, do not spend subject-integration effort on this scene; first test stronger source evidence / additional overlapping environment references or compare against Change Camera/direct Nano Banana.

## Decision
`PENDING`.
