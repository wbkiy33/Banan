# FASHION_CASE_002 — CURRENT CASE STATE

**Status:** ACTIVE  
**Updated:** 2026-09-29  
**Role:** canonical owner of mutable production truth for the current dark-navy tracksuit cover-image series.

## Objective
Create a series of premium, photorealistic e-commerce / editorial cover images from one accepted person+outfit reference while preserving exact product and person truth.

Operational contour:

`ONE ACCEPTED PRODUCTION_ANCHOR + CURRENT SHOT -> ONE NEW PHOTOGRAPH`

Branch each new shot directly from the accepted anchor; do not use output-to-output chaining by default.

## PRODUCTION_ANCHOR — current authority
The supplied accepted full-body reference is the sole primary visual authority for:
- the same recognizable male model: face identity, hair, visible body character and proportions;
- the exact same two-piece tracksuit / SKU;
- garment construction and visible details;
- garment-on-body silhouette and fit;
- exact color identity;
- material appearance as visible in the reference.

## Fixed garment requirement
The tracksuit has a **free / relaxed fit** as shown in the accepted anchor.

This is gating product truth:
- do not tighten the jacket or trousers;
- do not make the silhouette slimmer or more fitted;
- do not reduce garment width, volume, length or ease;
- do not visually shrink the outfit around the body;
- preserve the same garment-to-body proportions and overall relaxed silhouette from the anchor.

Derived folds, drape, shadows and highlights may change naturally with pose and lighting, but they must not be used to reinterpret the outfit as a tighter or smaller garment.

## Fixed identity / color requirement
Preserve the same recognizable model and the same color identity from the accepted anchor.

The outfit should remain near-black / very dark navy as established visually by the anchor. Lighting may reveal dark-blue midtones and fabric structure, but must not shift the base garment color to a brighter blue, gray or black different from the anchor.

## Variable shot state
Per-shot variables may change:
- pose / action;
- facial expression / gaze;
- camera / crop / composition;
- environment;
- lighting;
- derived folds, shadows, highlights, perspective and occlusion.

These variables must not redesign the person or the outfit.

## Current shot candidate — PREMIUM LIGHT STUDIO
- premium very light cool gray-beige studio background, not pure white;
- full-body cover frame; subject occupies approximately 82–88% of image height;
- one foot 10–15 cm forward;
- shoulders slightly turned from strict frontal while retaining a strong product-facing read;
- arms relaxed naturally;
- composed, natural expression;
- large soft key from front-side;
- subtle rim/separation light along shoulders, sleeves and trousers;
- front exposure remains dominant; avoid a backlit silhouette look;
- preserve near-black/dark-navy base color while revealing restrained dark-blue tonal separation, folds and fabric structure;
- remove the wristwatch;
- keep clean white sneakers;
- photorealistic premium commercial fashion/product photography.

## Runtime posture
Use one fixed MASTER block for product/person authority and a separate variable SHOT block for each cover-image concept. Keep runtime text minimum-sufficient; add corrections only for observed failures.
