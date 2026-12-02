# Portfolio site

Single static page. No build step, no framework, no dependencies. Open `index.html` in a browser to preview.

## Files

- `index.html` — the whole site: markup, CSS in `<style>`, content and rendering in `<script>` at the bottom.
- `photo.jpg` — profile photo, shown as a 200px square, centred in the left column on wide screens. Replace the file; keep the name (or update the `src`).

## Editing content

- **Name**: appears in `<title>`, `<meta name="description">`, the `<h1>`, the photo `alt`, and the footer. Change all of them together.
- **Layout**: on screens 860px and wider, `<header>` (photo, name, bio, contact) is a sticky left column and `.work` (tabs, list, footer) sits beside it, with the tabs level with the top of the photo. Narrower screens stack them. Nothing marks the column as separate — no border, background or shadow; keep it that way.
- **About / contact**: plain HTML inside `<header>`. Contact is a single comma-separated line of links.
- **Lists**: three arrays in the script — `writing`, `editing`, `media` — one per tab. Each entry:
  ```js
  { title: "…", pub: "Publication", year: 2026, url: "https://…", blurb: "50–100 words." }
  ```
  Order in the array is display order (newest first). `blurb` is optional. Delete the `sample` constant once all real blurbs are in.
- Adding a tab: add a `<button role="tab" id="t-NAME" data-tab="NAME">` in `.tabs`, and a `NAME` array added to `lists`.

## Design rules — keep these

- One font (Libre Franklin, from Google Fonts), **one font size everywhere** (18px root). Hierarchy comes from colour, italics, underline and spacing — never size or bold.
- Two colours plus one accent: `--ink` on `--bg`, and `--accent` (muted sage green) used only for the name, publication/year, the active tab, link underlines and hover. Don't spread the accent further.
- No grey text, no cards, borders, icons, or shadows.
- Light and dark mode both work via `light-dark()`; check both after colour changes.
- Content is escaped with `esc()` before going into HTML — keep that for any new fields.

## Deploying

Hosted on GitHub Pages from the `main` branch root. Pushing to `main` redeploys in about a minute.
