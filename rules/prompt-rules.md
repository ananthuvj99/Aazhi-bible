# Prompt rules — Techjays AI film platform

## Dialogue language
- Spoken lines in **Malayalam script only**. No English translation and no romanised copy inside a prompt — the platform speaks extra text or hallucinates.
- Stressed words in delivery notes are quoted in Malayalam script.
- Register: spoken Alappad / Kollam Latin Catholic coastal Malayalam, not literary.
- Every line: accent stated, approximate duration, speed, pitch movement, stressed word, pauses, volume.
- Speech rate check: ~5–6 syllables per second (up to 7 when angry or rushed). No line may run past a HARD CUT.

## Emotion tags (platform "How it is said" list — only these 32)
- Emotion: happy, excited, playful, sad, angry, annoyed, scared, worried, anxious, surprised, curious, thoughtful, sarcastic, tired
- Voice: whispers, hushed, quietly, softly, shouts
- Pace: slowly, rushed, drawn out, pause, long pause
- Reaction: laughs, chuckles, sighs, exhales, gasps, crying, swallows, clears throat

UPDATED (L33, one emotion per scene): one emotion tag for the whole scene, from the list above, written once before the first line. No tags on other lines or on ACTION beats; pauses are written as timing. If the mood changes mid-scene, split it into two generations. One tag per bracket: `[scared]`, never `[scared, rushed]`, and never inside a line. Screenshots: `platform-emotion-tags/`.

## Lip-sync block (external lip-sync platform) — paste verbatim into every prompt with dialogue
> Dialogue rules: whenever a character speaks, frame them in a medium close-up with their face filling at least a third of the frame height. The speaking face is turned toward the camera, no more than 30 degrees from the lens, upright and not lying sideways. Only one person speaks in the shot; everyone else keeps their mouth closed. The speaker's head stays steady during the line; head turns, gestures and camera moves happen only in pauses between lines. The mouth is always fully visible, with nothing in front of the face, and the face is lit with soft, even frontal light. Natural, clearly articulated mouth movements matching the dialogue.

Consequence: one speaker per shot, and the speaker ALONE in frame while speaking — clean singles, no over-the-shoulder during lines (L34). Speakers are always front-facing in MCU — never profile or side view; place the camera beside whatever the speaker is talking toward (a door, another person) so their eyeline falls just beside the lens. Multi-speaker beats are split into separate shots.

