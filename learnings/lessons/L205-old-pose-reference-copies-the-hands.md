---
id: L205
type: lesson
category: characters
shot: sb063-start (start frame, Nano Banana 2.1)
author: Kumaran
date: 2026-12-03
---

Symptom: Asked for each hand on a different window bar, the model put both hands on the same bar four times running (once an edit even added a third arm). It also carried a pale watch-strap band onto the wrist in every frame, and the chain from the face photo kept coming back.
Cause: An earlier frame was attached as the camera/pose reference, and the model copied its hand pose every time. Small marks written into the character sheet (the strap band) and items in the source face photo (the chain) are copied into every image made from that sheet.
Rule: To change a pose, drop the old frame from the references and describe the pose in words, with clear spacing ("arms spread wide, hands about four bars apart, never on the same bar"); an adjacent bar is harder for the model than a wide gap. Keep character sheets clean of small marks you do not want in every shot, and remove items in the face photo (chain, wet blood) in the sheet prompt with a side check ("LEFT means his own left = the right of the image").
Checklist line: A pose change never attaches the frame with the old pose; hands on separate holds are written with a wide gap and "never on the same one"; character sheets carry no marks that should not appear in every shot.
