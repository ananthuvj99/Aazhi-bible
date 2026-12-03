---
id: L199
type: lesson
category: timing
shot: 1D-exit-v4
author: Ananthu
date: 2026-12-03
---

Symptom: 1D-exit v4 ran 5.04 s at 1280×720 (16:9) although the prompt said 15 s and 21:9: the line, the turn and the exit were squeezed into 5 s and the clip cut the moment Antony left, with no time after he was gone. He went out past tall white panelled leaves into a narrow bright strip at the right edge, which read on screen as climbing out through a window, not walking out of a door (Ananthu: "it came out like he was walking through the window"; "ending too soon"). Evidence: scenes/showreel/evidence/1D-exit-v4/contact-sheet.jpg.
Cause: (1) The platform's Duration and aspect-ratio settings were left at their defaults (third time: L176, L181); the prompt's own "15 seconds" never changes the clip length. (2) The prompt described the exit as "a narrow bright doorway, about a tenth of the frame, under a blue top frame" with "door leaves": panelled leaves plus a narrow bright gap is how a window with shutters looks, so nothing said floor-level door, threshold or the ground he walks onto. (3) Only 3.5 s was left after he went out, and nothing told the model what the empty frame does then.
Rule: before every generation, set Duration and aspect ratio on the platform yourself and check the clip length after (`ffprobe`); a take shorter than the prompt is logged as a platform error, not a prompt failure. An exit door is described from the floor up: full height from the floor to above his head, the floor running out through it, the threshold he steps over, the ground beyond (veranda floor, sand), his feet on the floor the whole way; never the words window or shutter anywhere in the prompt. An exit is not the end of a shot: give at least 4–5 s after the person is gone, and write what that time holds (him seen going away through the doorway, then the empty doorway and the people who stay).
Checklist line: Duration and aspect ratio set on the platform before generating and the clip length checked after; exit doors written from the floor up (floor through the door, threshold, ground beyond, feet on the floor), no window or shutter words; at least 4–5 s written after a character exits.
