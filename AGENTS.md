# NZ University Hardware

This course covers electronics, PCB layout, assembly, and verification. Start with [README.md](README.md), [Hardware - Map.md](<Hardware - Map.md>), [SKILLS_CHECKLIST.md](SKILLS_CHECKLIST.md), and [CLAUDE.md](CLAUDE.md).

## Editing workflow

- Keep lessons and labs grounded in public examples. Record the datasheet, revision, section, or test conditions in [Sources and Reading.md](<Sources and Reading.md>). Treat a specific board stack-up, part, or fabrication capability as an example with its own conditions.
- Keep concept notes, their map links, and related flashcards consistent. Preserve existing card GUIDs. Use p1 for facts that help catch common mistakes, p2 for transferable reasoning, and p3 for values and details a learner can look up.
- Run `python tools/nzu/vault_check.py`. For flashcards run `python tools/nzu/anki/sync_anki.py --dry-run --suspend-reference` with Anki closed before any requested live sync. Shared tool changes belong in `NZ-University-Tools`.
- Say which claims were checked against documentation and which were measured. Keep customer data, private designs, and learner progress outside this public repo.

For teaching sessions, see [.claude/skills/nzu-teacher/SKILL.md](.claude/skills/nzu-teacher/SKILL.md). A sourcing and supplier Mandarin elective is a candidate for future curriculum work. Keep it anchored in tasks such as requesting quotes, reviewing substitutions, and inspecting samples.
