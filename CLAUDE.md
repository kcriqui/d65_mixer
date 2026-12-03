# d65_mixer

Laser Projector Wavelength Selection Tool: a single-page interactive CIE 1931 tool for choosing laser wavelengths and powers for multi-color aerial-beam projectors. Public repo `kcriqui/d65_mixer`, live on GitHub Pages at https://kcriqui.github.io/d65_mixer/.

## Rules
- At the start of a session, read `.claude/memory/status.md`.
- Memory for this project lives in `.claude/memory/` (in the project folder, not the per-computer private folder). Save new memories there.
- This repo is public: `.claude/memory` is a gitignored symlink to the private repo `~/dev/claude-memory/d65_mixer`. Never commit it or anything private here; after updating notes, commit and push claude-memory. If the link is missing, see claude-memory's README.
- Iterate locally; push to GitHub (which redeploys Pages) only for major milestones or when Kevin asks. Don't republish the old Claude artifact.
- Test in the browser over `python3 -m http.server`, not `file://`.
- After editing `catalog.json` or `configs.json`, run `node build-data.mjs` to update the embedded fallbacks.

## Docs (read as needed)
- [Status & next steps](.claude/memory/status.md): current state, what's next, feature ideas
- [Decisions](.claude/memory/decisions.md): what we chose and why
- [Architecture](.claude/memory/architecture.md): files, how the page works, storage keys
- [Gotchas](.claude/memory/gotchas.md): local server, charset, Node, line endings
- [Research](.claude/memory/research.md): dichroic parts, show software / ILDA / DACs, beam color science
- [README.md](README.md): user-facing description and deploying with your own JSON
- [LICENSE](LICENSE): MIT (2026-12-03)
- [dichroic-filter-research.md](dichroic-filter-research.md): full dichroic vendor research
