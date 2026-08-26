# OBS-20260826-005 — Image Generator has a local prompt field; user proposes writing shot instructions there

- **Status:** captured
- **Provenance:** direct current user report plus user-supplied Magnific Spaces screenshot on 2026-08-26
- **Surface:** Magnific Spaces
- **Model:** current Nano Banana Pro project context; model label in screenshot is truncated and does not independently establish the exact selected model variant
- **Task:** simplify MASTER + per-shot prompt composition for continuous apparel fashion generation

## Observation

The supplied current Image Generator screenshot shows a direct text/prompt field on the generator card with placeholder text `Describe the image you want to generate...` beneath the image/output area.

The user proposes abandoning a separate CURRENT_SHOT Text node and instead writing each shot's changing instructions directly in this generator-local description/prompt field, while keeping the stable MASTER/rules layer separate.

## User reasoning / intent

The proposed simplification is intended to keep:
- MASTER = stable series/reference/continuity rules;
- Image Generator local prompt = current task / current shot;
- references = separate visual inputs.

The user asks whether this is preferable to maintaining a separate CURRENT_SHOT Text block.

## Evidence boundary

This screenshot establishes that a local Image Generator prompt field exists in the user's current Spaces UI. It does not by itself establish how that field combines with a simultaneously connected Text source on the Prompt port.

Current official Magnific docs describe direct card prompt authoring and Text/Assistant Prompt input as supported routes, but reviewed documentation does not specify additive merge semantics when both are populated simultaneously.

## Possible interpretation — INFERENCE

A cleaner candidate topology may be to use the generator's own Prompt field as the single composition surface: insert one actual resolved `@MASTER` mention there, then write the shot-specific instructions directly below it. This would remove the need for a separate CURRENT_SHOT Text node while preserving stable-vs-variable separation.

## Experiment / decision candidate

Compare:
- A: separate CURRENT_SHOT Text -> resolved mention inside MASTER -> MASTER Text -> Prompt input;
- B: generator-local Prompt contains one resolved `@MASTER` mention + local shot text.

Do not use `MASTER via Prompt port + local shot text` as if merge behavior were known unless the exact UI behavior is verified.

## Related records

- `00_SYSTEM/DECISIONS/DEC-20260826-003.md` — proposed workflow change
- `03_RESEARCH/MAGNIFIC_SPACES_CORE_INTEGRATION_CONTRACT.md`
- `06_PATTERNS/MASTER_PLUS_SHOT.md`
