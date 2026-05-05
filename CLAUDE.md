# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single-page Japanese landing page for **ST-A for Skin** — an in-clinic ("院内処方専用") reduced ion water cosmetic toner sold by 株式会社サウンドテック (Soundtec Inc.) to dermatology / aesthetic clinics. The page collects clinic inquiries (free samples, on-site visits, online demos, product questions, 18L can orders) and writes them to Supabase.

## Repository layout

The entire site is a single file:

- `index.html` — HTML, CSS (in `<style>` at the top), and JS (in `<script>` at the bottom) all inline. ~1380 lines, no separate assets, no images bundled in the repo.

There is **no build system, no package.json, no test suite, no linter config, no CI**. Treat `index.html` as the deployable artifact.

## Local development

Open the file directly or serve it as a static file. Examples:

```bash
# Quick preview
xdg-open index.html        # Linux
open index.html            # macOS

# Local static server (form submission to Supabase works from file:// too,
# but a server avoids any future CORS/origin surprises)
python3 -m http.server 8000
# then visit http://localhost:8000/
```

There is nothing to build, install, lint, or test.

## Architecture

### Page sections (top-to-bottom in `index.html`)

`HEADER → HERO → PAIN → PRODUCT → STORY → FEATURES → SCIENCE → OBJECTION → COMPARISON → MERIT → FLOW → PRICING → ROI → CTA → CONTACT (form) → FOOTER`

Each `<section>` has a stable `id` (e.g. `#product`, `#pricing`, `#contact`) used by in-page anchor links from the header CTA and inline links. Preserve those IDs when restructuring.

### Styling

- All CSS lives in a single `<style>` block in `<head>`.
- Design tokens are CSS custom properties on `:root` (`--navy`, `--navy-lt`, `--gold`, `--gold-lt`, `--cream`, `--border`, `--text`, `--gray`). Reuse these — do not hardcode brand colors.
- Typography: `Cormorant Garamond` (serif, headings/logo) + `Noto Sans JP` (body) loaded from Google Fonts.
- Responsive breakpoint at `max-width: 640px` collapses every multi-column grid (`pain-grid`, `product-layout`, `feature-grid`, `merit-grid`, `flow-steps`, `pricing-detail`, `science-stats`, `form-grid`, `story-layout`) to a single column. New grid sections should be added to that media query block.

### Contact form → Supabase

The bottom `<script>` initializes the Supabase JS client (loaded from jsDelivr CDN) and on submit inserts a row into the `clinic_inquiries` table:

| Form input id | Column        | Required |
| ------------- | ------------- | -------- |
| `f-clinic`    | `clinic_name` | yes      |
| `f-name`      | `name`        | yes      |
| `f-email`     | `email`       | yes      |
| `f-tel`       | `tel`         | no (null when empty) |
| `f-request`   | `request`     | yes (select) |
| `f-message`   | `message`     | no (null when empty) |

Success and error states are pre-rendered hidden divs (`#form-success`, `#form-error`) toggled by `style.display`. The form (`#inquiry-form`) is hidden on success.

The Supabase URL and **anon** (public) key are hardcoded in the script — this is intentional for a static page and relies on Supabase Row Level Security to protect the table. When changing keys, paste the JWT-format anon key (the prior bug fixed in commit `3f005a4` was a non-JWT key that blocked inserts). Do **not** put a service-role key in this file.

If you add or rename form fields, update both the HTML inputs and the `.insert({...})` payload — they are coupled by id.

## Content conventions

- All copy is Japanese. Keep `<html lang="ja">` and the existing tone (formal business, addressing clinic owners / 院長).
- The product is regulated as a 化粧品 (cosmetic) under 薬機法, **not** a 医薬品. The footer disclaimer explicitly states this. Do not introduce medical-effect claims like "治る / 効く / 即効性" in any section — the disclaimer exists because such wording is prohibited.
- Prices are tax-exclusive (税抜); the footer notes this. Keep that convention if you add pricing copy.
- Headings frequently wrap an accent phrase in `<em>` for gold-italic styling — follow that pattern instead of inventing new emphasis classes.

## Git workflow

- Default branch: `main`.
- Commit messages in this repo are written in Japanese with conventional-commit prefixes (e.g. `fix:`, `initial:`). Match that style.
