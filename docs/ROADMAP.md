# ECHOES OF ZERO — Development Roadmap

This roadmap records the agreed development sequence. The guiding principle is that the Echo must grow into the game's signature puzzle system—not remain only a replay button.

## Release status

- **v0.2.0 — Core playable prototype:** implemented.
- **v0.3.0 — Core mechanic and experience upgrade:** planned; work should begin after a real-browser QA pass of v0.2.0.

## v0.3.0 development order

### 1. Test the current release first
- Run the game in a real desktop browser and at mobile viewport sizes.
- Test keyboard and touch movement, recording, deployment, Echo playback, gate activation, reset, sector progression, save persistence, sound toggle and story log.
- Record browser/device details and reproducible bugs.
- Fix all confirmed v0.2.0 bugs before expanding scope.

### 2. Strengthen the Echo mechanic
- Make Echo state and playback feedback easier to understand.
- Improve timing consistency and visual communication.
- Explore puzzle interactions where the Echo's position, timing, or repeated actions matter.
- Preserve the rule that the player can act independently while an Echo is active.

### 3. Add more interesting environmental puzzles
Candidate mechanics, subject to design and testing:
- Multiple recording or Echo sequences where they create meaningful puzzle choices.
- Pressure plates and synchronized switches.
- Timed doors or mechanisms with readable timing cues.
- Doors requiring more than one activation.
- Moving or shifting platforms, if they remain fair and understandable.
- Optional routes and hidden story fragments.

### 4. Improve movement and animation
- Refine movement responsiveness and transition feedback.
- Add clearer animation states for recording, rewind, replay, plate activation and gate opening.
- Keep motion readable and performant on lower-powered devices.

### 5. Improve storytelling and atmosphere
- Add cinematic transitions only where they support the story.
- Improve environmental effects, lighting and sound cues without obscuring puzzle information.
- Expand narrative fragments so each sector adds something meaningful.

### 6. Add progression rewards
- Design achievements around exploration, puzzle mastery and creative solutions.
- Add optional replay goals or challenge conditions.
- Keep rewards separate from required completion so the main game remains accessible.

### 7. Run a second full QA pass
- Retest all sectors from a clean save.
- Verify persistence and reset behavior.
- Test desktop keyboard and mobile touch controls.
- Check responsive layout, audio behavior, browser console and performance.
- Document known limitations honestly.

## Definition of done for v0.3.0

- Every sector has a valid, understandable solution.
- Echo playback and interactions behave consistently.
- The player receives clear feedback for recording, deployment, synchronization and failure states.
- Progression and save behavior work reliably.
- The final completion sequence remains reachable.
- New optional rewards and story content do not block the main route.
- Desktop and mobile testing is documented.
- No known critical gameplay bugs remain.

## QA honesty

Static checks and route-logic checks are useful, but they are not substitutes for playing the game in a real browser. Do not label a release browser-tested until the corresponding manual or automated browser tests have actually been completed.
