---
id: L204
type: lesson
category: position
shot: sb063-start (start frame, Nano Banana 2.1)
author: Kumaran
date: 2026-12-03
---

Symptom: In the SB063 start frame Antony held the window bars with both arms but his whole body and face turned back into the room, toward the camera; he was not looking at the sea. A head-only edit turned the face but left the chest square to the camera.
Cause: The prompt asked for "three-quarter from the front, his LEFT side toward the camera" while his hands were on a window beside him. "From the front" told the model to show his chest to the camera, so it twisted the body away from what he was holding. Image edits turn a head easily but do not rotate a whole body.
Rule: When a character acts on something (a window, a door, a person), write first what he faces: "his chest, hips, shoulders and face all turned to the window", then where the camera sees him from ("a three-quarter profile from his left side, the window on the left of frame"). Never write "from the front" or "toward the camera" for a body that faces an object beside it. If the body faces the wrong way, regenerate; do not try to fix body direction with an edit.
Checklist line: The body direction is written before the camera side: chest, hips, shoulders and face all point at what the character acts on; no "from the front" for a body facing an object beside it; a wrong body direction is regenerated, not edited.
