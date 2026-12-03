---
id: L202
type: lesson
author: Ranjith
shot: s20-sh04b (v3 start frame)
category: position
date: 2026-12-03
---

# The escaper is clear of the whole trap line in a later beat

**What went wrong:** the v3 drone start frame for s20-sh04b (the motorboat flipping in the nets behind the uru) had the vallam line running up to and beside the uru, the farthest vallam level with or ahead of its stern. Ranjith: "start frame the uru should have closed the fifth vallam". By the flip the uru has already run past the end of the net line, so every vallam must be behind it.

**Second problem found while fixing it:** four image generations in a row put the float line under the front of the racing motorboat instead of clear ahead of its bow. Ranjith chose to keep the frame and start the snag at 0 s (bow already over the floats) rather than spend more tries.

**Rule:**
- In any shot after the escaper has passed an obstacle line (nets, vallams, boats), the start frame and the prompt put the whole line behind it: the farthest element sits lower in frame / nearer the camera than the escaper's stern, with open water beyond. Say it in the image prompt and in MEMORY ("the uru has already passed the whole vallam line").
- When an image model keeps placing a thin line (float line, rope) under a boat instead of ahead of it, stop after two tries and retime the action to match the frame (the boat is already crossing at 0 s) instead of burning more generations.

**Check (checklist 227):** count the escaper's position against the far end of the line in the kept take; the start frame matches; a line meant to be ahead of a bow is above the bow in frame, or the action is retimed.
