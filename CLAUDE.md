# AAZHI production bible — how every session works

This repo is the shared memory for AAZHI (ആഴി), a Techjays Originals AI-made Malayalam film set on the Alappad coast in a Latin Catholic fishing community (1998–2026). Three creators work from it, all directly on `main`: there is no approval step — every creator's Claude pulls the latest `main` before writing and pushes to `main` after every piece of feedback (see `rules/workflow.md`). A creator may instead keep their own branch in **own-branch mode** (below): the branch and `main` sync both ways automatically, so `main` still holds everyone's work. The video model remembers nothing between generations, so everything that must stay the same lives here.

## Start of every session

A hook in `.claude/settings.json` runs automatically when the session opens: it fetches and updates `main` and prints the latest activity. If that output isn't in the session, run `git fetch --all --prune`, `bash tools/pending.sh` and `bash tools/activity.sh` yourself.

1. Find out who you are working with: their name is `git config user.name`. If it isn't set, ask for their name and set it with `git config user.name "<Name>"`. Every asset and learning from this session is credited to that person.
2. Stay on `main` and run `git pull --rebase`. In own-branch mode (`git config aazhi.ownbranch` is `true`), stay on your own branch instead and merge `origin/main` into it (the personal hook does this).
3. Read `INDEX.md`: every character look, location, plate, prop and scale sheet, with ID, folder, creator and status.
4. Read `learnings/INDEX.md`, `rules/prompt-rules.md` and `rules/pre-delivery-checklist.md`.
5. For the scene being worked on, read its panels in `storyboard/aazhi-storyboard.md`, its ledger in `continuity/` and the approved frames of the previous shot in `scenes/<scene>/<shot>/approved/`.
6. Tell the creator what changed since their last session, from the hook's output.

## The loop for every shot

**Before every breakdown and every prompt**, run `git pull --rebase` on `main` (in own-branch mode: `git fetch` and merge `origin/main` into your branch) so you have everyone's latest assets, lessons and skills, and apply them.

1. **Brief.** The creator describes the scene and attaches references. Update the creator's line in `team/now.md` (`- Name: shot — what you are doing`) and push it, so the Memory Hub shows what everyone is on.
2. **Breakdown.** Run the `aazhi-scene-breakdown` skill: shot by shot, every reference to call, what is missing, the lessons that apply, and questions. Reuse any asset in `INDEX.md`, whoever made it. It includes the **story check**: tell the creator every open gap in `storyboard/story-gaps.md` for this scene (who must be present or see something because a later panel depends on it, setups with no payoff), and log any new one there.
2b. **Camera suggestion.** Run the `cinematographer` skill on the scene: suggest the camera move that fits it (the move, why, start → path → end, speed and timing, AI risk) and ask the creator with two buttons, **Use this camera move** or **Ignore**. Use → its plan fills OPTICS and CAMERA and the loop carries on; Ignore → the loop carries on without it. Note the choice in the shot file.
3. **Assets.** Make missing plates or start frames through the Higgsfield MCP, named by the rules below. Run `aazhi-image-qa` on every new, cropped or mirrored image and show its continuity score with the image; save it only after the creator approves (folder, card with `continuity_score`, `INDEX.md` row, report in `scenes/showreel/image-qa/`). Tell the creator to upload each new image to the platform under exactly its ID.
4. **Base prompt.** Write it from the breakdown, the cards and the rules, following the `seedance-2-5-prompt-writer` skill. **Reference sweep first:** list every registered image that matches anything in the shot or its continuity — the vessel (`@uru`), its deck and sea plates, the location's other plates, every character and their props (`@antonybag`), crew sheets, kept or approved frames of the shots before — and attach each one that is in frame (with its mode). Say in one line why any matching image is left out (L51 duplicate, L50 close-up, L61 other angle). Nothing that already exists is left for the model to invent.
5. **Checks.** Run `aazhi-continuity-director`, then `aazhi-prompt-qa`. Fix small issues yourself for at most two rounds; ask about anything bigger (see Approval).
6. **Deliver.** A **storyboard comes with every scene prompt**: one sheet, one panel per shot, each panel showing the shot's plate or start image with its beats, timing and the IDs to attach (`python tools/storyboard.py <scene.json>`, saved in `scenes/showreel/storyboards/`, shown to the creator, never attached to a generation), plus a **3D blocking view** in grey-box (Blender-like) style showing where every person, key prop and camera stands (`python tools/blocking3d.py <scene>-blocking.json`, added to the sheet as a panel). Then one copyable code block per shot with the final prompt, then: the IDs to attach (each with shot and mode), the **platform voice** for each speaker (from `voices/VOICES.md`), the settings (**Duration** first, aspect ratio, dialogue language Malayalam) and the QA score.
7. **Feedback.** Bad take: log a lesson. Good take: log a win. Save the approved first and last frames in `scenes/<scene>/<shot>/approved/`. Log every take as one line under `## Generation results` in the shot file, starting with its version and a result tag: `- v3 [approved] …`, `- v3 [partial] …` or `- v3 [failed] …` (the Memory Hub counts these).
8. **Next shot.** Ask for the last frame of the approved take. Without one, propose positions from the room's `topview.png` and `cameras.md`, and offer a start frame.

