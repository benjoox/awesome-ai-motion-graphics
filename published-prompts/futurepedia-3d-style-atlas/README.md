# Futurepedia 3D Style Atlas

Futurepedia's atlas pairs short sample clips with Claude prompts that include three.js scene source, a rendering kit, and a synthesized sound kit. The publisher describes 37 three.js styles and offers the full atlas after free signup. [Futurepedia's resource page](https://www.futurepedia.io/resources/3d-style-atlas)

These notes summarize eight examples. The public preview lists Circuit City as style 14. The full prompts and renders remain unverified here. [Original atlas viewer](https://www.futurepedia.io/resources/3d-style-atlas/view)

| Style | What carries the explanation | Good fit |
| --- | --- | --- |
| [Circuit City](circuit-city.md) | A warm signal moving between physical landmarks | Routing and sequential handoffs |
| [White Model](white-model.md) | One accent color illuminating a path through a white model | Infrastructure and flows through a place |
| [Node Network](node-network.md) | Visible connections and activity moving between nodes | Branching, merging, and dependencies |
| [Dithered](dithered.md) | A limited-palette treatment applied to a 3D image | A simple subject that reads through silhouette and value |
| [Floating Screens](floating-screens.md) | Interface panels arranged in depth | Multi-screen workflows and handoffs |
| [Device Hero](device-hero.md) | One device anchors the interaction | A feature that happens in one device or app |
| [Studio Product](studio-product.md) | Moving reflections, macro framing, and a counter | A physical product and one supported claim |
| [Split-Flap Board](split-flap-board.md) | Mechanical letters and numbers resolving into rows | Compact comparisons and ranked or ordered facts |

## Shared production workflow

1. Define what the audience should learn. Choose the objects, actions, and exact wording that communicate it in three or four beats.
2. Render one key still per beat from the same scene code. The example briefs call for about 16 stage samples per still and notes on timing, copy, camera, action, sound, and assumptions. Review the stills before building the full motion.
3. Put the visual events and sound cues on a shared schedule. Keep scene updates deterministic so an individual frame can be rendered or revisited independently.
4. Play at a reduced sample count and render final frames at the style's full count. Inspect framing, type at phone size, and the final hold before export. The example workflow describes capturing 30 fps frames and muxing the offline audio render.

## What changes between styles

Circuit City and White Model both trace a route. Circuit City makes each stop feel active through moving amber light and changing camera height. White Model uses a mostly stationary set and an expanding view to make the whole route readable. Node Network suits a route that branches or merges and needs those relationships to stay visible.

Floating Screens gives distinct interface states or views their own space. Device Hero keeps a single piece of hardware in focus. Studio Product can make a surface or a verified product claim tangible through light without relying on interface actions.

Dithered defines how a 3D scene is presented, so choose the underlying story and block-out before adjusting the filter. Split-Flap Board gives text and numbers a physical mechanism, so the important beat is the moment the characters settle and can be read.
