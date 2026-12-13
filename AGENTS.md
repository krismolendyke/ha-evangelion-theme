# AGENTS.md — `ha-evangelion-theme`

Guidance for AI agents and maintainers working on this Home Assistant Marketplace theme repository.

## Project Overview

`ha-evangelion-theme` is a **Home Assistant Marketplace (`2026.11+`)** theme pack porting the CSS design tokens and typography of **[Evangelion UI (EVA-UI)](https://www.ff.bio/ui/evangelion)** by Soham Waychal (MIT License).

- `hacs.json` — Marketplace manifest (`name`, `homeassistant`, `render_readme`).
- `themes/evangelion.yaml` — Single-file theme pack defining three named themes:
  - `Evangelion Original` (upstream `--eu-*` MAGI amber / emerald / vermilion on `#060405`)
  - `Evangelion Modern` (upstream `--fx-*` dark zinc `#09090b` / `#18181b` with `#d5b465` gold, `#e0361c` red, `#5a69c4` blue)
  - `Evangelion Mono` (upstream `data-theme="mono"` pure greyscale on `#0a0a0a` / `#171717`)
- `images/` — Sanitized preview images embedded in `README.md`.
- `LICENSE` — MIT License with upstream attribution to `ff.bio/ui/evangelion` (Soham Waychal) and Studio Khara inspiration note.

## Version Control (`jj` / Jujutsu)

This repository uses **Jujutsu (`jj`)**, not raw `git`.
- Always pass `--no-pager --color=never` and explicit subcommands on query commands (`jj --no-pager --color=never status`, `log`, `diff --git`).
- Always pass `-m` inline on `jj desc` / `jj commit` (never open an editor).
- Always finish work by parking `@` on a fresh empty commit (`jj new` or `jj commit -m "..."`).
- Never run `git checkout` or `git switch` in a colocated repo; detached HEAD is normal.

## Home Assistant Marketplace Constraints

- Keep `hacs.json` at the repo root and valid JSON (`python3 -m json.tool hacs.json`).
- Keep all theme YAML inside `themes/evangelion.yaml` with **no** `!include` or custom YAML tags so Marketplace validation passes cleanly.
- Publish new versions as **GitHub Releases** with semantic version tags (`v1.0.0`, `v1.1.0`, etc.) so Home Assistant Marketplace update entities notify users automatically.
- Wrap GitHub-only manual installation sections in `README.md` with `<!-- ha-marketplace:exclude-start -->` / `<!-- ha-marketplace:exclude-end -->`.

## Editing Conventions

- **Keep all three variants in sync:** When adding a new Home Assistant CSS variable (e.g., a new chart, badge, or control token), add it to all three themes (`Evangelion Original`, `Evangelion Modern`, `Evangelion Mono`).
- **Preserve sharp `0px` geometry:** All three variants intentionally use `0px` border-radius and `1px` crisp borders—do not introduce rounded corners or drop shadows.
- **Keep `card-mod-theme:` optional:** Any `card-mod` styling must live strictly inside `card-mod-*-yaml` keys so the theme works cleanly with zero errors for users who do not install `card-mod`.
- **Upstream token source:** Exact upstream CSS tokens can be inspected at `https://www.ff.bio/r/eva-ui.json`. Preserve upstream attribution in `LICENSE` and `README.md`.
- **Privacy guardrail:** Never commit personal Home Assistant data, real entity IDs, real addresses, or unredacted screenshots of personal dashboards. Preview images in `images/` must use purely fictional telemetry.

## Validation Commands

Run before committing or cutting a release:

```bash
python3 -m json.tool hacs.json > /dev/null
uv run --with pyyaml python3 -c "import yaml; d = yaml.safe_load(open('themes/evangelion.yaml')); assert set(d) == {'Evangelion Original', 'Evangelion Modern', 'Evangelion Mono'}, list(d); print('OK:', list(d))"
```