## Adding a character, location, prop or plate

Whenever a creator gives you a new character sheet, or you make any new asset:

1. Check `INDEX.md` first. If it already exists, use it and say who made it. Never make a second version; a new costume or state is a new look with its own ID.
2. Make its folder: `characters/<id>/` (one folder per look), `locations/<name>/`, `props/<id>/`, or `locations/<name>/plates/` for plates.
3. Save the image: `sheet.png` for a character, `clean.png` for a location, `<camera>-plate.png` for a plate, `prop.png` for a prop.
4. Write `card.md` from `templates/` with `created_by` set to the creator in this session (never to whoever made the template), `created` (date) and `status: approved` once the creator approves the image.
5. Add its row to `INDEX.md` in the same commit. A folder without an index row, or a row without a folder, is incomplete.
6. Commit and push to `main` straight away (pull --rebase first).

## Learnings from every creator

- **Bad take** → a file in `learnings/lessons/` from `templates/learning.md` (type `lesson`), a row in `learnings/INDEX.md`, and a line in `rules/pre-delivery-checklist.md`.
- **Good take** → a file in `learnings/wins/` (type `win`) that records the recipe, and a row in `learnings/INDEX.md`.
- Always fill author with the creator who reported the take in this session (from `git config user.name`), plus shot, category and date. The same name goes in the `learnings/INDEX.md` row. After a fresh pull, name new files with the next free number (e.g. `L062-<slug>.md`) and push straight away; if someone took that number first, renumber to the next free one.
- Apply every new lesson to all later prompts with the same situation, not only the shot that failed.
- Categories: position, elements, characters, sizes, angles, in-frame, dialogue, timing, light, platform.

## Approval

**Claude fixes alone, then says what it changed:** rewording to follow an existing rule; adding an ID that already exists in `INDEX.md`; removing a word that names something off screen; adding holds, the dialogue block or the duration line; saving a lesson that only adds a check.

**Claude asks the creator first:** any change to approved dialogue; changing the action, cast, camera position or scene emotion; a new or replaced image, plate or ID; changing or removing an existing rule; anything still flagged after two automatic rounds.

**No merge approval.** After the creator's feedback, push to `main` in the same turn: `git pull --rebase`, then `git push`; never force-push; when a rebase conflicts keep both sides and never delete someone else's line. Changing or removing an existing rule, or editing someone else's approved shot, still needs that creator (or Ananthu) to agree in the conversation first. Commit messages start with the creator's name.

## Naming

A camera position belongs to its location, not to a scene. `antonyroom-c1-top` is the same spot in every scene; a new location starts at C1. Never renumber; a new spot takes the next number. The view word is only a reminder.

| What | File name | Platform ID |
|---|---|---|
| Camera position | `antonyroom-c1-top` | not uploaded |
| Plate | `antonyroom-c1-plate` | `@antonyroomc1plate` |
| Plate, other time of day | `antonyroom-c1-plate-night` | `@antonyroomc1platenight` |
| Top view | `locations/antony-room/topview.png` | never attached |
| Shot | `s01-sh02-v3` | not uploaded |
| Start frame | `s01-sh02-start` | `@s01sh02start` |
| Approved frames | `s01-sh02-first`, `s01-sh02-last` | `@s01sh02last` |
| Character look | `characters/antonyhome/` | `@antonyhome` |
| Scale sheet | `scale-antony-door` | `@scaleantonydoor` |

Platform IDs have no hyphens or underscores. Never print a name inside an image.

## Prompt rules (always)

