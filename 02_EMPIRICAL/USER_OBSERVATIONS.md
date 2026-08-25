# USER_OBSERVATIONS

Структурированный журнал USER_OBSERVATION.

## Template

### OBS-YYYYMMDD-NNN — Short name

- Status: captured / needs-retest / promoted / contradicted
- Surface:
- Model:
- Task:
- Inputs:
- Prompt structure:
- Observation:
- Repetition count / qualitative frequency:
- Baseline/comparison:
- Known confounders:
- User confidence:
- Possible interpretation (INFERENCE, not observation):
- Experiment candidate:
- Related records:

---

### OBS-20260825-001 — Legacy generation and shortlist flow

- Status: needs-retest
- Provenance: `legacy/project_v2/03_PROJECT_BRIEF.md`; extracted during P1, not newly reported in current rebuild chat
- Surface: Freepik Spaces
- Model: Nano Banana Pro
- Task: apparel generation / shortlist production
- Inputs: UNKNOWN from legacy brief
- Prompt structure: UNKNOWN from legacy brief
- Observation: the legacy project brief records the user's production flow as using Freepik Spaces + Nano Banana Pro, generating series often as 3 images in one run, and saving successful prompts and pipelines.
- Repetition count / qualitative frequency: legacy wording says “often” for 3-image runs; exact count UNKNOWN
- Baseline/comparison: UNKNOWN
- Known confounders: legacy record may be stale; exact Freepik surface behavior and current user practice may have changed
- User confidence: UNKNOWN because this record is extracted from legacy rather than directly reconfirmed
- Possible interpretation (INFERENCE, not observation): triptych/3-output generation may have been operationally useful for shortlist speed; this does not prove it is optimal for fidelity-critical steps
- Experiment candidate: compare single-output vs multi-output/triptych modes for fidelity-critical vs exploration tasks if the current UI supports both
- Related records: `08_MIGRATION/CLAIM_LEVEL_AUDIT.md` BRF-003, POL-010, SP-003, REF-008

### OBS-20260825-002 — Legacy post-generation fileflow

- Status: needs-retest
- Provenance: `legacy/project_v2/03_PROJECT_BRIEF.md`; extracted during P1, not newly reported in current rebuild chat
- Surface: Freepik Spaces → local post-processing → Figma
- Model: Nano Banana Pro at generation stage
- Task: production file movement and finishing
- Inputs: generated outputs from Freepik workflow
- Prompt structure: not applicable / UNKNOWN
- Observation: the legacy project brief records a fileflow of downloading outputs, splitting triptychs with a Droplet/Photoshop action, reviewing singles/splits, moving selected raw frames into a working folder, retouching in Photoshop, moving prepared images into a costume-specific folder, then using Figma for background removal, infographics and final assembly; final successful images live in Figma and its folders.
- Repetition count / qualitative frequency: described as the real production flow; exact frequency UNKNOWN
- Baseline/comparison: UNKNOWN
- Known confounders: current fileflow may have changed since the legacy brief
- User confidence: UNKNOWN because this record is extracted from legacy rather than directly reconfirmed
- Possible interpretation (INFERENCE, not observation): reusable workflow outputs should integrate with downstream selection/retouch/assembly rather than optimize only for generation quality
- Experiment candidate: none required unless current workflow differs or automation/file naming becomes a bottleneck
- Related records: `08_MIGRATION/CLAIM_LEVEL_AUDIT.md` BRF-004
