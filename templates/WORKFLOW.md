# Production workflow

## Before coding
- [ ] Confirm the story topic and verify the factual claims.
- [ ] Draft a 55–70 second script.
- [ ] Create an original character sheet and visual direction.
- [ ] Build a shot list with frame ranges and narration beats.
- [ ] List all external assets and their licenses.

## Remotion setup
Use a compatible Remotion app. This repository is a workflow/skill starter, not a complete app. Confirm installed Remotion and Three.js package versions before integrating code.

## Build order
1. Create the scene and camera.
2. Add environment geometry and materials.
3. Add character rigs/cards and animation.
4. Add lighting and post-processing.
5. Add narration and word timing.
6. Add sound effects and original or appropriately licensed music.
7. Render stills and review.
8. Render the complete video and run QA.

## Quality checks
- No unintended black or white frames.
- No frozen or unexpectedly repeated frames.
- No sudden character or prop pops between adjacent frames.
- Important action remains inside the safe vertical frame.
- Narration is clear and synchronized.
- Music and effects do not mask speech.
- Final video and audio have matching durations.

## Storage hygiene
Use a dedicated temporary directory on a drive with sufficient free space for Remotion bundles. Check disk usage before long render batches. Do not delete shared temporary files unless you know they are no longer in use.
