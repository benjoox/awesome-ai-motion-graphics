# Production workflows

A code-rendered film needs a clear brief, assets, a deterministic renderer, coordinated sound, and review of the output. Use these workflows alongside the [original prompt library](../prompts/README.md).

## From reference to delivery

1. Define audience, message, duration, formats, assets, and sound. Use [storytelling for motion graphics](storytelling.md) to connect the takeaway, visual beats, and payoff.
2. Use [reference analysis](../prompts/reference-analysis.md) to describe visual grammar. Borrow principles rather than content.
3. Write a [director's brief](../prompts/director-brief.md) with timed shots, exact copy, continuity, and deliverables.
4. Derive frames from time and explicit inputs. Seed procedural texture; avoid wall-clock timers and prior-frame state.
5. Establish the audio timeline. Measure supplied music or document a synthesized score's timing. Beat detection alone does not establish the first bar's downbeat.
6. Render stills and an animatic. Use [render review](../prompts/render-review.md) on frames, transitions, playback, and sound.
7. [Recompose formats](../prompts/multi-format-delivery.md) from one timed sequence.
8. Deliver source, asset provenance, render instructions, video, and limitations.

Consecutive frames and playback are necessary for motion review. A contact sheet can reveal layout problems but cannot prove smooth motion or sound alignment. Self-review is feedback, not independent approval.

## Editing recorded footage

For camera footage, use [Recorded footage to a short-form edit](recorded-footage.md) and its [prompt template](../prompts/short-form-edit.md). The workflow covers take selection, word-timed cuts, reframing, graphics, captions, and review of the speaker's delivery.

## Driving graphics with captured motion

For a six-second title reveal, record one performer sweeping an arm across the frame. Use a fixed camera and keep the hand visible. Plan a ribbon that follows the wrist during the first three seconds, then hold the title for the remaining three seconds.

1. Reconstruct the take in RGB MoCap, compare the wrist track with the source footage, and export the animated skeleton as FBX or a Blender project if the selected model supports it. [RGB MoCap export guide](https://github.com/toyxyz/toyxyz_RGBMocap/blob/main/docs/USER_GUIDE.md#fbx-and-blender)
2. In Blender, sample the animated wrist at each frame and project it through the composition camera. Save normalized screen coordinates and the frame rate as JSON. Match Blender's camera aspect ratio and frame rate to the composition, and flip the vertical coordinate for the top-left origin. [Blender camera projection API](https://docs.blender.org/api/4.5/bpy_extras.object_utils.html#bpy_extras.object_utils.world_to_camera_view)
3. In Remotion, line up the first sample with frame zero and read a short window of wrist positions for each frame and draw the ribbon. Time the title to the end of the sweep in the selected take. Review the rendered clip for tracking jumps and title reading time, then save the JSON, render source, and final video. [Remotion frame API](https://www.remotion.dev/docs/use-current-frame)

The main setup targets Windows with a compatible NVIDIA GPU. The experimental Apple Silicon branch documents a GVHMR-to-Blender export test. Check the selected model and body asset terms before using them in a commercial project. [macOS setup and test results](https://github.com/toyxyz/toyxyz_RGBMocap/blob/macos_support/docs/MACOS.md) · [Third-party terms](https://github.com/toyxyz/toyxyz_RGBMocap/blob/main/THIRD_PARTY_NOTICES.md)

## Further reading

- [Movez's motion design studio course](https://x.com/0xMovez/status/2104216919033192746) — References, direction, rendering, springs, sound, critique, and reusable instructions.
- [twoclipping's UI specification](https://x.com/twoclipping/status/2103273003555402193) — Timed states, interactions, springs, rendering, and a continuous loop.
- [Pradeep Kapoor's production template](https://x.com/pradeepXkapoor/status/2103177003885273599) — Character-film direction and staged production.
- [Six production examples](../showcase/README.md) — Specifications, product data, narrative, sound, and iteration.

## Renderer choice and verification

Use an existing renderer when it fits the brief. Canvas or SVG can suit focused studies; Remotion and HyperFrames offer structured authoring and rendering. Neither guarantees art direction or reusable components.

When exploring a scene, render a short range, compare distinct visual and sound treatments, and keep notes on what works and what does not. Try changing the audio timing as well as the image, then review them together in playback. [Ashton Chew's fframes example](https://x.com/iamashtonchew/status/2108713173461160133) illustrates this iteration loop; his speed figures are specific to that production, so measure candidate renderers on your own scene.

A seek function does not prove determinism. Verify the same frame requested in a different order. For loops, compare near-end and start positions, velocities, content, and audio; wrapping time does not establish continuity.

## Packaging a reusable workflow

Separate stable production instructions from changing inputs. Record supported formats, assets, render commands, and review steps. Try a fresh subject before calling it reusable. Keep credentials outside instructions and authorize a budget before using paid providers.
