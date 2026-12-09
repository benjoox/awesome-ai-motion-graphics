# Music Box City

The Agent Demos brief asks for a 45-second three.js film about a city built on the cylinder of a music box. The towers pluck the comb and play the score. A continuous camera move starts close to the mechanism and saves the windowsill reveal for the final beat. [Original prompt](https://github.com/RezAIT00/agent-demos/blob/main/prompts/music-box-city/prompt.md) · [Project and published generation](https://github.com/RezAIT00/agent-demos/tree/main/prompts/music-box-city)

## Techniques to reuse

| Technique | How to apply it |
| --- | --- |
| Define what the viewer knows at each beat | State the premise and when the viewer should understand it. Give each timed beat something observable to establish. If the opening frame doubles as a thumbnail, review it on its own at the intended viewing size. |
| Make the world rules visible | Supply units and converted dimensions when a scene spans different scales. The brief's height limit gives the skyline a recognizable silhouette and lets only the tallest towers reach the comb. Name the parts and describe their relationships when the mechanism matters to the story. |
| Drive picture and sound from the same event | The tooth's release is the cue for vibration, light and sound. For your own scene, specify which event produces the cues and export its timestamp and object ID so a reviewer can trace them in the render. |
| Specify deliverables and how to verify them | The brief asks for a frame renderer that can seek to a time, offline audio, an encoded video, an event log and review stills. Check the encoded file's duration, frame count and loudness. Render the same time after seeking in different orders to test frame repeatability. |

## Turn visual and sound goals into review tasks

The published build reports a median pick-tick delay of 0.17 ms for the 199 notes measurable with that check, −14.0 LUFS integrated and identical pixels for eight tested times rendered in a different order and on a fresh page. The project also reports that the opening tooth looked flat, the blued steel read as plastic, the street-level passage was sparse, and nobody had listened to the soundtrack. These observations and measurements come from the project's published review. [Project review](https://github.com/RezAIT00/agent-demos/tree/main/prompts/music-box-city) · [Generation notes](https://github.com/RezAIT00/agent-demos/blob/main/prompts/music-box-city/generations/sonnet-5.6-next-new-checkpoint/NOTES.md)

- **Visible strain.** Compare the opening still with a reference for the loaded shape. Then watch the release at normal speed and check whether the viewer can see the tooth spring back.
- **Material and scale.** Compare a close-up with a steel reference for the highlight and surface finish. Show the street-level passage without the last shot and ask a reviewer what scale it suggests and which details give that impression.
- **Sound perspective.** Listen to the encoded video through the pullback and check whether the mix moves from the large mechanism to the small room while the notes remain continuous. Use loudness and event timing as separate technical checks.

Use the [director's brief](../prompts/director-brief.md) to pair a timed beat with its intended effect and the [render review template](../prompts/render-review.md) to record the frame or time range, what the reviewer observed, and the next revision.