- **Format (all three creators):** every prompt follows `templates/prompt-format.md` (Aswanth's recipe, W25): roles in reference lines, a block for the key thing with sizes, camera and action by time with the camera's physical place, one "(most important)" block, physics with numbers, light with colour temperature, counts in the locks, nothing off screen.
- Dialogue in Malayalam script only, with no English paraphrase or romanised copy anywhere in the prompt; dubbing language Malayalam.
- One emotion per scene, from the platform's fixed list, written once. If the mood changes, split the scene.
- While someone speaks, only their face is in frame; the listener gets a separate silent shot and is never behind the speaker. Every prompt with dialogue carries the dialogue block from `rules/prompt-rules.md` word for word.
- Write only what the camera sees: no other rooms, no back-story, no equipment words.
- IDs exactly as in `INDEX.md`, attached only when in frame. Reverse angles name what is behind the person.
- Positions come from the last approved frame; characters start where the dialogue happens; eyes slightly off the lens.
- One camera set-up per generation, 5–8 s, with 2–3 s holds at the start and end.
- Top views and labelled maps are for planning; never attach them.
- Every prompt names the camera once, in STYLE: the Sony Venice 2 line from `rules/prompt-rules.md` (L62). No other equipment names.
- **Voices:** every speaking character uses the platform voice listed in `voices/VOICES.md` (one voice per character across all their looks). Name it in the delivery; a new or changed voice is added there and on the character's card in the same commit.

## Saving: push straight away, one item per commit

- The moment a new asset, lesson, win or shot version is saved, commit it and push it to `main` (`git pull --rebase` first), so the other creators see it within seconds. In own-branch mode, commit on your branch, merge `origin/main` in, then push the branch and push it into `main` (`git push origin <branch>` and `git push origin HEAD:main`); never rebase a pushed branch.
- One item per commit, so any one of them can be undone alone. The message starts with the creator's name, then the type: `Ranjith: asset: Clara's mother (@claramother)`, `Ranjith: lesson: door side flips between angles (L67)`, `Ranjith: win: yard staging held (W8)`, `Ranjith: shot: s03-sh02 v3`, `Ranjith: rule: ...`, `Ranjith: undo: ...`.
- No pull requests: everyone's work reaches `main` directly (see `rules/workflow.md`). Work on your own shots; editing someone else's approved shot needs their agreement first.

### Cloud sessions (Claude started from GitHub or claude.ai/code)

A cloud session can usually push only to its own `claude/…` branch, not to `main`. In a cloud session:
1. Commit as usual (one item per commit, creator's name first), and push to the session's own branch after every piece of feedback. Never leave work only inside the session.
2. Tell the creator the branch name, and that it is not on `main` yet.
3. A desktop or terminal session (Ananthu's, or any creator's) merges `origin/claude/…` into `main`, keeping both sides on any conflict, then pushes `main`. Run `git branch -r | grep claude/` at session start to find branches waiting to be merged.
4. Creators who push often should work from the desktop app or a terminal on a local clone, where pushing to `main` works.

### Own-branch mode (optional, per creator)

For a creator who wants their own branch for their scenes while `main` stays the shared memory:
1. `git config aazhi.ownbranch true` in their clone; the team start-up hook then leaves them on their branch instead of switching to `main`.
2. A personal hook (`~/.claude/aazhi-sync-main.sh`, wired in their `.claude/settings.local.json` on SessionStart, UserPromptSubmit and Stop) merges `origin/main` into the branch before prompts, and after every Claude reply pushes the branch and pushes it into `main`. It never forces, never merges over uncommitted work and stops on any conflict.
3. Result: prompts are always written from everyone's latest lessons and skills, and the creator's own lessons and shots reach `main` within one reply.
- After pushing, check that GitHub `main` equals the local commit, and say so.
- Never commit access tokens or API keys. Never force-push or rewrite history.

## Who did what, and undoing it

- **Memory Hub (live dashboard):** https://ananthuvj99.github.io/Aazhi-bible/ shows who is active, what each creator is working on, every shot's status, takes, lessons, rules and assets. It rebuilds itself on every push to `main` (`.github/workflows/memory-hub.yml`, `hub/`). Scene completion comes from the Status column of `scenes/showreel/plan.md`: write `complete` there when a scene is done.

- **See who pushed what:** `bash tools/activity.sh` lists every change, newest first, with who, what and a commit code. `bash tools/activity.sh 50 Ranjith` shows one person's last 50. On GitHub, the Commits page of `main` shows the same.
- **Undo something:** run `git revert <commit code>` on `main`, then `git pull --rebase` and push. GitHub also has a Revert button on every commit's page.
- **Delete an asset:** if any shot used its ID, never delete it. Set `status: retired` in its card and its `INDEX.md` row, so old shots still make sense. Remove the folder and row only for an asset no shot ever used, and only with Ananthu's approval.
- **Who may undo what:** anyone can undo their own work. Undoing someone else's work needs that creator (or Ananthu) to agree in the conversation first.
- `revert` never erases history: the undo is a new commit, so it can itself be undone.
