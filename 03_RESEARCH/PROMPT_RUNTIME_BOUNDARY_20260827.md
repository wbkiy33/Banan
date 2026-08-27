# Prompt/runtime boundary — official-source synthesis

**Date:** 2026-08-27  
**Status:** targeted research; supports `DEC-20260827-011`  
**Scope:** ChatGPT project operation + Magnific Spaces / Nano Banana Pro prompt architecture

## Question
How should detailed project knowledge be separated from Project Instructions, reusable scheme contracts and the text actually sent to an image generator?

## Official-source facts

### EF-PRB-001 — ChatGPT Projects separate project instructions from project context
**Authority:** OpenAI Help Center  
**Source:** https://help.openai.com/en/articles/10169521-projects-in-chatgpt  
**Verified:** 2026-08-27

Project instructions tell ChatGPT how to be helpful inside that project and apply across project chats. Project files/chats provide project context. Project instructions override global custom instructions inside the project.

**Boundary:** the page does not publish an exact optimal instruction length for Banan.

### EF-PRB-002 — OpenAI distinguishes behavior instructions from reference knowledge
**Authority:** OpenAI Help Center, GPT creation guidance  
**Source:** https://help.openai.com/en/articles/8554397-creating-a-gpt  
**Verified:** 2026-08-27

OpenAI describes Instructions as defining behavior, workflow and response policy, while Knowledge is reference material the model should draw from. The guidance recommends clear structure and concrete instructions.

**Boundary:** this page is GPT-builder guidance, not a claim that ChatGPT Projects and custom GPTs have identical implementation internals. It supports the semantic separation between behavior policy and reference material.

### EF-PRB-003 — GPT-5.6 guidance favors leaner, outcome-focused prompts and evaluation
**Authority:** OpenAI developer documentation  
**Source:** https://developers.openai.com/api/docs/guides/latest-model  
**Verified:** 2026-08-27

OpenAI recommends removing repeated instructions/examples when they are not needed, stating each instruction once, retaining examples/style guidance when they encode a product requirement or correct a measured gap, and validating changes on representative tasks. GPT-5.6 guidance also emphasizes goal, relevant context, constraints, required evidence, success criteria and output format rather than prescribing every step when unnecessary.

The published 10–15% evaluation improvement and 41–66% token reduction are explicitly workload-specific internal coding-agent results and are directional evidence only.

**Boundary:** this does not prove that shorter prompts are universally better, and it does not establish an optimal prompt length for Nano Banana Pro.

### EF-PRB-004 — Nano Banana Pro supports simple prompts plus explicit professional controls and reference roles
**Authority:** Google / Google DeepMind  
**Source:** https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/  
**Published:** 2025-11-20  
**Verified:** 2026-08-27

Google recommends describing subject, composition, action, location and style, then adding camera, lighting, format and other specifics when needed. Google states that simple prompts still work and recommends clearly defining the role of each uploaded reference image when multiple references are used.

**Boundary:** this guidance does not prescribe one universal role count or one optimal prompt length.

### EF-PRB-005 — Magnific Spaces exposes text Prompt and image Reference as separate input channels
**Authority:** official Magnific documentation  
**Sources:**
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/text-nodes
- https://www.magnific.com/ai/docs/nodes-and-connections
**Verified:** 2026-08-27

Spaces Image Generator accepts a text Prompt and optional image Reference inputs. Text nodes can provide prompts and use dynamic `@mentions`. Reference limits vary by model.

**Boundary:** separate ports do not prove deterministic semantic isolation or establish how much visual truth must be repeated in text for Nano Banana Pro.

## Banan synthesis

### I-PRB-001 — Detailed ontology is not a runtime prompt template
The repository may retain a rich model of PRODUCT/PERSON/WEAR/LOCATION/PHOTOGRAPHIC SYSTEM/SHOT/DERIVED PHYSICS without serializing that whole model into every Project Instruction or generator prompt.

### I-PRB-002 — Use a four-level representation stack
1. **Project Instructions** — compact operator behavior, routing, authority and persistence policy.
2. **Repository ontology/evidence** — detailed durable conceptual and factual knowledge.
3. **Reusable scheme contract** — semantic authorities, boundaries, invariants and conflict policy.
4. **Runtime prompt** — task-specific compilation containing only the information needed to execute the current generation reliably.

### I-PRB-003 — Runtime target is minimum sufficient specification, not minimum length
A runtime clause should normally exist because it supplies at least one of:
- a current task requirement;
- a necessary authority/conflict disambiguation;
- a required success criterion;
- a corrective detail retained because evidence shows it closes a measured failure.

Do not remove required constraints merely to shorten text. Do not add repetition merely because more text appears more controlled.

### I-PRB-004 — References are first-class information channels
Do not automatically restate every visible property of a well-prepared reference in text. Add explicit text when role disambiguation, fidelity-critical details or measured failures justify it.

## UNKNOWN / validation requirement
- Exact optimal Project Instructions length for Banan: **UNKNOWN**.
- Exact optimal Nano Banana Pro prompt length/structure in current Magnific Spaces: **UNKNOWN**.
- Whether minimal, bounded or full-contract prompting performs best for the current fashion stack: **experiment-required**.

Recommended controlled comparison: same references/settings/shot, compare `MINIMAL` vs `BOUNDED` vs `FULL CONTRACT`, then score SKU fidelity, character identity/body, environment, camera, pose and photographic coherence.
