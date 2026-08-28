# ENVIRONMENT — GOOGLE CONTROL BASELINE — 2026-08-28

**Status:** current external-evidence baseline / research owner; NOT an operational contract
**Scope:** what official Google / DeepMind guidance establishes for Nano Banana Pro / Gemini Image environment-view control, and what remains UNKNOWN for Banan.

## Purpose
Use official Google guidance as the minimum evidence-backed starting point for Banan ENVIRONMENT/view-control experiments. Do not invent a structured camera-control syntax or promote unsupported camera semantics before empirical validation on the actual Magnific Spaces + Nano Banana Pro surface.

## Official Google baseline — KNOWN
Official Google / DeepMind guidance supports or explicitly recommends natural-language control involving:

- preserving the same subject / setting while generating another view;
- changing camera angle / viewpoint;
- composition / shot type, including examples such as wide shot, close-up, low-angle and panoramic-style framing;
- reframing / composition changes;
- aspect ratio / output format;
- focus / depth-of-field related photographic control;
- separating setting/location from composition, camera and lighting in prompt construction;
- generating details that become newly visible from a changed perspective.

This establishes a useful **Google-native baseline vocabulary**, not a deterministic geometry API.

Relevant official sources:
- https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/
- https://deepmind.google/models/gemini-image/prompt-guide/
- https://deepmind.google/models/gemini-image/pro/
- https://ai.google.dev/gemini-api/docs/image-generation

## Baseline representation for experiments
Until evidence shows a better representation, the default comparison condition should use **ordinary natural photographic language** aligned with Google guidance.

Conceptual form only:

`SOURCE IMAGE + SAME-SETTING INVARIANT + GOOGLE-NATIVE VIEW/COMPOSITION INSTRUCTION -> RESULT`

This is an experiment baseline, not a permanent runtime contract.

Do not introduce pseudo-machine fields, normalized numeric codes, invented coordinate systems or DSL syntax merely to make the interface look formal.

## Important UNKNOWNs for Banan
Official Google material found so far does **not** establish:

1. **Camera translation control**
   - reliable physical movement left/right/up/down/forward/back while independently preserving orientation;
   - explicit translation semantics distinct from camera rotation or reframing.

2. **Dolly vs FoV/lens distinction**
   - reliable instruction to move the camera physically backward/forward while keeping lens/FoV fixed;
   - reliable instruction to change FoV while keeping camera position fixed.

3. **Numeric camera precision**
   - deterministic execution of an exact requested yaw/pitch/roll angle;
   - metric translation in metres or absolute camera coordinates from one arbitrary image.

4. **Exact spatial reconstruction**
   - factual recovery of hidden/out-of-frame geometry;
   - exact 3D/topological preservation under large viewpoint changes.

5. **Large-navigation envelope**
   - the maximum useful camera-angle/viewpoint change before same-setting fidelity materially degrades.

6. **Optimal prompt/control representation**
   - whether plain natural language, professional photographic terminology, explicit geometric wording or any structured representation performs best in Magnific Spaces + Nano Banana Pro.

7. **Cross-view spatial consistency**
   - whether multiple generated views remain mutually compatible enough to treat the model as a controllable persistent scene representation.

All items above remain `UNKNOWN` until Banan tests them on the actual production surface.

## Explicitly rejected / suspended hypothesis
The previously proposed project-internal interface using fields such as `TRANSLATION_X`, `YAW_DEG`, `FOV_DELTA` and normalized levels `-3..+3` has no vendor or empirical basis and must not be used as current truth.

It may only reappear as an explicit experimental variant if there is a reason to compare structured syntax against the simpler Google-native baseline.

Related suspended candidate:
- `06_PATTERNS/active/ENVIRONMENT_VIEW_CONTROL_V0_1.md`

## Current experimental priority
Start from the Google-native capability set before extending it.

First establish actual behavior for:
- same setting + different angle/viewpoint;
- wide / close / low-angle / high-angle / panoramic or equivalent composition changes;
- reframing / aspect-ratio change;
- focus / depth-of-field where relevant.

Then test Banan-required extensions one by one:
- physical camera translation;
- translation vs rotation distinction;
- dolly vs FoV distinction;
- numeric angular control;
- increasing viewpoint-change amplitude;
- multi-view consistency.

The purpose of extensions is to identify **what is missing for full spatial control**, not to replace the evidence-backed Google vocabulary prematurely.

## Evidence discipline
- Google capability guidance != Magnific Spaces guarantee.
- Vendor wording != deterministic geometric accuracy.
- Plausible newly revealed content != factual hidden geometry.
- Experiment plan != result.
- A candidate prompt syntax != operational rule until repeated evidence supports it.

## Current project position
The Google-native natural-language camera/composition vocabulary is the **evidence-backed starting baseline**.

The complete Banan environment-control interface is still `UNKNOWN` and will be built only from demonstrated gaps and measured improvements over this baseline.
