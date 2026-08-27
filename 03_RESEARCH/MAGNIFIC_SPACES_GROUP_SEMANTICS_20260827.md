# Magnific Spaces Group semantics — exact-surface note

**Verified:** 2026-08-27
**Scope:** current Magnific Spaces Group behavior as documented publicly.

## EXTERNAL_FACT
Official Magnific Spaces documentation states:
- Group is a container for related nodes; dragging nodes into it makes them children and moving the Group moves the children.
- Group is not only cosmetic: it exposes dynamic output ports based on the data types produced by its contents.
- Group output ports can be connected to downstream nodes; the docs state there is no need to connect each child individually.
- When multiple internal node types exist, boundary ports are ordered Image, Video, Text, Audio.
- Normal Spaces connections remain typed dataflow: Image, Text, Video and Audio are distinct data types; a connection carries data from an output port to a compatible input port.

Sources:
- https://www.magnific.com/ai/docs/utility-nodes
- https://www.magnific.com/ai/docs/nodes-and-connections
- https://www.magnific.com/ai/docs/image-nodes
- https://www.magnific.com/ai/docs/text-nodes

## Critical interpretation
A Group should be understood as an organizational/dataflow wrapper, not as a model-side semantic fusion operation. Placing independent nodes in the same Group does not itself create connections between those nodes and does not make Nano Banana Pro pre-understand them as one latent object.

Internal child nodes may legitimately remain unconnected when they are independent source artifacts intended to be consumed together later. The Group boundary provides typed external access to content produced inside the Group.

## UNKNOWN / experiment-required
The public docs do not specify the exact value semantics of one Group Image boundary port when the Group contains multiple independent Image-producing children. In particular, they do not explicitly state whether a single Group Image connection to an Image Generator `Reference` input delivers all internal images as a multi-image reference set, selects one image, or uses another aggregation rule.

Therefore, for fidelity-critical CHARACTER use, do not assume that the visible single Group Image port automatically transmits both `CHARACTER_FACE_ANCHOR` and `CHARACTER_BODY_ANCHOR` to Nano Banana Pro until the exact current Spaces UI is tested.

### Safe production behavior before validation
- Keep the Group for organization/module packaging.
- Ensure both authoritative CHARACTER images reach the downstream Image Generator `Reference` input through a path known to deliver both images. Direct child-to-Reference connections are the conservative baseline.
- Feed CHARACTER identity/authority text through the Text/Prompt path.
- Test the Group Image output separately: connect only the Group Image port to a generator and inspect the resulting reference chips/count/current UI and matched output behavior.

## Architectural consequence
`CHARACTER = FACE image + BODY image + IDENTITY text` remains a semantic package. Group can represent that package on the canvas, but Group membership alone is not semantic binding; the downstream generator receives typed inputs and performs the multimodal synthesis.
