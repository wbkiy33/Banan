# OBS-20260828-017 — 3D SCENES ASSISTANT BLOCKOUT IS NOT WORLD RECONSTRUCTION

**Type:** USER_OBSERVATION  
**Date:** 2026-08-28  
**Surface:** current Magnific 3D Scenes UI

## User action / visible state
Inside an already open `3D Scenes` scene, the user attached the parking-garage reference image to the right-side Magnific AI assistant and instructed it to create the corresponding 3D scene in the current world, using the image only as reference and not as a visible image plane.

## Observed result
The assistant reported that it called scene tools and built the scene as geometry only. The visible result was a coarse blockout made from simplified floor/wall/column/marking geometry with cameras and scene hierarchy. It was visually far below the source photograph and not suitable as a final environment render.

The UI itself showed explicit scene objects/groups such as camera, floor, garage shell, red pillars and lighting/floor markings, consistent with an agent-built virtual set rather than a direct photorealistic image-to-world reconstruction.

## Boundary
This observation must **not** be generalized to all Magnific `3D Scenes` image reconstruction quality.

The observed path was:

`reference image -> Magnific AI assistant -> scene-tool calls -> explicit coarse 3D geometry/blockout`

This is materially different from the separately documented location-generation path:

`Location: Image -> Generate 3D scene -> generated navigable world`

The first path tests agentic scene construction / spatial blockout. It does not by itself test Marble-based image-to-world fidelity.

## Practical implication
For Banan, coarse scene geometry may still be useful as a camera/layout control representation even when its viewport appearance is poor. Final visual usefulness must be judged separately through the downstream HQ AI render or by testing the actual image-to-world generation path.

## Status
Observation captured. No universal quality conclusion about `3D Scenes` has been promoted.
