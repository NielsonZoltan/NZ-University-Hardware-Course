# NZ Hardware

An NZ University course. Two halves that link to each other, plus flashcards:

- **Concepts** (`concepts/`): one note per idea, linked like a wiki, with "Check yourself" questions and a
  "My notes" section for your own words. Start at [[Hardware - Map]].
- **Labs** (`labs/`): hands-on tasks.
- **Flashcards** (`flashcards/`): Anki cards for what's worth memorising. See [flashcards/README.md](flashcards/README.md).
- **Skills checklist** ([SKILLS_CHECKLIST.md](SKILLS_CHECKLIST.md)): levels with a test each, to see where you are.
- **Interactive pages**: sliders and simulations for ideas that are easier to see than read, listed in
  [[Interactive Pages]].

## Reading it
The whole repo is an **Obsidian vault**: in Obsidian, *Open folder as vault* on this folder.

## Writing notes
- New concept: copy `_templates/Concept.md` (Obsidian: *Insert template*) into `concepts/`.
- Cite sources by document number and section.
- `status:` in the frontmatter: `stub`, `seed` (written, not reviewed), `solid` (reviewed by a person).

## Tools
Shared NZ University tools are a git submodule at `tools/nzu`
([NZ-University-Tools](https://github.com/NielsonZoltan/NZ-University-Tools)). After cloning:
`git submodule update --init`.
