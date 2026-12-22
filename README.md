# NZ Hardware

> Part of **[NZ University](https://github.com/NielsonZoltan)**, open courses in firmware and hardware engineering from
> Nielson Zoltan: [Embedded C](https://github.com/NielsonZoltan/NZ-University-Embedded-C-Course) ·
> [Motor Control](https://github.com/NielsonZoltan/NZ-University-Motor-Control-Course) ·
> [Hardware](https://github.com/NielsonZoltan/NZ-University-Hardware-Course).
> Questions and ideas go in [Discussions](../../discussions).

Electronics and PCB design for embedded hardware: power, layout and signal integrity, assembly and verification,
with the practical tips and tricks that datasheets leave out.

An NZ University course. Two halves that link to each other, plus flashcards:

- **Concepts** (`concepts/`): one note per idea, linked like a wiki, with "Check yourself" questions and a
  "My notes" section for your own words. Start at [Hardware - Map](Hardware%20-%20Map.md).
- **Labs** ([`labs/`](labs/)): hands-on tasks, such as BGA reflow on daisy-chain dummies and LDO heat and ripple.
- **Flashcards** (`flashcards/`): Anki cards for what's worth memorising. See [flashcards/README.md](flashcards/README.md).
- **Skills checklist** ([SKILLS_CHECKLIST.md](SKILLS_CHECKLIST.md)): levels with a test each, to see where you are.
- **Interactive pages**: sliders and simulations for ideas that are easier to see than read, listed in
  [Interactive Pages](Interactive%20Pages.md).

## Getting started
1. Clone it with its tools submodule:
   `git clone --recurse-submodules https://github.com/NielsonZoltan/NZ-University-Hardware-Course.git`
   (to keep your own notes on GitHub, fork it first and clone your fork).
2. Open the folder in [Obsidian](https://obsidian.md) (free) with *Open folder as vault*, and start at the
   Hardware - Map note. `[[Links]]` jump between notes; a grey link is a note not written yet. It's all plain markdown,
   so GitHub and any editor can read it too.
3. Optional: load the flashcards into Anki (see [flashcards/README.md](flashcards/README.md)).

## Learn with the AI teacher
Open the course in [Claude Code](https://claude.com/claude-code) and ask it to teach or test you. It starts with the
tests, so you skip what you can already do. Your progress stays in one private file on your computer,
`~/NZ-University/Progress.md`, shared by every course. Notes you choose to write go in [`my-notes/`](my-notes/).

## Writing notes
- New concept: copy `_templates/Concept.md` (Obsidian: *Insert template*) into `concepts/`.
- Cite sources by document number and section.
- `status:` in the frontmatter: `stub`, `seed` (written, not reviewed), `solid` (reviewed by a person).

## Tools
Shared NZ University tools are a git submodule at `tools/nzu`
([NZ-University-Tools](https://github.com/NielsonZoltan/NZ-University-Tools)). After a plain clone:
`git submodule update --init`.

## License

- **Code** (C sources, scripts, and everything under `tools/`) is under the [MIT License](LICENSE).
- **Notes and course material** (concept notes, labs, flashcards, READMEs and other text) are under
  [CC BY 4.0](LICENSE-docs). You may share and adapt them, including commercially, if you credit
  NZ University (Nielson Zoltan) and link back to this repository.
- `tools/nzu` is a separate repository ([NZ-University-Tools](https://github.com/NielsonZoltan/NZ-University-Tools)) under its own MIT License.
