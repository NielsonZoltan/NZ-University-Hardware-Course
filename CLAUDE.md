# Agent rules for this repo

## What this is
- Open course in electronics and PCB design: Obsidian vault (concept notes, labs, flashcards); part of NZ University. Details: README.md.
- Owner who approves changes: <!-- TODO -->
- CUI: none. Public repo (MIT code, CC BY 4.0 notes).

## Where things are
- `labs/`: hands-on labs. `SKILLS_CHECKLIST.md`: levels with a test each. Entry note: `Hardware - Map.md`.
- `concepts/`: one note per idea, from `_templates/Concept.md`. `flashcards/*.toml`: Anki cards (see flashcards/README.md).
- `Sources and Reading.md`: every source cited, with revision; add a row when a note cites something new.
- `Interactive Pages.md`: Claude artifact pages; add a row and link from the notes it explains.
- `course.toml`: course name and Anki root deck, read by the shared tools.
- `tools/nzu`: submodule NZ-University-Tools (Anki sync, vault check, note template), shared by all NZ University courses. Fix shared tools there, never in the copy here.
- `.claude/skills/nzu-teacher/`: the AI teacher, a copy of `templates/teacher/SKILL.md` in NZ-University-Tools (change it there). If the user is learning rather than editing the course, use it. `my-notes/` is the learner's own, and progress stays outside the repo in `~/NZ-University/Progress.md`: don't commit personal progress to this repo.

## How to build, run and check
- After cloning: `git submodule update --init`.
- Check after every change: `python tools/nzu/vault_check.py` (missing notes, unreachable notes, template gaps; report only, never fails).
- Flashcards: `python tools/nzu/anki/sync_anki.py --dry-run` before any real sync.

## Rules
- Commit before every editing batch.
- Public repo: no internal design data, prices or customer names; cite internal docs by title/ID only.
- Concept notes keep the template sections; cite sources by document number and section.
- `status:` is `stub`, `seed` (written, not reviewed) or `solid` (reviewed by a person). Never set `solid` yourself.
- Never remove a card's `guid` once stamped; never change `deck_root` before cards are stamped.
- Bump `tools/nzu` only at a checkpoint, commit the bump on its own, then re-run the checks.
- Say what's verified and what isn't.
