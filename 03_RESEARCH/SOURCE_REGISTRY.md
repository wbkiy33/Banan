# SOURCE_REGISTRY

**Status:** active; foundational current-surface sources populated 2026-08-26

## Source classes

- `OM` — Official Magnific current source
- `OF` — Official Freepik historical/pre-rebrand source
- `OG` — Official Google/Gemini
- `PR` — Peer-reviewed research
- `PS` — Professional secondary source
- `CM` — Community/anecdotal
- `LS` — Legacy project source

## Authority note

For current Magnific Spaces behavior, prefer current official Magnific sources plus exact user-account UI evidence. Do not transfer standalone Magnific Image Generator or API limits to Spaces without exact-surface evidence.

---

## Current records

### OM-20260826-001 — Freepik is now Magnific
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/freepik-is-now-magnific
- Verified: 2026-08-26
- Surface/scope: platform identity/rebrand
- Supports: Freepik is now Magnific; same company/team/account/platform; existing projects/history preserved; current domain is magnific.com.
- Limitation: does not imply that old Freepik-era UI facts remain current.
- Freshness: re-check only if branding/platform structure changes materially.

### OM-20260826-002 — Text nodes in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/text-nodes
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces / Text node
- Supports: Text is a source node with no input ports and one Text output; rich formatting; dynamic `@mentions` can reference another node's output by node name and update when source changes; Text can feed compatible downstream generators.
- Limitation: does not document node-name uniqueness, binding implementation, rename/delete/copy semantics, Page/Space mention scope, or downstream rich-text serialization.
- Freshness: high; UI/workflow semantics may change.

### OM-20260826-003 — Nodes & connections in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/nodes-and-connections
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces dataflow
- Supports: typed ports/dataflow; default one connection per input; some inputs such as reference images accept multiple connections; unlimited output fan-out; Image Generator accepts Text prompt + optional reference image(s); execution dependency logic.
- Limitation: generic node behavior; exact model-specific controls/limits remain separate.
- Freshness: high.

### OM-20260826-004 — Image nodes in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/image-nodes
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces / Image Generator and image nodes
- Supports: prompt can be typed on generator card or supplied from Text/Assistant; Prompt supports `@mentions`; dedicated multi-image `Reference` input; generic model-dependent controls; generic 1–10 generations.
- Limitation: not all listed controls apply to Nano Banana Pro; reference maximum varies by model.
- Freshness: high.

### OM-20260826-005 — Image models & modes in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/image-models-and-modes
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces model selector
- Supports: model list is dynamic; feature tags identify capabilities; `Reference Images` tag shows maximum references accepted by selected model; resolution/support shown in selector/tooltips.
- Limitation: page does not provide a stable Nano Banana Pro Spaces max-ref number; exact current account tooltip must be captured.
- Freshness: very high.

### OM-20260826-006 — Collaboration & sharing / Pages in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/collaboration-and-sharing
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces Pages
- Supports: Pages are separate canvases/workspaces; nodes on different Pages cannot be connected by normal port connections; nodes can be moved between Pages.
- Limitation: does not state whether dynamic `@mention` lookup can cross Pages.
- Freshness: high.

### OM-20260826-007 — Media nodes in Spaces
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/media-nodes
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces media/reference intake
- Supports: Upload, Assets and Stock bring content into a Space; Upload is a one-time action; selected media lands as Creation nodes; image Creation output can feed Image Generator Reference input; Assets spans the user's Magnific media library.
- Limitation: global asset-library availability is not evidence of cross-Space node-binding scope.
- Freshness: high.

### OM-20260826-008 — Spaces getting started / duplication
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/getting-started-with-spaces
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces workflow management
- Supports: Spaces auto-save; whole Spaces can be duplicated; standard Text→Image Generator wiring; current canvas concepts.
- Limitation: does not document how dynamic node mentions relink on duplication.
- Freshness: high.

### OM-20260826-009 — Spaces keyboard shortcuts / node duplicate-copy-paste
- Authority: official Magnific documentation
- URL: https://www.magnific.com/ai/docs/keyboard-shortcuts
- Verified: 2026-08-26
- Surface/scope: Magnific Spaces node manipulation
- Supports: node Duplicate, Copy and Paste actions exist.
- Limitation: does not document binding/relink semantics for duplicated nodes.
- Freshness: high.

### OM-20260826-010 — Public Magnific Nano Banana Pro capability page
- Authority: official Magnific product surface
- URLs: https://www.magnific.com/ai ; https://www.magnific.com/ai/image-generator
- Verified: 2026-08-26
- Surface/scope: public Magnific platform / standalone Image Generator presentation, not exact Spaces node contract
- Supports: current public description of Nano Banana Pro includes generation/editing, up to 4K and combining up to 14 reference images in a request.
- Limitation: `14` must not be assumed to be the current Magnific Spaces reference maximum.
- Freshness: high.

### OM-20260826-011 — Magnific API Nano Banana Pro
- Authority: official Magnific API documentation
- URL: https://docs.magnific.com/api-reference/text-to-image/post-nano-banana-pro
- Verified: 2026-08-26
- Surface/scope: API, not Spaces
- Supports: API `reference_images` array maximum 3; PNG/JPEG/WebP; 1K/2K/4K options.
- Limitation: API implementation is a separate surface and does not set the Spaces UI cap.
- Freshness: high.

### OM-20260826-012 — Nano Banana Pro use cases / reference recommendation
- Authority: official Magnific blog/vendor guidance
- URL: https://www.magnific.com/blog/nano-banana-pro-use-cases/
- Published: 2025-12-17; updated 2026-04-22
- Verified: 2026-08-26
- Surface/scope: Magnific AI Image Generator use-case guidance, not exact Spaces technical cap
- Supports: vendor recommendation to use no more than 3 image references for best results; examples use textual image mentions such as `@img1` in that surface.
- Limitation: recommendation ≠ hard limit; standalone Generator mention/reference syntax must not be assumed identical to Spaces node semantics.
- Freshness: medium/high; refresh when model guidance changes.

---

## Required next current-surface evidence

### Magnific Spaces exact account capture
- Nano Banana Pro model-selector tooltip/feature tags;
- exact max Reference Images tag;
- actual exposed resolutions/settings;
- Image Generator ports in current account;
- dynamic `@mention` namespace/binding tests.

### Official Google — later P3
- current Nano Banana Pro / Gemini image model docs;
- multi-image input/reference behavior;
- editing/generation guidance;
- identity/subject preservation guidance;
- resolution and documented input constraints.

### Research — later P3/P5
- reference-conditioned generation;
- subject identity preservation;
- image editing drift / repeated resynthesis;
- instruction framing / target-state description;
- apparel/product visual fidelity.
