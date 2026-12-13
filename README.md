# Evangelion UI Theme for Home Assistant

A Home Assistant theme pack porting the design tokens, sharp `0px` control-room geometry, and typography of **[Evangelion UI (EVA-UI)](https://www.ff.bio/ui/evangelion)** by Soham Waychal (MIT License).

Designed especially for telemetry-heavy Home Assistant dashboards (HVAC, energy, air quality, system monitoring), and cleanly assignable **per-view** so your everyday dashboards can stay untouched.

## Previews

> *Concept previews using fictional smart-home telemetry data.*

### Evangelion Original (Dark & Light)
- **Dark:** Classic 1995 NERV / MAGI console palette—amber (`#f08724`), cel-emerald (`#5ee39b`), and alarm vermilion (`#e31c18`) on deep obsidian (`#060405`).
- **Light ("NERV Technical Dossier"):** Warm aged-paper canvas (`#f2ece1`) with cream-white cards (`#faf6ee`), deep charcoal ink, and burnt NERV amber (`#c86410`) borders & corner brackets.

| Dark — MAGI Amber | Light — NERV Technical Dossier |
| :---: | :---: |
| ![Evangelion Original Dark Preview](images/preview-original.jpg) | ![Evangelion Original Light Preview](images/preview-original-light.jpg) |

### Evangelion Modern (Dark & Light)
- **Dark:** EVA-UI's sleek dark zinc control-room (`#09090b` / `#18181b`) with warm gold (`#d5b465`), vermilion (`#e0361c`), and tactical blue (`#5a69c4`).
- **Light ("Zinc Daylight"):** Architectural off-white zinc (`#f4f4f5` / `#ffffff`) with contrast-tuned gold (`#a87919`), vermilion (`#c92a14`), and indigo-blue (`#3f4ea8`).

| Dark — Zinc Control Room | Light — Zinc Daylight |
| :---: | :---: |
| ![Evangelion Modern Dark Preview](images/preview-modern.jpg) | ![Evangelion Modern Light Preview](images/preview-modern-light.jpg) |

### Evangelion Mono (Dark & Light)
- **Dark:** High-contrast monochrome tactical console (`#0a0a0a` / `#171717`).
- **Light ("Episode Title Card Paper"):** Stark black ink (`#0a0a0a`) on warm gallery paper (`#f5f4f0` / `#ffffff`) with zero hue.

| Dark — Tactical Monochrome | Light — Episode Title Card Paper |
| :---: | :---: |
| ![Evangelion Mono Dark Preview](images/preview-mono-dark.jpg) | ![Evangelion Mono Light Preview](images/preview-mono-light.jpg) |

---

## Included Themes

Installing this repository adds three themes to Home Assistant—**each supporting native `Auto`, `Light`, and `Dark` modes** in your User Profile:

- **`Evangelion Original`** — MAGI Amber (Dark) / NERV Technical Dossier (Light)
- **`Evangelion Modern`** — Dark Zinc Control Room (Dark) / Zinc Daylight (Light)
- **`Evangelion Mono`** — Tactical Monochrome (Dark) / Episode Title Card Paper (Light)

---

## Installation

### Home Assistant Marketplace (Recommended — HA 2026.11+)

1. Open **Settings → Marketplace** in Home Assistant.
2. Open the menu (**⋮**) and select **Custom repositories**.
3. Add this repository URL with category **Theme**.
4. Install **Evangelion UI Theme** and reload themes (or restart Home Assistant).

<!-- ha-marketplace:exclude-start -->
### Manual Installation

1. Ensure `configuration.yaml` loads themes from the `themes` directory:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
2. Copy [`themes/evangelion.yaml`](themes/evangelion.yaml) into `/config/themes/evangelion/evangelion.yaml`.
3. Call `frontend.reload_themes` from **Developer Tools → Actions** (or restart Home Assistant).
<!-- ha-marketplace:exclude-end -->

---

## Applying Per-Dashboard / Per-View

You don't have to theme your entire Home Assistant UI—you can apply any Evangelion variant to individual telemetry views:

1. Open the dashboard you want to style and click **Edit Dashboard** (pencil icon).
2. Click the pencil icon next to a view tab to open **Edit View**.
3. Under **Theme**, choose **`Evangelion Original`**, **`Evangelion Modern`**, or **`Evangelion Mono`**.
4. Save. Other dashboards and views remain on your default theme.

---

## Recommended: Load EVA-UI Google Fonts

Home Assistant Marketplace theme repositories only install YAML files into `/config/themes/`, so the theme includes clean system-font fallbacks out of the box. For the authentic EVA-UI typography (**Barlow Condensed** headings, **Share Tech Mono** telemetry readouts, and **Newsreader** longform text), add one Stylesheet resource:

1. Go to **Settings → Dashboards → (⋮) Resources → Add Resource**.
2. **URL:**
   ```text
   https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700&family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,600;1,6..72,400&family=Share+Tech+Mono&display=swap
   ```
3. **Resource type:** **Stylesheet** (`css`).
4. Hard-refresh your browser (`Cmd+Shift+R` / `Ctrl+Shift+R`).

This does not affect any non-Evangelion dashboards.

---

## Optional: `card-mod` Enhancement

All three variants include optional `card-mod-theme:` blocks.
- **Without `card-mod`:** Completely ignored—no errors or extra dependencies.
- **With [`lovelace-card-mod`](https://github.com/thomasloven/lovelace-card-mod) (v4+):** Automatically enables tinted uppercase glowing card headers, crisp hairline dividers, and (on `Evangelion Original`) 10px amber corner L-brackets and subtle CRT scanlines.
  - **Setup note for `card-mod` v4:** Load `card-mod` via `frontend: extra_module_url:` in `configuration.yaml` (matching the exact `?v=...` URL from **Settings → Dashboards → Resources** to avoid duplicate-patch warnings) and select the theme on your **User Profile** (note that `card-mod-theme` does not activate on per-view-only theme overrides).

---

## Credits & License

- **Upstream Design System:** Ported from **[Evangelion UI (EVA-UI)](https://www.ff.bio/ui/evangelion)** by **Soham Waychal**, licensed under the MIT License.
- **Aesthetic Inspiration:** Inspired by the NERV/MAGI control-room interfaces of *Neon Genesis Evangelion* (Studio Khara). This is an unofficial community theme and is not affiliated with or endorsed by Studio Khara.
- **License:** [MIT](LICENSE)
