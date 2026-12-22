---
name: scico-animated-studio
description: Plan and produce original vertical animated story shorts using a Three.js scene inside Remotion, with timed narration, procedural audio, camera choreography, and render QA.
---

# SciCo Animated Studio

Use this workflow when creating an original 55–70 second vertical animated story with 2D characters in a stylized 3D world.

## Non-negotiable originality
- Write a new story based on independently checked facts.
- Design original characters, dialogue, narration, props, locations, and shot sequences.
- Do not copy another creator's scripts, characters, shots, audio, or private reference assets.
- Use only assets you created, licensed, or have permission to use.
- Do not imply endorsement or affiliation with another creator.

## Production rules
- Format: vertical 1080 × 1920, 30 fps; choose final output resolution based on the project.
- Keep visual storytelling clear; avoid unnecessary on-screen labels or captions unless requested.
- Narration must be understandable and timed to the visuals.
- Every important visual reaction should land close to the corresponding narration beat.
- Save checkpoints after major steps.
- Lock picture timing before final sound design. If timing changes, rebuild the audio timeline.

## Pipeline
1. Topic and research: choose a surprising, visual story with a clear cause-and-effect chain. Verify factual claims using reliable sources. Save source URLs and notes at the top of SCRIPT.md.
2. Script: target approximately 55–70 seconds. Start with a clear hook, establish place and stakes, escalate through distinct beats, explain the mechanism in plain language, and finish with a memorable payoff.
3. Voice and timing: record or generate original narration. Create word-level timing data such as words.json and manually review names, pauses, and important visual beats.
4. Shot plan: define each shot's frame range, location, lighting, camera position, camera target, and action. Use continuous camera moves where they improve clarity. Keep the shot list in story.ts or an equivalent project file.
5. World and materials: build the environment from original or properly licensed assets. Establish a readable palette and consistent lighting direction. Keep silhouettes and props legible at phone-screen size. Use depth of field selectively.
6. Characters: maintain consistent proportions, palette, facial language, and movement. Ensure characters receive scene lighting and cast appropriate shadows.
7. Post-processing: keep outline, lens, bloom, and grading passes in a deliberate order. Scale pixel-based effect values with output resolution. Avoid effects that reduce readability or create excessive render cost.
8. Sound: build a cue sheet tied to story beats. Use original or licensed narration, music, and effects. Balance speech above music and effects. Export a final mix at the same duration as the picture.
9. Review and QA: render representative stills from every major scene. Review composition, character consistency, lighting, colour, depth, and motion. Check the full render for black frames, white flashes, frozen spans, visual pops, audio clipping, and duration mismatch. Fix issues and repeat.
10. Delivery: export the final video and audio. Keep source files, asset credits, factual sources, and QA notes with the project. Confirm that all third-party assets are licensed for the intended use.

## Suggested project structure

    my-short/
    ├── SCRIPT.md
    ├── story.ts
    ├── voice/ (voice.wav, words.json)
    ├── audio/ (cues.md, mix.wav)
    ├── src/videos/my-short/
    └── out/ (stills/, final.mp4)

## Final checklist
- [ ] Story facts have source notes.
- [ ] Script, characters, shots, voice, and assets are original or properly licensed.
- [ ] Word timings match the narration.
- [ ] Every shot communicates one clear idea.
- [ ] Audio is balanced and synchronized.
- [ ] Full render passes visual and audio QA.
- [ ] Asset credits and source notes are retained.
