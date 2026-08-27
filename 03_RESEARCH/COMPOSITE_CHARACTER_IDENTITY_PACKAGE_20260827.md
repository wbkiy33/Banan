# COMPOSITE CHARACTER IDENTITY PACKAGE — research note

**Verified:** 2026-08-27  
**Scope:** Magnific Spaces + Nano Banana Pro / Gemini 3 Pro Image  
**Status:** evidence-backed architecture assessment; package performance remains experiment-required in exact stack

## Question
Can one CHARACTER be represented as one reusable multimodal package consisting of:
1. `CHARACTER_FACE_ANCHOR` — accepted face/head triptych;
2. `CHARACTER_BODY_ANCHOR` — accepted full-body morphology triptych;
3. `CHARACTER_IDENTITY` — compact text that binds the two artifacts as one person and defines their semantic authority;

and can that complete package be attached wherever the character is needed in downstream generation?

## Executive conclusion
**Yes as a multimodal representation architecture, with important boundaries.**

The best-supported abstraction is:

`FACE visual evidence + BODY visual evidence + IDENTITY semantic binding -> one CHARACTER conditioning package`

Nano Banana Pro is natively multimodal and jointly processes text and image inputs. Google explicitly documents multi-reference character consistency, recommends defining the semantic role of uploaded references, and recommends using multiple previous views of the same character for 360-degree consistency. This supports treating several complementary visual views plus concise semantic binding as evidence for one subject.

However, the package is **not a persistent hidden identity object or hard lock inside the model**. Each downstream generation reconstructs the person probabilistically from the supplied multimodal inputs. If the package is not supplied, the model should not be assumed to retain the person. If relevant truth is absent from all supplied views, the model must infer it.

## External facts

### Google / Nano Banana Pro
Official Google material supports:
- Gemini image generation accepts text, images, or combinations of both;
- Gemini 3 Pro Image / Nano Banana Pro supports multiple reference images and up to five character images for character consistency;
- Google recommends clearly defining the role of each uploaded image;
- Google documents a 360-character workflow in which previous images of the same character are supplied in subsequent requests to maintain consistency;
- DeepMind states that multiple reference images can be blended into complex compositions while retaining chosen character details;
- character consistency remains probabilistic and can still fail.

Sources:
- https://ai.google.dev/gemini-api/docs/image-generation
- https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/
- https://deepmind.google/models/gemini-image/pro/

### Magnific Spaces
Official Magnific documentation supports:
- Image Generator accepts one Text prompt plus multiple Image references;
- Text and Image are distinct typed data channels;
- reference-image limit is model-dependent;
- Groups can bundle related nodes and expose their outputs as a reusable self-contained workflow section;
- Group output ports are typed and can be connected downstream without wiring each child directly.

Sources:
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/nodes-and-connections
- https://www.magnific.com/ai/docs/text-nodes
- https://www.magnific.com/ai/docs/utility-nodes

## Mechanistic interpretation
The three components have different jobs:

### `CHARACTER_FACE_ANCHOR`
High-information visual evidence for:
- face/head geometry;
- skin identity;
- hair/hairline;
- identity microfeatures across front / 3/4 / profile.

### `CHARACTER_BODY_ANCHOR`
High-information visual evidence for:
- body morphology;
- relative proportions;
- physical build and silhouette across front / 3/4 / side.

### `CHARACTER_IDENTITY`
Low-bandwidth semantic binding/disambiguation. It should state only what pixels do not establish safely by themselves:
- both visual artifacts depict the same exact person;
- FACE owns face/head/skin/hair truth;
- BODY owns morphology/proportions/build truth;
- technical triptych layout, white background, neutral pose and preparation clothing are packaging rather than downstream scene truth;
- conflict policy when the two artifacts disagree.

The text does **not** need to serialize facial or body details already visible in the accepted artifacts unless a measured downstream failure justifies a corrective clause.

## What “one character” means technically
Supported meaning:
- all three channels can be present in the same model inference;
- text can semantically bind complementary visual evidence to one subject;
- the model can synthesize a new depiction conditioned on their joint information.

Unsupported stronger meanings:
- the model creates a permanent latent identity record after seeing the package once;
- the references become a hard immutable identity lock;
- unseen character geometry is known exactly;
- all later tasks can omit the package and rely on memory;
- Spaces Group itself performs semantic fusion before the generator.