## Camera experiments (Ananthu, 2026-11-08 — can be rolled back)
Only when the creator chose **Use this camera move** from the `cinematographer` skill:
- **Moves during dialogue:** the camera may keep moving while someone speaks (an arc stays within 90° per phase, the speaker's face stays readable and the mouth visible). In the lip-sync block, the words "and camera moves" are dropped from "head turns, gestures and camera moves happen only in pauses between lines"; everything else stays verbatim.
- **Several cuts in one generation:** the cinematographer's plan may use more than one cut per generation, each cut with its own OPTICS/CAMERA line and timing; durations stay 8, 12 or 15 s (L71).
- Every take made under these is logged with `[camera-exp]` in its generation-results line. If takes fail because of them, log a lesson and restore the old rule (camera still while someone speaks; one set-up per generation).
When the creator chose **Ignore**, the normal rules above apply unchanged.

## Timing
- Hold 2–3 s still at the start and 2–3 s after the last line/action of every shot, for the edit (L14).
- Set the platform's duration to the prompt's total length.

## Audio
- Sound effects only, no background music (music is added in the edit). Every AUDIO block opens with: "Sound effects only — natural on-location sound, the soundtrack carries no music."

## Detail level (Ananthu) + scope (L27)
- Prompts are fully detailed but SCOPED: only what is visible. Blocks: ON SCREEN STATE (wardrobe/props/mood as they appear, no back-story), WARDROBE, PROPS (exact counts), THIS SPACE (the one room on screen, wall by wall, 'contains only'), FRAME BREAKDOWN per cut with a LOCATION line, references assigned to cuts, then the standard blocks.
- One location per generation when there is dialogue.

## Prompt length
- Keep every prompt under ~6,500 characters (L18). Approved/working prompts were 6,000–7,000; a 9,500-character prompt errored.

## House layout block — RETIRED (L27)
- Do not include. Old rule: every prompt set inside Antony's house includes the HOUSE LAYOUT block from `locations/house-exterior/house-layout-block.txt`, placed right after ACTIVE REFERENCES, so the model never invents rooms, doors or directions.

## References
- Tag a character/location only in shots where it is on screen — and also tag the location the camera stands in when its walls or door frame frame the shot (e.g. @hallclean for a view from the passage into a bedroom).
- Attach the **clean** location sheet. Never attach a `map.png` — its text labels can print on screen.
- Wardrobe and hair come from the character sheet; write "costume exactly as in the reference" unless the user has stated something specific.

## Seedance 2.5 structure
SCENE CONTEXT → ACTIVE REFERENCES → LOCATION MAP → FIRST FRAME → FORMAT MODE → OPTICS → CAMERA → ACTION → DIALOGUE RULES → PERFORMANCE → (PHYSICS) → LIGHTING → AUDIO → STYLE → POSITIVE LOCKS.
Positive phrasing, FOV from the anchor table (12/29/47/63/84°), speed in km/h, atmosphere in % / meters, left/right from camera, no director names, and no equipment names except the one camera below.

## Camera: Sony Venice 2 (Ranjith, 2026-11-04; approved by Ananthu 2026-11-06 as the team rule)
Every shot is filmed as if on a Sony Venice 2. Every prompt names it once, in STYLE, followed by the look it gives, described by its qualities (W5, W7). Paste this line, adapting only the light words to the scene:
> Shot on a Sony Venice 2 full-frame digital cinema camera: very wide dynamic range that holds the brightest light and the deepest shade in one frame; clean, low-noise shadows; soft, gradual highlight roll-off; accurate, natural colour with rich, true skin tones; gentle filmic contrast; fine, organic texture; no over-sharpening, no glossy or video look.
- Name it only in STYLE, never in CAMERA, OPTICS or ACTION, and never as an object ("the camera" never appears in a shot).
- Keep "Every frame looks like the film itself, with nothing from the making of it" in WHAT IS IN FRAME, so the camera itself is never drawn (L46).
- Still no rig words (tripod, dolly, gimbal, crane, slider, drone, microphone) and no lens or film-stock names.
- Why the old rule said no names: names can be ignored or can upset complex moves. Test the first generation with the name at 480p; if a move breaks, report it as a lesson.

## Project locks
- 1998 Alappad coast, Latin Catholic fishing family. Act 1 grade: warm golden, fine natural grain.
- No tulsi pot or Hindu household element in Antony's home. No organisation named on screen.
- Vessel is a Beypore uru (wooden dhow), never a fishing boat.
- Pre-arrest tone: casual and day-to-day.

## Continuity block (Ranjith, 2026-11-10, L118)
Every prompt has a `CONTINUITY (carried over from the previous shot, the reference image)` block right after ACTIVE REFERENCES: time, clothes/hair/props/hands of each person, relative positions, the key element, light direction, deliberate changes; all taken from the previous approved frame or the ledger.

## Continuity check before every prompt (Ranjith, 2026-11-10, L119)
Compare with the previous approved frames first and fill the shot file's Continuity check table; attach everyone who may appear (with their place in the frame), keep distances and sizes from the earlier shots (checked in a 3D camera view at real distances), and lock the head count.

## Memory block (Ranjith, 2026-11-12)
The model remembers nothing between generations, so each sequence keeps one MEMORY block in `continuity/memory/<sequence>.md`: the place, the light (sun or moon and where it is), the plates and the bow, every person's clothes, and the key props with their distances. It goes into every prompt of that sequence, word for word, right after SCENE, followed by one `NOW:` line for the shot: where each person is, what is in their hands, how each face looks. Character reference lines then stay short ("Raghavan, as in MEMORY"). Change the block only when a shot shows the change, update the file first, and every later prompt carries it.

## Team prompt format (all creators: Ranjith, Aswanth, Ananthu; Ranjith, 2026-11-13)
Every video prompt by every creator uses the block order in `templates/prompt-format.md`, built on Aswanth's recipe (W25, below): SCENE CONTEXT, MEMORY (sequences), ACTIVE REFERENCES with each person's role, THE <KEY THING>, FORMAT MODE, CAMERA AND ACTION by time with the camera's physical place, one "(most important)" block, DIALOGUE RULES (with dialogue), REAL-WORLD PHYSICS with numbers, PERFORMANCE, LIGHTING with colour temperature, AUDIO, STYLE, POSITIVE LOCKS with counts. Prompt QA checks the format before any prompt is delivered. Earlier prompts are rewritten into it when they are next revised.

## Aswanth's recipe (W25; Ranjith, 2026-11-13: use it in every prompt)
Aswanth's prompts get good first takes. Every prompt now also does these:
1. **SCENE CONTEXT** short: time, place, the emotional situation in one line, then the shot in one sentence.
2. **Each reference line says the role, place and action** of that person ("the ONLY man holding the stick, at the front rail, both hands on it").
3. **A block named after the key thing** of the shot (THE RAIL, THE GRIP, THE WHEEL, THE STICK AND BAIT): how it is built in 1998 Kerala, sizes in cm or m, material, wear, how it is held, and what is never seen.
4. **CAMERA AND ACTION** by time, in one block: the camera's physical place (metres, height, angle), what is in frame and what is not, then each person's action in that segment.
5. **One "(most important)" block** for the hardest thing (an expression, an animal, a grip): observable small movements only, never an emotion word; name the cliches to avoid.
6. **REAL-WORLD PHYSICS with numbers** (weight, speed, size) and cause and effect, ending "Nothing moves by itself; every movement has a cause." (checklist 174)
7. **PERFORMANCE**: "no two people move at the same moment", "eyes never on the lens", "real skin, five fingers".
8. **LIGHTING** with colour temperature (moonlight about 4100K, lantern about 2000K, sun 5600K) and quality; a colour reference image only when one exists ("colour reference only: match the grade, not the framing").
9. **POSITIVE LOCKS** count everything: "Exactly two men, each once"; "one rail, one wheel".
10. **Only what the camera sees**: the MEMORY block keeps place, light and the people IN FRAME; people out of view are not listed in the prompt (their places stay in the shot file and the NOW table).

## Eyelines in every prompt (Ranjith, 2026-11-13, L154; all creators)
Every prompt has an EYELINES block, right after the "(most important)" block: for each person in frame, at each moment, the exact target, where the target is in the frame (or, off screen, where it is from the camera), the head angle, the height of the gaze, and when the gaze moves and to what. "Looking out to the right" is never enough.

## Five habits from a realistic single generation (W26; Ranjith, 2026-11-13; all creators)
Every prompt also has: a CONSTRAINTS block listing our known failures for that kind of shot, plainly; a CAPTURE IMPERFECTIONS block (breath, camera drift, exposure, focus breath, pauses, by the second); the lens in mm and what is sharp in each beat; STYLE with "24fps, fine 35mm grain, gentle halation, visible skin texture and pores, no smoothing". Image QA rejects any start frame or keyframe whose faces look smoothed. See `templates/prompt-format.md`.

## Nothing fades (Ranjith, 2026-11-23; all creators)
Unless the creator asks for it, nothing in any video fades in or out: every boat, person and prop is solid and fully visible from the moment it is in frame until it leaves through a frame edge or behind something solid. Haze, mist, smoke or darkness may soften only the background and things the creator names; it never dissolves the main subject. Every prompt carries this line in CONSTRAINTS: "Nothing fades in or out: every boat, person and object stays solid and fully visible until it leaves through a frame edge; haze softens only the background, never [the main subject]."


## Body language & movement block (Aswanth, 2026-12-04, every prompt with people)
Every prompt with people on screen gets a **BODY LANGUAGE & MOVEMENT** block (after EYELINE / CAMERA AND ACTION, before ACTING & MICRO-EXPRESSION). It writes how each body moves for the situation, beat by beat:
- Posture and weight: how they sit or stand, where the weight is, how close they are and which way the chest, hips and knees point (toward the person they talk to).
- Hands and props: what each hand does (a strap, a bangle, a plate, a rail), never idle.
- Transitions: how they get up, sit down, turn or walk off (which part moves first, a hand on the seat, the clothes settling).
- The situation sets the body: ease between friends (loose shoulders, leaning in), tension (stiff neck, held breath, hands gripping), grief (dropped shoulders, slow), work (bent knees, effort).
- Listeners are never frozen: a breath, a blink, a shift of weight, a small hand movement.
- People in a conversation turn their bodies and eyes to each other, never talk straight ahead (rough-cut note: Clara and Antony under the tree talked looking forward).
