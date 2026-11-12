# Magnific Spaces — multi-shot studio apparel photography from a fixed person and SKU

**Status:** external research + candidate workflow, NOT a validated production result
**Checked:** 2026-11-12
**Surface:** Magnific Spaces, Image Generator with Nano Banana Pro where explicitly selected
**Question:** Given several genuine input photos of the SAME person wearing the SAME product, obtain an efficient series of independent professional studio photographs with distinct poses/views, while preserving visual SKU, person, material and lighting identity.

## External facts (exact source and scope)

1. **Spaces Image Generator** accepts a text Prompt and multiple image References; per-model maximum is shown by the model's feature tag, not a stable generic fixed limit. Resolution may support 1K/2K/4K; Number of Generations 1–10 produces multiple samples for one instruction. Some inspector controls are model-dependent. References guide generation rather than acting as hard locks.
   Source: https://www.magnific.com/ai/docs/image-nodes ; https://www.magnific.com/ai/docs/image-models-and-modes
2. **Spaces branches** can share one image output across many downstream generators. Independent branches can execute concurrently through Run Workflow. Run Downstream avoids rerunning unchanged upstream. Per-node generation history preserves settings.
   Source: https://www.magnific.com/ai/docs/nodes-and-connections
3. **List** can batch multiple text prompts into a generator, processed item-by-item (not proof of concurrent execution). Explicit rollout warning: may not yet exist in the account.
   Source: https://www.magnific.com/ai/docs/utility-nodes
4. **Variations** processes a SINGLE image input into a grid (2x2, 3x3, 4x4), optionally split into independent downstream outputs. Modes: Angles (specific camera viewpoints), Custom (prompt-based variants), Storyboard (prompt-based sequence). Explicit gradual-rollout warning. Angles ≠ controlled distinct body poses; Custom suitability is a hypothesis.
   Source: https://www.magnific.com/ai/docs/image-nodes ; https://www.magnific.com/ai/docs/image-models-and-modes
5. **Spaces Change Camera Angle** synthesizes an unseen view. Official Spaces doc reports horizontal -90..90 degrees with one ref, -180..180 with multiple; vertical -90..90; close-up 0..10 single ref. The Image Editor is described as terminal without output ports. This must not be confused with separate Magnific Change Camera and API controls.
   Source: https://www.magnific.com/ai/docs/image-nodes
6. **Flows** can package a validated Spaces graph as a reusable single-click workflow exposing user-facing inputs, with UI, Spaces, MCP, or API invocation documented. Packaging does not prove fidelity.
   Source: https://www.magnific.com/ai/docs/flows
7. **Official fashion example** connects model/outfit photos, Image Generator(s), prompts, scene/pose variants, and Groups. The Jan 9 2026 example uses Seedream 4, NOT a controlled Nano Banana Pro test.
   Source: https://www.magnific.com/blog/ai-models-for-fashion-brands/
8. **Creative-partner template** Ohneis' 'Create sport brand visuals' takes product image plus context examples and runs coherent variants. It serves creative marketing, not verified exact SKU studio fidelity.
   Source: https://www.magnific.com/blog/spaces-by-ohneis/
9. **Nano Banana Pro** is advertised by Magnific as consistent for faces/products and up to 4K, priced 75 credits per 1K/2K generation and 150 for 4K as of check; exact in-account Run button remains source of billed cost.
   Source: https://www.magnific.com/ai/nano-banana/nano-banana-pro
10. **Reference limits must NOT be ported across surfaces**: Magnific API documentation on 2026-11-12 says Nano Banana Pro reference_images maximum **14** (not the previously catalogued 3); Google model/API also documents up to 14 but includes conflicting high-fidelity object figures (table 6, limitations 5); Magnific Spaces only documents model-dependent feature tags and must be checked in exact UI.
    Sources: https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro ; https://aistudio.google.com/docs/image-generation ; https://www.magnific.com/ai/docs/image-models-and-modes
11. **Google official prompt guidance** recommends explicitly assigning roles when supplying different reference images and using camera, composition and lighting specifications. This is adjacent model/provider guidance, not verified exact Spaces reference binding.
    Source: https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/

## Candidate approaches for the stated objective

**A — Baseline first trial, independently branched images (no rollout-dependent nodes).** Connect the same accepted visual source pack, each of the few truly informative input images, to each Nano Banana Pro Image Generator's Reference port. Each generator has one explicit shot directive. Run the entire graph once. This yields separate final files and allows diagnosis per shot. Avoid output-1 -> output-2 -> output-3 chaining unless justified. If the pack includes conflicting lighting or different product versions, resolve authority before generation.

**B — List-based series.** One fixed reference pack; List(Text) of different shot directives feeding an Image Generator. Requires checking List availability and whether fixed multi-reference plus batch text behaves as intended. One click ≠ one inference, and List docs say item-by-item processing.

**C — Variations/Angles exploration.** One accepted input image, chosen viewpoint options, grid, Split Output. Good hypothesis for viewpoint coverage. Not established that it preserves clothing SKU or independently directs professional poses. Unlike A/B, it is documented as single-image source. Requires checking rollout and QC.

**D — Change Camera Angle.** For targeted view adjustments, especially when side/back visual truth exists; distinct from pose generation. Terminal Image Editor may require asset reimport for later stages.

**E — Flow wrapper.** Only after acceptable A or B behavior is proven; expose product images + shot family as flow inputs. Not a fidelity solution by itself.

## Practical shot matrix — suggested, not an official preset

- Frontal full-length neutral product hero.
- Left three-quarter, mild weight transfer.
- Right three-quarter, natural step or controlled studio movement.
- True side profile or controlled turn.
- Rear three-quarter or rear (only if backside garment evidence provided).
- Medium crop highlighting garment construction without occluding key SKU areas.
- Dynamic editorial pose with unobstructed product.
- Detail close-up of a real, visibly supported feature.

For product truth use visible real photos as authority; pose and camera may vary while new folds/shadows/occlusion are physically derived. Preserve the lighting SETUP and studio identity, not identical pixelwise shadows under different viewpoints/poses. Exact unseen construction is UNKNOWN; a credible hallucination is not a verified fact.

## Suggested minimum matched test (experiment PLAN, not result)

Hold same input pack, 2K, same model and similar shot directives; compare A versus B where List available, and C as distinct creative mechanism. Record for each image: SKU construction/logo/color/material, face/body identity, fit, required pose and view, lighting and photographic coherence. Count usable distinct shots and credit consumption (inspect Run button); retain images and conditions in the independent product workspace. If exact SKU views fail, add supporting genuine source images or restrict view rather than lengthening generic prompt. Do not promote the candidate to validated rule without exact-stack evidence.

## Unknown / limitations

- Availability of List and Variations on user's account, and exact Nano Banana Pro Spaces maximum/optional controls.
- Success rate for unique views and genuinely varied poses from real multi-photo apparel inputs.
- Number of pixels allocated per split Variations image and whether final independent enlargement affects garment detail.
- Reference weighting/order and direct Reference vs textual @mention semantics.
- Underlying precise consistency across multi-shot series and how many inputs are actually optimal for each SKU class.
- No controlled benchmark or in-account test was performed here.

## Boundary

This research belongs to Banan transfer methods only. The current photos, identity, exact SKU, input names, accepted results, run log and QC belong to the independent product project. No new system-level DEC or universal workflow rule follows from this research.