## Downstream scalability

### Strongly covered
The current FACE + BODY pair should be well suited to:
- front / 3/4 / side fashion photographs;
- headshots and medium shots;
- full-body re-dressing;
- changed poses and actions where existing views expose sufficient identity/body truth;
- changed environment, lighting, camera and composition;
- repeated serial fashion synthesis when the same package is supplied each time.

### Underconstrained
The current artifacts have no authoritative rear view. Therefore exact rear truth is not fully represented for:
- back-of-head hairline/shape;
- posterior shoulder/back/pelvis morphology;
- rear skin marks or other unseen identity details.

For rear-dominant shots, Nano Banana Pro can infer plausible content, but that inference is not source-supported truth. If exact rear fidelity becomes material, add rear evidence or extend the canonical artifacts rather than pretending the current package already contains it.

### Harder transformations
For extreme perspective, difficult dynamic poses, heavy self-occlusion or unusual body configurations, a task-specific pose/camera reference may still be useful. That does not weaken the CHARACTER package: CHARACTER defines **who the person is**, while task-specific controls define **what that person is doing and how they are photographed**.

### Multiple characters
If several character packages are present in one generation, semantic binding must become more explicit to prevent cross-assignment of face/body evidence between people. Nano Banana Pro supports multiple characters, but the ambiguity problem grows with overlapping references.

### Exact apparel work
When PRODUCT is also supplied, CHARACTER preparation clothing must remain non-authoritative. PRODUCT owns garment/SKU truth; CHARACTER owns person identity/body truth. The compact `CHARACTER_IDENTITY` text is valuable specifically because it can declare that boundary once without repeatedly describing the person.

## Spaces implementation assessment
### Most defensible data path
For fidelity-critical downstream generation:
- supply `CHARACTER_FACE_ANCHOR` as a real Image Reference;
- supply `CHARACTER_BODY_ANCHOR` as a real Image Reference;
- supply `CHARACTER_IDENTITY` through the Text prompt/context;
- add the current task-specific prompt around/after that context.

Do **not** assume that mentioning an image only inside a Text node is mechanically equivalent to sending that image through the Image Generator Reference input. Exact nested image-mention serialization remains undocumented for Spaces.

### Reusable module option
A Magnific **Group** is an officially supported way to package the three CHARACTER nodes as one reusable canvas module. This is organizational/dataflow encapsulation, not model-side latent fusion.

Current official docs state that Groups expose typed output ports based on their contents and can connect those outputs downstream without connecting each child individually. The exact current-account behavior for two same-type Image outputs should be verified directly in the UI before treating one specific wiring topology as canonical.

## Assessment of the hypothesis

### Supported
`two complementary accepted visual artifacts + one concise semantic identity block` is a technically coherent and evidence-supported way to represent one character to Nano Banana Pro.

### Inference
This package should be more robust than either artifact alone because it separates two visual information scales—face microidentity and body morphology—while the text resolves their relationship and authority.

### Not yet proven
It is not yet established by controlled exact-stack evidence that this 2-image + text package is superior to:
- one sufficiently strong composite character artifact;
- two images without the identity text;
- more individual character views;
- another view distribution.

## Recommended validation
Before promoting the package to an `OPERATIONAL_RULE`, compare under identical downstream tasks:

`FACE only`  
vs `BODY only`  
vs `FACE + BODY`  
vs `FACE + BODY + CHARACTER_IDENTITY`.

Use representative task classes rather than one easy image: close portrait, ordinary full-body fashion shot, side view, rear-dominant shot, dynamic pose, difficult camera angle, and a high-fidelity PRODUCT dressing task.

QC separately:
- face identity;
- hair identity;
- body morphology;
- accidental preparation-clothing transfer;
- task/pose/camera compliance;
- interaction with PRODUCT fidelity.

## Current best architectural position
Treat CHARACTER as **one semantic authority with a multimodal physical realization**, not as three independent authorities:

`CHARACTER = { FACE visual evidence, BODY visual evidence, IDENTITY semantic binding }`

This is the cleanest current model for future complex work. The package can be attached wherever CHARACTER truth is needed, while per-shot task controls remain separate. Exact performance and wiring topology remain subject to exact-stack validation.