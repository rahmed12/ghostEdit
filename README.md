# ghostEdit

A Claude Code–native video editing workflow: you hand it raw footage, it does the editing in stages, and you review and steer each stage in a small local player.

Planning artifacts so far:

- [`GLOSSARY.md`](GLOSSARY.md): the shared vocabulary (Video, Rough Cut, Beat, Storyboard, Note, Variant, Clip, …)
- [`docs/adr/`](docs/adr/): architecture decisions

## Third-party

`.agents/skills/` vendors skills from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, see `.agents/skills/LICENSE-mattpocock-skills`). `.claude/skills/` symlinks to them.
