# AGENTS.md — `ha-evangelion-theme`

Guidance for AI agents and maintainers working on this Home Assistant Marketplace theme repository.

## Project Overview

`ha-evangelion-theme` is a **Home Assistant Marketplace (`2026.11+`)** theme pack porting the CSS design tokens and typography of **[Evangelion UI (EVA-UI)](https://www.ff.bio/ui/evangelion)** by Soham Waychal (MIT License).

- `hacs.json` — Marketplace manifest (`name`, `homeassistant`, `render_readme`).
- `themes/evangelion.yaml` — Single-file theme pack defining three named themes, each with native `modes: { dark, light }` (for HA's **Auto / Light / Dark** switcher):
  - `Evangelion Original` — Dark: upstream `--eu-*` MAGI amber / emerald / vermilion on `#060405`; Light: *NERV Technical Dossier* warm aged paper (`#f2ece1` / `#faf6ee`) & burnt amber (`#c86410`).
  - `Evangelion Modern` — Dark: upstream `--fx-*` zinc (`#09090b` / `#18181b`) with `#d5b465` gold, `#e0361c` red, `#5a69c4` blue; Light: *Zinc Daylight* (`#f4f4f5` / `#ffffff`).
  - `Evangelion Mono` — Dark: upstream `data-theme="mono"` pure greyscale (`#0a0a0a` / `#171717`); Light: *Episode Title Card Paper* stark ink on `#f5f4f0` / `#ffffff`.
- `images/` — Six sanitized Dark & Light preview images embedded in `README.md` (`preview-original*.jpg`, `preview-modern*.jpg`, `preview-mono-*.jpg`).
- `LICENSE` — MIT License with upstream attribution to `ff.bio/ui/evangelion` (Soham Waychal) and Studio Khara inspiration note.

## Version Control (`jj` / Jujutsu)

This repository uses **Jujutsu (`jj`)**, not raw `git`.
- Always pass `--no-pager --color=never` and explicit subcommands on query commands (`jj --no-pager --color=never status`, `log`, `diff --git`).
- Always pass `-m` inline on `jj desc` / `jj commit` (never open an editor).
- Always finish work by parking `@` on a fresh empty commit (`jj new` or `jj commit -m "..."`).
- Never run `git checkout` or `git switch` in a colocated repo; detached HEAD is normal.

## Home Assistant Marketplace Constraints

- Keep `hacs.json` at the repo root and valid JSON.
- Keep all theme YAML inside `themes/evangelion.yaml` with **no** `!include` or custom YAML tags so Marketplace validation passes cleanly.
- Publish user-facing theme changes as **GitHub Releases** with semantic version tags (`v1.4.0`, `v1.4.1`, etc.) so Home Assistant Marketplace update entities notify users automatically.
- Wrap GitHub-only manual installation sections in `README.md` with `<!-- ha-marketplace:exclude-start -->` / `<!-- ha-marketplace:exclude-end -->`.

## Editing Conventions

- **Keep all 3 themes × 2 modes in sync:** Shared structural/typography/radius tokens live at the top level of each theme; all color/surface/input/switch tokens live under both `modes.dark` and `modes.light`.
- **Preserve sharp `0px` geometry:** All variants use `0px` across both `ha-border-radius-*` and Web Awesome `wa-border-radius-*` tokens, with crisp `1px` borders and no drop shadows.
- **HA 2026 Web Awesome & form tokens:**
  - `<ha-switch>` (HA 2026.5+) reads `ha-switch-*` and `wa-border-radius-pill`—keep all 12 `ha-switch-*` keys populated in both modes (not just legacy `switch-*`).
  - Time pickers, dropdowns, and tooltips read `mdc-text-field-*`, `mdc-select-*`, `ha-color-form-background`, `wa-color-surface-raised`, and `ha-tooltip-*`.
  - Set `color-scheme` (`dark` / `light`) per mode (and in `card-mod-card` via `var(--eu-color-scheme)` / `var(--fx-color-scheme)`) so native `<input type="number">` spinners match the active mode.
- **`card-mod` v4 compatibility (keep optional):**
  - Place `card-mod-theme`, `card-mod-view`, and `card-mod-card` at the **top level** of each theme (never inside `modes:`—`card-mod` v4 looks up `themes[name]["card-mod-card"]` at the top level).
  - Prefer plain CSS `card-mod-card` / `card-mod-view` driven by mode CSS custom properties (`var(--eu-*)` / `var(--fx-*)`) rather than `card-mod-*-yaml` so both Light and Dark modes style cleanly and users without `card-mod` see zero errors.
- **Upstream token source:** Exact upstream CSS tokens can be inspected at `https://www.ff.bio/r/eva-ui.json`. Preserve upstream attribution in `LICENSE` and `README.md`.
- **Privacy guardrail:** Never commit personal Home Assistant data, real entity IDs, real addresses, or unredacted screenshots of personal dashboards. Preview images in `images/` must use purely fictional telemetry.

## Validation Commands

Use `uv` for all Python commands. Run before committing or cutting a release:

```bash
uv run python3 -m json.tool hacs.json > /dev/null
uv run --with pyyaml python3 -c "import yaml; d = yaml.safe_load(open('themes/evangelion.yaml')); assert set(d) == {'Evangelion Original', 'Evangelion Modern', 'Evangelion Mono'}; assert all(set(v['modes']) == {'dark', 'light'} for v in d.values()); print('OK:', {k: sorted(v['modes']) for k, v in d.items()})"
```
